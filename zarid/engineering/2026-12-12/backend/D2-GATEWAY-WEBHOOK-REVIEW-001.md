# ZARID Fiat Gateway — Day 2 webhook and verification review 001

**Date:** 2026-12-12  
**Branch:** `zarid/complete-release-engineering-20261212`  
**Input:** owner-designated `final-zarid-offline-working.zip` (SHA-256 `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d`)  
**Status:** STATIC REVIEW — MULTIPLE P0 FAIL-OPEN / LEDGER-INTEGRITY FINDINGS; NOT RUNTIME-VERIFIED  
**Execution mode:** Read-only inspection of compiled handlers. No provider sandbox or live payment call.

## 1. Inventory

Under `opt/zarid-deploy/backend/dist/src/api/finance/deposit/fiat/`:

- 15 gateway directories.
- 12 `webhook.post.js` handlers.
- 15 `verify.post.js` handlers.
- 13 `status.get.js` handlers.
- The scoped gateway set is: 2Checkout, Adyen, Authorize.Net, dLocal, eWAY, iPay88, Klarna, Mollie, PayFast, PayPal, Paysafe, Paystack, Paytm, PayU and Stripe.

This is a static inventory of the archived route tree, not proof that every gateway is enabled or configured in any runtime.

## 2. Confirmed static P0 findings

### GW-2CO-001 — 2Checkout verification accepts caller-supplied success without requiring a signature or provider-side confirmation

**Priority:** P0  
**Paths:**
- `dist/src/api/finance/deposit/fiat/2checkout/verify.post.js`, lines 68–143.
- `dist/src/api/finance/utils.js`, lines 14–39.

**Evidence:** The verify route requires an authenticated user and finds that user's pending deposit. Signature verification is performed only inside `if (signature)`; there is no rejection branch when the signature is absent. The route then trusts caller-supplied `status` and treats `COMPLETE` or `AUTHRECEIVED` as success. It marks the transaction COMPLETED and calls `processFiatDeposit`, which credits the wallet through WalletService without performing a provider-side status query in that helper.

**Impact:** An authenticated user can submit a success status for their own pending 2Checkout deposit without supplying a provider signature, causing a wallet credit unsupported by provider confirmation.

**Acceptance:** Never accept a client-supplied payment status as proof of payment. Verify the transaction server-to-server using the provider's documented API and authenticated merchant credentials; require provider transaction identity, exact amount/currency/merchant match and an allowed state transition; persist a unique provider event/operation before posting. Missing signature or provider confirmation must fail closed.

### GW-2CO-002 — 2Checkout webhook also skips signature verification when SIGNATURE is absent and bypasses WalletService

**Priority:** P0  
**Path:** `dist/src/api/finance/deposit/fiat/2checkout/webhook.post.js`, lines 55–79 and 108–138.

**Evidence:** The webhook verifies only when `SIGNATURE` is truthy; an absent signature falls through. On success it marks the transaction COMPLETED and directly updates `wallet.balance` using `wallet.update`, rather than the WalletService/ledger posting path. The handler reads `CURRENCY` and `TOTAL` from the callback but does not compare them to the local transaction's expected currency and amount before crediting.

**Impact:** An unsigned success callback can complete a pending deposit and directly mutate customer balance, bypassing the central financial mutation boundary and amount/currency checks.

**Acceptance:** Require valid provider signature on every callback; reject missing signature/config. Validate merchant, transaction reference, amount, currency and provider status against the pending local operation. Post through one idempotent WalletService/Ledger operation; never mutate wallet balance directly.

### GW-SIG-001 — Adyen, Authorize.Net and Paysafe handlers fail open when the signature is missing

**Priority:** P0  
**Paths:**
- Adyen: `dist/src/api/finance/deposit/fiat/adyen/webhook.post.js`, lines 100–114.
- Authorize.Net: `dist/src/api/finance/deposit/fiat/authorizenet/webhook.post.js`, lines 93–109.
- Paysafe: `dist/src/api/finance/deposit/fiat/paysafe/webhook.post.js`, lines 79–100.

**Evidence:**
- Adyen checks the HMAC only if configuration, headers and an HMAC header are present; otherwise processing continues.
- Authorize.Net checks only if both `config.signatureKey` and the signature header are truthy; otherwise processing continues.
- Paysafe checks the signature only if a signature header is present; otherwise processing continues after configuration validation.

Each route can therefore continue into payment-event processing without proving that the callback is authentic.

