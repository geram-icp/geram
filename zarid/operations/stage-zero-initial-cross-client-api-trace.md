# Stage 0 Execution Record — Initial Cross-Client and Financial API Trace

**Date:** 2026-12-12  
**Execution mode:** Offline, read-only inspection of the already approved canonical archives  
**Status:** IN PROGRESS — initial critical-path slice mapped; full web/mobile/backend trace remains open  
**No Production access or mutation was performed.**

## 1. Evidence baseline

| Artifact | Identity | Evidence |
|---|---|---|
| Server/application archive | `final.zip` | 93,470,232 bytes; SHA-256 `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`; 53,159 entries; ZIP integrity PASS |
| Flutter mobile archive | `zarid-mobile.zip` | 11,099,498 bytes; SHA-256 `0db876c81a3cf52539aa1a460cf1cb91264cf7899e5cddaeec7728e69e33b971`; 3,639 entries; ZIP integrity PASS |
| Backend API specification | `opt/zarid-deploy/backend/frontend/public/swagger.json` | OpenAPI document contains 462 paths |
| Backend route implementation artifacts | `opt/zarid-deploy/backend/dist/src/api/` | Compiled JavaScript route artifacts are present; only two TypeScript files were found under `backend/src/` in the earlier archive inventory |
| Web client source | `opt/zarid-deploy-staging/frontend-544/` | Next.js app tree present; this archive path is not proof of deployed web source/version |
| Mobile source | `lib/` | Flutter 5.2.0+1 / Dart SDK constraint ^3.5.0; 1,195 Dart files in the prior inventory |

The archive identity is reused from the previously completed review; no full archive re-audit was performed.

## 2. Important source-provenance distinction

The canonical archive contains at least two distinct application roots:
- Backend: `opt/zarid-deploy/backend/`
- Web frontend: `opt/zarid-deploy-staging/frontend-544/`

The names indicate different deployment/staging roots, but do not prove which exact tree is live. The earlier baseline server audit reported insufficient source/release metadata, no confirmed `/var/www/zarid` or `/var/www/zarid.ir` path, an `/opt/zarid` directory with limited inspected depth, and a PM2 permission error. Therefore **deployed source provenance remains UNKNOWN** until an authorized read-only host audit identifies the actual process working directories, release identifiers and build provenance.

The backend TypeScript source is incomplete in the archive relative to the compiled `dist/src` route tree. Compiled artifacts and Swagger are useful evidence for route shape, but are not a substitute for maintainable source, deployed-version verification or runtime tests.

## 3. Initial mobile-to-backend critical-path matrix

The route contracts below are cross-checked against the archived OpenAPI file and compiled backend route paths. This is a static archive mapping, not a live API test.

| Mobile capability | Mobile source / call | Backend contract and handler artifact | Initial result / open issue |
|---|---|---|---|
| Login | `auth_remote_data_source.dart`: POST `/api/auth/login/flutter`, email/password | OpenAPI POST; `dist/src/api/auth/login/flutter.post.js` | Route and request fields align. Mobile logs response headers and full response data; privacy/security correction required. |
| Registration | GET `/api/auth/pow/challenge?action=register`, then POST `/api/auth/register`; sends firstName, lastName, email, password, optional ref, powSolution | OpenAPI GET challenge and POST register; `dist/src/api/auth/pow/challenge.get.js`, `dist/src/api/auth/register/index.post.js` | **Contract mismatch risk:** OpenAPI marks `ref` required, while mobile includes it only when referralCode is non-null. Confirm deployed validation and make the contract explicit before release. |
| Logout | POST `/api/auth/logout` | OpenAPI POST; `dist/src/api/auth/logout.post.js` | Route exists. Confirm cookie/session revocation semantics and mobile local cleanup behavior in a non-production test. |
| Token refresh | POST `/api/auth/refresh` | Mobile constant exists; **no matching refresh route appeared in the inspected archived auth route list or 462-path OpenAPI inventory** | **Unmatched / unresolved.** Do not assume refresh works. Verify whether another session/cookie mechanism is intended, or whether the mobile endpoint is stale. |
| Wallet list | GET `/api/finance/wallet?page=&perPage=100&sortOrder=asc` | OpenAPI GET; `dist/src/api/finance/wallet/index.get.js` | Route and pagination parameter names align. Mobile expects `items` plus `pagination.totalPages`; verify exact runtime response envelope and pagination limits. |
| Wallet detail | GET `/api/finance/wallet/{type}/{currency}` | OpenAPI GET; `dist/src/api/finance/wallet/[type]/[currency]/index.get.js` | Route shape aligns. Response model and balance semantics still need exact schema and ledger tracing. |
| Deposit methods | GET `/api/finance/currency?action=deposit&walletType=...`; GET `/api/finance/currency/FIAT/{currency}?action=deposit` | OpenAPI currency list and currency type/code routes; corresponding `dist/src/api/finance/currency/` handlers | Route family exists. Mobile logs full response and gateway/method payloads; redact personal/payment data. |
| Fiat deposit | POST `/api/finance/deposit/fiat` with methodId, amount, currency, customFields | OpenAPI POST; `dist/src/api/finance/deposit/fiat/index.post.js` | Route and required fields align at a high level. Gateway callback, idempotency, ledger posting and final settlement require deeper trace. |
| Spot deposit | POST `/api/finance/deposit/spot` | OpenAPI POST; `dist/src/api/finance/deposit/spot/index.post.js` | Route exists. On-chain confirmation, duplicate transaction handling and ledger effect remain unverified. |
| Fiat withdrawal | POST `/api/finance/withdraw/fiat` | OpenAPI POST; `dist/src/api/finance/withdraw/fiat/index.post.js` | Route exists. Mobile payload and exact approval/limits/ledger/reversal path require detailed inspection. |
| Spot withdrawal | POST `/api/finance/withdraw/spot` | OpenAPI POST; `dist/src/api/finance/withdraw/spot/index.post.js` | Route exists. Authorization, address validation, step-up, queue, custody and finality require detailed inspection. |
| Ecosystem withdrawal | POST `/api/ecosystem/withdraw` | OpenAPI POST; matching compiled ecosystem route must be located in the wider route tree | Route documented in OpenAPI. Do not equate it with ICP/ICRC ZAR withdrawal without Canister/asset verification. |
| Internal transfer | GET `/api/finance/wallet/transfer-options`; GET `/api/finance/currency`; GET `/api/finance/transfer/validate?uuid=...`; POST `/api/finance/transfer` | OpenAPI GET/POST; `dist/src/api/finance/wallet/transfer-options.get.js`, `dist/src/api/finance/transfer/validate.get.js`, `dist/src/api/finance/transfer/index.post.js` | Route family aligns. OpenAPI requires fromType, toType, amount, fromCurrency and transferType. Need verify mobile's actual request body, recipient mapping and transaction posting/atomicity. |
| Transaction history | GET `/api/finance/transaction`; GET `/api/finance/transaction/{id}` | OpenAPI GET; `dist/src/api/finance/transaction/index.get.js`, `[id]/index.get.js` | Route family aligns. Mobile query/filter names, pagination and response model need exact field-by-field comparison. |
| Spot orders | POST/GET `/api/exchange/order`; DELETE `/api/exchange/order/{id}` | OpenAPI POST/GET/DELETE; `dist/src/api/exchange/order/index.post.js`, `index.get.js`, `[id]/index.del.js` | Route and main request fields align. Mobile fabricates a local pending order ID/object if response lacks expected fields; this can display an unconfirmed order as if accepted. Must replace with explicit pending/error state and server reconciliation before financial release. |

