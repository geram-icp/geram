# ZARID Cross-Client Readiness and Parity Matrix 001

Date: 2026-12-12
Branch: zarid/complete-release-engineering-20261212
Status: EVIDENCE CONSOLIDATION — NOT RELEASE READY
Inputs: Web D1 report 001; Mobile D1-R01..D1-R15; target architecture v1.1; Day 2 report 001; Issue #3.

## 1. Purpose and evidence discipline

This matrix consolidates the currently recorded Web and Mobile evidence against the unified ZARID target architecture. It distinguishes client-side containment from verified backend behavior. A safe client implementation does not prove that the backend enforces the same rule. A feature is not release-ready merely because the UI is hidden or a request throws an unsupported error.

Status vocabulary:
- VERIFIED-STATIC: source-level/static assertion recorded; runtime/build not necessarily run.
- CONTAINED: unsafe client path is disabled or fails closed; backend may remain unverified.
- OPEN: required evidence or implementation is missing.
- BLOCKED: prerequisite unavailable.
- UNKNOWN: no sufficient evidence to classify.
- NOT-RELEASE-READY: any critical gate remains open.

## 2. Cross-client matrix

| Domain / journey | Web evidence | Mobile evidence | Backend / shared contract | Current decision |
|---|---|---|---|---|
| Canonical archive identity | Prior Web report: 93,469,205 bytes; SHA-256 independently verified; ZIP integrity PASS; 53,159 entries; safe inventory PASS | Prior Mobile report: 11,254,798 bytes; SHA-256 independently verified; ZIP integrity PASS; 3,642 entries; safe inventory PASS | Current Dropbox revisions match filenames and sizes; byte equivalence to prior verified revisions not recomputed in this session | Prior baseline evidence accepted; current Dropbox revision equivalence UNKNOWN |
| Login / session renewal | Web report records cookie-based auth assumptions for protected sockets and CSV export no longer reads localStorage bearer token | Mobile uses GET /api/auth/session, secure storage, single-flight renewal; safe-method-only automatic 401 replay | Backend session response, rotation, expiry, revocation, CSRF and role enforcement not integration-tested | CONTAINED / backend verification OPEN |
| Credential storage / leakage | No repository-wide Web localStorage token match in reported scan; token-like WS query params stripped | Access/session/CSRF values use secure storage; legacy refresh-token key deleted; targeted sensitive-log redaction | Full secret scan, backend logs and CI artifact scan still required | STATIC CONTAINMENT; full security gate OPEN |
| Private WebSockets | Web token query stripping and relative URL normalization; same-origin cookie model not runtime-tested | Native support connector requires access token, session ID and CSRF headers; no private notification socket callsite found | Server-side auth metadata, identity derivation, resource ownership, expiry/revocation and event authorization unverified | CONTAINED; P0 backend authorization OPEN |
| User/admin authorization | Unknown admin routes inherit global /admin permission; regex escaping and refresh authorization flow fixed in Web patch | Client role UI not authority; backend enforcement not tested | Need full route-to-permission matrix and negative tests | Web static remediation verified; server gate OPEN |
| Orders | REST polling used; no token-bearing socket query | REST order queries; create requires server-issued ID; no synthetic timestamp IDs | Durable reserve, provider submission, actual fills, fees, cancel, expiry, unknown outcome and reconciliation unverified | CONTAINED; P0 backend lifecycle OPEN |
| SPOT deposit | Initiation remains blocked; status via REST | Address generation/deposit creation throws UnsupportedError; REST verification does not equate provider COMPLETED with wallet credit | Atomic provider confirmation + unique operation + balanced journal + wallet projection not verified | MUST REMAIN DISABLED |
| ECO deposit | Flow blocked pending complete supported backend lifecycle | Address generation/monitoring unsupported; unlock endpoint does not re-enable deposit | Authenticated address ownership, deposit observation and ledger credit unverified | MUST REMAIN DISABLED |
| Wallet balances | UI is a presentation layer; no ledger authority | Wallet models/UI present; client not accepted as ledger authority | Ledger-to-wallet projection, liabilities, reserves, frozen/pending buckets and reconciliation unverified | DISPLAY ONLY; financial correctness OPEN |
| Fiat deposits / gateways | Web archive includes gateway-related UI; no current source-level parity matrix in reports | Mobile payment/log redaction and session controls reported; provider contract not validated | Raw-body signature, merchant identity, amount/currency, replay, idempotency, fees, refunds and chargebacks need source/provider verification | P0 backend/gateway gate OPEN |
| Withdrawals / transfers | No full request/response parity evidence | No full request/response parity evidence | UNKNOWN provider outcome must not trigger refund/release; atomic internal transfer and approval controls not proven | OPEN; no real operation |
| ZAR / ICP | No Mainnet or canister action; product UI cannot imply backing or redemption | No Mainnet or canister action; fail-closed ECO | Chain evidence, customer liabilities, treasury, provider and on-chain assets must reconcile; mainnet_deployment_authorized=false | Mainnet NOT AUTHORIZED |
| Crowdfunding / funds / GERAM RWA | No end-to-end investment workflow evidence | No end-to-end investment workflow evidence | Offering eligibility, custody, asset evidence, disclosures, valuation, distributions, redemptions, investor records and legal/accounting controls required | DISABLED / NOT RELEASE READY |
| MLM / commissions | No validated end-to-end financial entitlement trace | No validated end-to-end financial entitlement trace | Eligible genuine sales only; commission proposals must be approved and posted through Ledger, never direct wallet credit | OPEN; no commission posting |
| Marketing / Sales / CRM | Web has CRM/admin UI; CSV export bearer-token path removed | Mobile feature parity not established | Attribution, quote/order, payment, fulfillment and commission events need versioned contracts | PARTIAL / parity OPEN |
| Localization | Web locale config and loader constrained to bundled en and fa catalogs | Mobile localization inventory exists; full parity not recorded | Shared terminology and locale fallback rules not verified | Web static fix; parity OPEN |
| Notifications / support | Private notification socket disabled in prior containment; server-side delivery policy not verified | Private notification socket absent; support socket uses authenticated connector | Per-user subscription authorization, support ticket ownership, event minimization and revocation tests required | CONTAINED / backend OPEN |
| Android release | Not applicable | Android INTERNET permission and source/config changes reported; release signing, merged manifest, platform build and artifact verification remain open | Production API origins and auth contract need verification | NOT RELEASE READY |
| iOS release | Not applicable | Deployment/permission metadata adjusted; Team ID, bundle ID, provisioning, signing, archive and Xcode build remain open | Same shared API/security requirements | NOT RELEASE READY |
| Reproducible build | pnpm/node_modules unavailable in prior static environment; full Next build not run | Flutter/Dart/JDK/Gradle/Xcode/CocoaPods unavailable; no analyzer/tests/APK/AAB/IPA | Backend source-to-runtime provenance unresolved; no clean build until exact source mapping and recoverability | BLOCKED |
| Automated testing | Focused static assertions passed; full TS/ESLint/Vitest/Next build not run | Static YAML/JSON/XML/plist/PNG/Podfile/shell/Gradle wrapper checks passed; Dart tests/builds not run | Contract, integration, concurrency, replay, recovery and reconciliation suites absent/unexecuted | OPEN |