**Acceptance:** Require the documented provider signature on every financially mutating callback. Missing key, missing signature, malformed signature, invalid signature or unavailable raw-body evidence must fail closed. Verify using exact provider-required bytes/canonicalization and test missing, malformed, invalid, replayed and valid signatures.

### GW-PF-001 — PayFast proceeds when server-side ITN validation fails

**Priority:** P0  
**Path:** `dist/src/api/finance/deposit/fiat/payfast/webhook.post.js`, lines 85–100 and 126–180; `dist/src/api/finance/deposit/fiat/payfast/utils.js`, lines 102–108 and 168–193.

**Evidence:** The local passphrase signature check is conditional on `PAYFAST_CONFIG.PASSPHRASE` being set. The handler then calls server-side `validateITN`; when PayFast returns an invalid response or the validation request errors, the helper returns `valid: false`, but the handler only logs a warning and continues into transaction completion and wallet credit. The configuration validator requires Merchant ID and Merchant Key but does not require the passphrase.

**Impact:** An unvalidated ITN can continue into financial posting, particularly when the optional passphrase is unset or the PayFast validation endpoint is unavailable. The handler also derives gross/net amounts from callback fields without a visible comparison against the local expected transaction amount/currency.

**Acceptance:** Make the PayFast server validation result mandatory: `valid !== true` must reject and must not mutate transaction or wallet. Require approved secret configuration; validate local transaction amount/currency/merchant/reference and provider status. Test invalid response, timeout, malformed response, missing passphrase and duplicate ITN.

### GW-PTM-001 — Paytm webhook mutates wallet balance directly and does not compare callback amount to the pending local amount

**Priority:** P0  
**Path:** `dist/src/api/finance/deposit/fiat/paytm/webhook.post.js`, lines 73–97 and 123–170.

**Evidence:** Paytm requires a checksum and merchant ID, which is a positive control. However, on a COMPLETED status the handler updates the transaction and directly increments `wallet.balance` using `txnAmount` from the webhook. It does not call WalletService for the credit and does not compare `txnAmount` and callback currency against the pending local transaction's expected amount/currency before posting.

**Impact:** The route bypasses the common wallet/ledger mutation boundary and can post an amount different from the locally authorized deposit intent if the provider callback and local transaction disagree. Atomic DB transaction alone does not provide double-entry ledger integrity.

**Acceptance:** Compare provider amount/currency/merchant/order identity to the immutable local operation before posting; route credit through WalletService/Ledger with a durable idempotency key and unique provider event; test amount/currency mismatch and duplicate/concurrent delivery.

## 3. Additional P1 integrity and signature-construction findings

### GW-ADY-002 — Adyen transaction status is updated before the separate wallet-credit transaction

In `adyen/webhook.post.js`, the transaction status is updated to COMPLETED at lines 192–204, then the wallet credit is attempted in a separate database transaction at lines 212–248. A failure between these operations can leave a completed deposit without the corresponding wallet credit. The handler should persist the event and post status/ledger/wallet atomically or via a durable recoverable operation.

### GW-PS-001 — Paystack reconstructs JSON instead of verifying exact raw request bytes

In `paystack/webhook.post.js`, lines 71–80, the handler computes `JSON.stringify(body)` and passes that reconstructed string to signature validation. The provider signature contract must be checked against the exact raw HTTP request bytes. Parsed-and-reserialized JSON is not a substitute for preserving the original body bytes; request parsing can change whitespace, encoding or serialization. Keep signature mandatory, capture raw bytes before parsing, and test byte-exact vectors.

## 4. Controls observed in the scoped inventory (not a complete approval)

- dLocal webhook requires the authorization/date headers and verifies an HMAC before processing.
- iPay88 webhook requires the signature field and rejects an invalid signature.
- Paytm and PayU require their checksum/hash fields and validate them before processing; Paytm still has the separate ledger/amount findings above.
- Paystack requires a signature header; exact raw-body handling remains unresolved.
- Klarna retrieves order details from Klarna's Order Management API before completing a deposit.
- Mollie retrieves payment details using the payment ID before applying the mapped status.
- PayFast calls the provider ITN validation endpoint, but its invalid result is not enforced as a rejection.

These observations are limited to the inspected handlers and do not certify provider contract compliance, configuration, merchant-account eligibility or operational settlement.

## 5. Required cross-gateway acceptance tests