### API contract observations

- The archived Swagger document declares API-key authentication for wallet, transaction, transfer and exchange routes. Actual mobile cookie/header/CSRF behavior must be checked against the shared Dio client and deployed auth middleware.
- The mobile wallet client expects a paginated object with `items` and `pagination.totalPages`; OpenAPI defines pagination parameters, but response envelope must be confirmed from the exact handler and integration tests.
- The mobile registration call conditionally omits `ref`, while the archived OpenAPI schema marks it required. This is a concrete contract inconsistency requiring resolution.
- The mobile refresh constant/call has no matching archived `/api/auth/refresh` route in the inspected OpenAPI and auth route tree. Treat as unresolved, not as a working refresh mechanism.
- The order repository's synthetic fallback object is not proof of exchange acceptance. Only a server-confirmed order ID/status and subsequent reconciliation can establish acceptance.
- No endpoint in this matrix is marked production-verified.

## 4. Immediate P0 risks and actions

| ID | Finding | Severity | Required action |
|---|---|---|---|
| S0-001 | Deployed source/release provenance unresolved | P0 | Read-only host mapping of process executable, working directory, release symlink, commit/build metadata and deployed artifact hashes |
| S0-002 | Mobile refresh endpoint not matched to archived backend contract | P0 | Trace auth/session/cookie implementation; define and test the actual refresh/renewal contract |
| S0-003 | Mobile auth logging exposes response headers and response bodies; registration logs user-identifying fields | P0 | Redaction design and source remediation proposal; no source changes in this inspection |
| S0-004 | Mobile registration referral field contract mismatch | P1 | Align required/optional semantics and test with/without referral code |
| S0-005 | Mobile order client fabricates fallback order object on unexpected response | P0 | Remove success-like fallback behavior in a separately approved implementation; require server confirmation |
| S0-006 | Deposit/withdraw/transfer ledger, idempotency and authorization effects not yet traced end-to-end | P0 | Trace each handler through services/models/transactions and test reversals, duplicate requests and recovery |
| S0-007 | Web API inventory and web/mobile journey parity not yet completed | P0 | Inventory web API clients/hooks/actions and map them to exact handlers and mobile equivalents |
| S0-008 | Runtime API behavior and actual deployed version not tested | P0 | Authorized non-production contract tests after deployed provenance is established |

## 5. Stage-zero execution status

- Canonical archive identities: previously verified; reused.
- Mobile critical API route family: initial static mapping started.
- Backend OpenAPI path inventory: 462 paths confirmed from archived Swagger.
- Backend compiled handler paths: initial critical route families located.
- Web client API mapping: NOT STARTED.
- Full mobile API mapping: IN PROGRESS.
- Request/response schema deep comparison: PARTIAL.
- Authorization and session middleware trace: NOT STARTED.
- Financial ledger mutation trace: NOT STARTED.
- Production source provenance: UNKNOWN.
- Live runtime verification: NOT PERFORMED.
- No code, configuration, database, wallet, ledger, customer data, Canister, mainnet or Production service was changed.

## 6. Next execution sequence

1. Finish detailed request/response and auth mapping for mobile wallet, deposits, withdrawals, transfers, transactions and Spot orders.
2. Trace the corresponding backend handlers through service/model/database calls, identifying balance mutations, transaction boundaries, idempotency, reversals and external-provider interactions.
3. Inventory web API calls and compare the same journeys across web and mobile.
4. Produce a host-side read-only provenance/topology package to resolve deployed source and process identity; reuse the existing baseline audit and do not repeat already completed checks.
5. Update the implementation backlog only when evidence justifies a status transition.

**Safety boundary:** this record authorizes no remediation, deployment, restart, migration, credential rotation, external payment, customer transaction, Canister operation or Production release.
