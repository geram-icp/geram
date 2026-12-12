# ZARID Stage 0 — Fiat Gateway Static Inventory 001

Date: 2026-12-12
Status: IN PROGRESS — STATIC INVENTORY ONLY; NOT A SECURITY SIGN-OFF
Canonical inputs:
- Web archive: final.zip, SHA-256 `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`
- Mobile archive: zarid-mobile.zip, SHA-256 `0db876c81a3cf52539aa1a460cf1cb91264cf7899e5cddaeec7728e69e33b971`

## Integrity and extraction
Both original Library archives were materialized read-only into a separate inspection workspace. SHA-256 values match the canonical identities above. ZIP integrity checks passed: web 53,159 entries; mobile 3,639 entries. No original archive bytes were modified.

## Backend fiat deposit gateway inventory
The compiled backend route tree contains 15 fiat deposit gateway directories:
`2checkout`, `adyen`, `authorizenet`, `dlocal`, `eway`, `ipay88`, `klarna`, `mollie`, `payfast`, `paypal`, `paysafe`, `paystack`, `paytm`, `payu`, `stripe`.

Static route inventory found webhook handlers for 12 of these gateways. The following three do not expose a `webhook.post.js` in the inspected fiat gateway directory and appear to rely on verification/return endpoints in this route set: eWAY, PayPal and Stripe. This is not yet a statement that no webhook exists elsewhere; global route registration and provider dashboard configuration remain to be verified.

| Gateway | Webhook route in gateway directory | Verification route(s) found | Initial review note |
|---|---|---|---|
| 2Checkout | Yes | verify, status | Signature validation is present in webhook and verify code; canonical signature input, amount/currency binding, replay and atomicity need line-by-line review. |
| Adyen | Yes | verify, status | HMAC header check present; notification-item handling, event dedupe and transaction/wallet atomicity require deeper review. |
| Authorize.Net | Yes | verify, status | Signature-check path present; event authenticity, duplicate notifications, refunds/voids and amount/currency matching require deeper review. |
| dLocal | Yes | verify, status | Signature-check path present; provider status lookup and idempotent wallet mutation require deeper review. |
| eWAY | No | verify, status | Verification path updates transaction status and invokes wallet credit; confirm server-to-server verification, race handling and transaction atomicity. |
| iPay88 | Yes | verify, status | Signature checks present in both webhook and verify; exact signing canonicalization and replay protection need review. |
| Klarna | Yes | status | Webhook handler performs order-detail retrieval and has a duplicate marker; review signature/authentication and ensure all state and ledger changes share one DB transaction. |
| Mollie | Yes | verify, status | Handler performs provider payment lookup and uses a provider-payment idempotency key; transaction status is updated within the same transaction callback as wallet credit, but event identity/authentication and amount binding require review. |
| PayFast | Yes | verify, status | Signature validation present; confirm ITN source verification, replay, amount/currency and atomicity. |
| PayPal | No | verify, details | Verification code retrieves provider capture/order data and uses a PayPal order idempotency key; confirm ownership binding, capture state, exact expected amount/currency and retry/concurrency behavior. |
| PaySafe | Yes | verify, status | Signature-check and raw-body-related code present; confirm exact raw bytes and transaction scope. |
| Paystack | Yes | verify, status | Webhook checks `x-paystack-signature`, but currently computes the candidate raw body using `JSON.stringify(body)`; this may not equal the original HTTP bytes. Must verify framework raw-body availability and exact HMAC input before acceptance. |
| Paytm | Yes | verify, status | Checksum/signature validation present; verify server-side status, merchant identity, amount/currency and duplicate event behavior. |
| PayU | Yes | verify, status | Hash verification present; verify reverse-hash algorithm, canonical fields, amount/currency and replay handling. |
| Stripe | No | verify, verified, verify-intent | Verification endpoints retrieve Stripe objects and check provider status; inspect all flows for client-supplied object ownership, metadata binding and concurrency. No webhook route found in this directory. |

## Important initial observations
1. The mere presence of a function named `verify`, `signature`, `hash` or `idempotencyKey` is not proof of secure payment processing.
2. Every gateway must be checked for: authenticated provider origin; exact raw-body/canonical signature bytes; timestamp/nonce/event replay handling; merchant/account identity; server-side provider lookup; immutable binding to the original user, transaction, amount and currency; monotonic state transitions; duplicate/concurrent delivery; atomic transaction + ledger credit; fees; refunds/reversals/chargebacks; unknown provider outcomes; audit trail and reconciliation.
3. The inspected compiled routes are runtime artifacts. They are not yet proven to map to a complete, reproducible maintainable backend source tree. No backend build or clean command was run.
4. The mobile app contains distinct FIAT, SPOT, ECO and Futures deposit data sources/repositories; this gateway inventory does not close the cross-client API contract audit.
5. The frontend package has a pnpm lockfile; the backend package has package-lock v3; the mobile package has pubspec.lock. Their toolchain versions and dependency graph compatibility still require deterministic install and build verification.
6. This is a first static inventory. No gateway is certified safe, complete or production-ready by this document.

## Next review sequence
- Extract each gateway's complete create → provider response → callback/return → provider verification → transaction state → wallet mutation path.
- Compare each gateway route to the frontend and Flutter request/response fields.
- Trace refunds, disputes, payout/withdrawal callbacks and admin approval paths.
- Verify global HTTP parser raw-body behavior and global route authentication/authorization.
- Recover exact backend source provenance before any backend remediation or build.
- Record each gateway's evidence, test cases and disposition in a follow-up matrix; keep unresolved items open.

## Validation performed
- SHA-256 for both canonical ZIPs.
- ZIP testzip integrity for both archives.
- Extracted archive route/file inventory.
- Static symbol scan of fiat gateway webhook, verify and status handlers.
- No dependency install, no runtime test, no provider API call, no customer data access, no server access, no database write, no transaction and no production change.