## 3. Shared API contract inventory — required fields

For every endpoint and realtime event used by either client, add one row to a generated or maintained contract inventory with:
1. Stable contract ID and API version.
2. Domain and user journey.
3. HTTP method/path or socket route/event.
4. Web callsite and source line.
5. Mobile callsite and source line.
6. Backend route/handler/service and source line.
7. Authentication/session/CSRF requirement.
8. Required role/scope and resource ownership rule.
9. Request schema including exact types, nullable fields, validation and bounds.
10. Response schema including operation ID and lifecycle state.
11. Canonical error codes, retryability and timeout semantics.
12. Idempotency and correlation identifiers.
13. Financial side effects, ledger journal and reconciliation path.
14. Rate limits, pagination and polling/realtime behavior.
15. Contract tests and evidence links.

No API parity conclusion may be made from endpoint names alone. Compare field names, types, enum values, nullability, error behavior, authorization, retries and financial effects.

## 4. Immediate cross-client work packages

### XC-01 — Extract complete API call inventory
Status: BLOCKED pending exact current Web/Mobile source bytes and backend provenance.
Acceptance: all HTTP and WebSocket callsites enumerated with exact source path/line; generated parity report; no unknown financial callsites.

### XC-02 — Session/auth parity tests
Status: OPEN.
Acceptance: Web, Android and iOS pass login, refresh, concurrent refresh, expiry, logout, revocation, CSRF, unauthorized account access and role-change tests against the same backend contract.

### XC-03 — Private realtime denial tests
Status: OPEN; P0.
Acceptance: unauthenticated, forged user ID, cross-account, cross-ticket, expired and revoked sessions denied server-side; valid owner path passes.

### XC-04 — Financial operation contract tests
Status: OPEN; P0.
Acceptance: all clients send durable idempotency keys; server returns stable operation IDs and explicit states; no optimistic financial success; duplicate/concurrent request does not double post.

### XC-05 — Safe feature availability map
Status: OPEN.
Acceptance: SPOT/ECO deposit, withdrawal, investment, GERAM/RWA and MLM financial actions remain disabled in all clients until backend/domain gates pass. Backend rejects unsupported requests even if a client is modified.

### XC-06 — Android/iOS release parity
Status: OPEN; P1.
Acceptance: identical API base environment selection, auth/session policy, certificate/network security, app identity, permission rationale, error handling and release configuration; platform builds are signed and reproducible.

## 5. Release decision

Web static remediation is PARTIAL. Mobile static remediation is PARTIAL. Both clients contain important fail-closed protections, but the backend financial authority, private route authorization, exact API parity, full dependency/build/test verification and platform signing gates remain open.

**Decision: Web NOT RELEASE READY; Android NOT RELEASE READY; iOS NOT RELEASE READY; unified ZARID NOT RELEASE READY.**

No Production deployment, server upload/restart, database migration, customer transaction, provider transaction, Mainnet/canister/controller/mint/burn/treasury action or app-store submission is authorized by this report.
