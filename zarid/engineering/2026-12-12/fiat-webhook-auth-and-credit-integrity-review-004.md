# ZARID Stage 0 — Fiat Webhook Authentication and Credit Integrity Review 004

Date: 2026-12-12
Status: CONFIRMED P0/P1 STATIC FINDINGS — RELEASE BLOCKERS
Scope: compiled backend routes in canonical `final.zip`; no runtime exploit or provider call performed.

## P0 — 2Checkout IPN accepts a missing signature and directly mutates wallet balance
File: `opt/zarid-deploy/backend/dist/src/api/finance/deposit/fiat/2checkout/webhook.post.js`
- Lines 63–79: signature verification is performed only inside `if (SIGNATURE)`. There is no rejection branch when the signature is absent.
- Lines 91–103: the transaction is selected using a LIKE match against description or serialized metadata, with type DEPOSIT and status PENDING.
- Lines 108–138: caller-supplied `ORDER_STATUS` / `PAYMENT_STATUS` values decide success; the handler marks the transaction COMPLETED and directly updates `wallet.balance` (lines 129–136).
- No provider-side order/capture lookup is visible in this handler.
- Direct balance update bypasses the central WalletService credit operation and its ledger/audit/idempotency controls.
- A repeated/concurrent event may race because the pending-state selection and final status/balance mutation are not shown as a row-locked conditional claim.

Required: require a valid signature on every request; bind exact provider order/reference to a single immutable local payment intent; verify provider-side status, amount, currency and merchant account; use one atomic DB transaction and central idempotent wallet/ledger credit; enforce unique event/payment operation identity and concurrency-safe state transition.

## P0 — Adyen webhook allows missing HMAC and credits on AUTHORISATION
File: `opt/zarid-deploy/backend/dist/src/api/finance/deposit/fiat/adyen/webhook.post.js`
- Lines 103–114: HMAC validation is conditional on both `config.hmacKey` and a supplied HMAC header. Missing key or missing header does not reject the event.
- Lines 115–129 dispatch AUTHORISATION events using body-supplied event data.
- Lines 167–205: handler selects a PENDING/PROCESSING transaction by merchantReference, then updates its status to COMPLETED/FAILED outside the wallet-credit DB transaction.
- Lines 211–248: a separate transaction then creates/finds the wallet and credits it with an idempotency key.
- If the wallet credit fails after the earlier transaction status update, the transaction may already be COMPLETED and will no longer match the pending-state query on retry.
- The handler credits on successful AUTHORISATION. The exact capture/settlement semantics must be checked against the configured Adyen capture mode; authorization must not be treated as captured funds unless provider configuration and payment state prove it.

Required: mandatory valid HMAC (using exact provider-defined canonical/raw bytes); fail closed if HMAC configuration/header absent; event replay protection; provider payment status/capture verification; atomic status + credit + ledger mutation in one DB transaction; monotonic event state machine.

## P0 — Authorize.Net webhook can skip signature verification
File: `opt/zarid-deploy/backend/dist/src/api/finance/deposit/fiat/authorizenet/webhook.post.js`
- Lines 97–108: signature is verified only when both `config.signatureKey` and the signature header are truthy. Missing signature or missing configured key bypasses verification.
- Lines 172–225: capture event looks up a transaction by merchantReferenceId and, if not already COMPLETED, marks it COMPLETED and credits the wallet.
- No provider API status/capture retrieval is visible in this capture handler before credit.
- Lines 206–210 use local transaction amount; `authAmount` is recorded but not compared against the expected amount before credit.

Required: reject unsigned events and missing signing configuration; validate provider merchant identity, capture response, amount, currency and transaction ownership; enforce unique notification/capture IDs; make state transition and wallet/ledger credit atomic.

## P0 — Paysafe webhook accepts missing signature
File: `opt/zarid-deploy/backend/dist/src/api/finance/deposit/fiat/paysafe/webhook.post.js`
- Lines 82–93: API configuration is validated, but webhook signature verification only runs inside `if (signature)`; an absent signature is not rejected.
- Lines 111–130: local transaction is selected using `merchantRefNum`.
- Lines 140–167: caller-supplied event type and payment status determine whether wallet credit is attempted.
- Lines 168–215: transaction status and wallet credit are processed in a DB transaction; idempotency key is based on webhook eventId.
- The handler parses payment amount/currency from the webhook object (lines 142–143); the full comparison against the originally expected amount/currency and the exact provider payment object still requires verification.

Required: mandatory signature; verify exact raw request bytes; provider-side payment lookup; bind payment amount/currency/merchantRefNum to the original intent; unique event and payment idempotency; reject out-of-order state changes.

## P1 — Signature input/canonicalization risk
Paystack, Adyen, Authorize.Net and Paysafe handlers build candidate signature input with `JSON.stringify(body)` in the inspected code. For providers whose signature is over exact HTTP request bytes, re-serializing parsed JSON can change whitespace, key ordering, escaping or number representation. The global request parser and raw-body capture must be inspected; verification must use the exact provider-specified byte sequence, not a reconstructed JSON string.

## Additional cross-cutting acceptance requirements
- Webhook endpoints must be unauthenticated only in the sense that they use provider cryptographic authentication, never unauthenticated caller data.
- Missing secret, key, signature, timestamp or mandatory provider identity must fail closed.
- Persist each provider event in a durable inbox with a unique provider/event ID and verified raw payload hash; acknowledge only after durable receipt and process idempotently.
- Enforce monotonic payment state transitions and handle duplicate, delayed, out-of-order, partial capture, refund, reversal, chargeback and dispute events.
- Never mark a payment COMPLETED before authoritative provider confirmation and successful atomic wallet/ledger credit.
- Never directly write customer wallet balances from gateway handlers.
- Reconcile provider settlements and customer liabilities independently.

## Scope limits
This is static analysis of the compiled route artifacts only. Backend maintainable source provenance is still unresolved. No payment provider was contacted; no live exploit was attempted; no database, customer record, server, canonical archive or Production service was changed. Do not build or clean backend dist until matching source provenance is proven.

## Status
All four P0 findings remain OPEN. The fiat gateway audit is not complete and no gateway is approved for production on this evidence alone.