1. Missing signature/header/key/config: reject with no transaction or wallet mutation.
2. Invalid signature/checksum/hash: reject with no mutation.
3. Valid signature but wrong merchant/account: reject.
4. Valid signature but amount/currency/reference mismatch: reject and raise reconciliation case.
5. Duplicate provider event and concurrent duplicate deliveries: exactly one financial posting.
6. Out-of-order success/failure/refund events: enforce monotonic, provider-specific state transitions.
7. Provider API timeout/unknown status: UNKNOWN / RECONCILIATION_REQUIRED; never credit or refund based on guess.
8. Database failure after provider event acceptance: recover from durable inbox/operation record.
9. Wallet and ledger reconciliation after every successful, reversed or disputed event.
10. No gateway handler may directly mutate `wallet.balance`.

## 6. Work-package status

| Register | Status | Result |
|---|---|---|
| 6.2.1–6.2.3 Gateway inventory | VERIFIED STATIC | 15 gateway directories; 12 webhook handlers; 15 verify handlers. |
| 6.2.4–6.2.10 Signature/replay | P0 OPEN | Multiple handlers skip signature when absent; PayFast fail-open; raw-body issue. |
| 6.2.11–6.2.15 Amount/currency/merchant/reference | P0 OPEN | Local-vs-provider amount/currency checks are absent or not evidenced in key paths. |
| 6.2.16 Fake callback prevention | FAILED STATIC | 2Checkout verify/webhook and PayFast fail-open paths can proceed without the required proof. |
| 6.2.17–6.2.20 Refund/chargeback/settlement | PARTIAL / NOT CERTIFIED | Provider-specific full lifecycle and reconciliation tests remain outstanding. |
| 21.2 Gateway regression tests | NOT RUN | No sandbox or controlled runtime was used. |

## 7. Safety and release decision

No source code, database, Production endpoint, provider account, customer balance, payment, refund, exchange order or Mainnet resource was changed or called. This is static review only.

**Decision: fiat gateway processing is NOT RELEASE READY. All P0 gateway findings remain OPEN.** Do not enable the affected payment routes until permanent backend fixes and provider-specific non-production regression evidence are complete.

## Addendum 1 — authenticated return/verify endpoints also permit unverified self-credit

Further inspection of the 15 `verify.post.js` routes identified two additional P0 paths. Authentication alone does not establish that an external payment occurred.

### GW-PF-002 — PayFast authenticated return endpoint trusts caller-supplied payment status

**Priority:** P0  
**Path:** `dist/src/api/finance/deposit/fiat/payfast/verify.post.js`, lines 82–130 and 136–175.

The route authenticates the user and finds that user's PENDING transaction by `m_payment_id`. It checks the signature only if both a signature is supplied and the optional passphrase is configured. It then maps caller-supplied `body.payment_status` and credits the wallet when the mapped state is COMPLETED. No PayFast server-side ITN validation/API query is present in this verify handler. A user can therefore submit a success status for their own pending deposit without proof of provider settlement. The amount is also derived from caller-supplied gross/net fields when present.

**Acceptance:** Treat the browser return as a navigation signal only. Obtain final status through the authenticated PayFast server-side validation endpoint or a provider-authoritative API; reject invalid/unavailable verification; compare exact expected amount/currency/merchant/reference; post once through the durable operation/Ledger path.

### GW-AN-002 — Authorize.Net authenticated verify endpoint marks a pending deposit completed without provider verification

**Priority:** P0  
**Path:** `dist/src/api/finance/deposit/fiat/authorizenet/verify.post.js`, lines 79–145.

The route authenticates the user, selects that user's transaction by caller-supplied reference ID, and checks that it is PENDING. It loads local gateway configuration, then marks the local transaction COMPLETED and calls `processFiatDeposit` using the local amount. The inspected handler contains no Authorize.Net API request, transaction-status lookup or mandatory provider-signed evidence before the status change and wallet credit.

**Impact:** An authenticated user who can identify their own pending reference can request a local completion and wallet credit without this handler establishing that Authorize.Net captured the payment.

**Acceptance:** Query Authorize.Net using server-held credentials and verify the provider transaction ID, merchant/account, captured state, exact amount and currency against the local operation before any posting. Never accept a browser/user request as payment proof. Make the verified event and ledger credit atomic/idempotent.

**Updated conclusion:** The authenticated customer-facing verification routes for 2Checkout, PayFast and Authorize.Net must all be treated as P0 self-credit paths until provider-authoritative server-side verification is implemented. The fact that the caller is authenticated does not make caller-supplied payment status trustworthy.
