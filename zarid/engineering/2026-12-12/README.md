# ZARID Engineering — 2026-12-12

This directory contains dated, evidence-backed engineering records for the owner-designated ZARID web and mobile working baselines.

## Canonical working baselines (owner-designated)

These supersede the earlier original ZIPs as active engineering inputs. They are **not release candidates**.

- Web `final-zarid-offline-working.zip`: 93,469,205 bytes; 53,159 ZIP entries; 10 modified files; owner-provided SHA-256 `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d`.
- Mobile `zarid-mobile-offline-working.zip`: 11,254,798 bytes; 3,642 ZIP entries; 41 modified files and 3 new files; owner-provided SHA-256 `7c1cce17ebec467a8d5db136d3b174f43c37c4bd0c9646282e082bb2819db726`.

Both files were located in Library under `/HamiFund/`; listed sizes match. Raw-byte materialization was denied by the Files service in this session, so these hashes are recorded as owner-provided and were not independently recomputed here. See [canonical baseline transition 007](canonical-working-baseline-transition-007.md).

Do not use the former `final.zip` and `zarid-mobile.zip` as active development inputs. Preserve the two working baselines. Do not upload them or call them release-ready.

## Evidence records

1. [Fiat gateway static inventory 001](fiat-gateway-static-inventory-001.md) — 15 fiat gateway directories and initial route inventory.
2. [Private WebSocket authorization review 002](private-websocket-authorization-review-002.md) — caller-supplied user identity on private sockets; P0.
3. [Mobile release and toolchain review 003](mobile-release-and-toolchain-review-003.md) — Android debug signing in Release, iOS identity/deployment inconsistencies, missing build tools.
4. [Fiat webhook auth and credit integrity review 004](fiat-webhook-auth-and-credit-integrity-review-004.md) — conditional/missing signature acceptance and wallet/ledger integrity findings; P0.
5. [Vendor release context and version decision 005](vendor-release-context-and-version-decision-005.md) — exact Core version unknown; do not silently mix a major v7 Rust migration into the Node runtime.
6. [Secret exposure scan 006](secret-exposure-scan-006.md) — first-pass scan, no high-confidence credential patterns; manual triage remains open.
7. [Canonical working baseline transition 007](canonical-working-baseline-transition-007.md) — owner-designated web/mobile baselines, Library metadata check, and raw-byte verification limitation.

## Current release gate status

- G0 Stage 0 evidence: IN PROGRESS.
- G1 backend source provenance: BLOCKED — exact matching maintainable backend source/build identity not recovered.
- G2 integrated architecture: OPEN.
- G3 implementation: OPEN — no complete implementation approved.
- G4 dependency/supply-chain readiness: OPEN.
- G5 automated/integration verification: OPEN.
- G6 release build/signing verification: OPEN.
- G7 independent review and owner approval: OPEN.
- G8 deployment authorization: NOT STARTED; requires separate explicit owner approval.

## Confirmed release blockers

- Private WebSocket routes do not enforce server-side authentication consistently; original clients send userId as query identity.
- Several fiat webhook handlers allow signature verification to be skipped when signature/config is absent; 2Checkout directly mutates wallet balance and Adyen separates transaction completion from wallet credit.
- Android Release currently signs with the debug signing configuration.
- Backend compiled runtime provenance is not reproducible from the archived source tree; backend `bundle` deletes dist before compiling and must not be run until exact source recovery.
- Full Node/Flutter/iOS dependency installs and tests have not been completed in a controlled build environment.
- Raw-byte access to the owner-designated Library working ZIPs must be resolved before archive-level continuation and independent hash recomputation.

## Working rules

- Preserve the owner-designated working ZIPs.
- Do not upload intermediate artifacts.
- Do not run destructive backend clean/build commands until source provenance is established.
- No production server changes, service restarts, migrations, provider transactions, Mainnet actions or app-store submissions without separate approval.
- Each follow-up report must identify source paths, line ranges, evidence, tests, result, artifact hash and unresolved work.


## Architecture and execution control (2026-12-12)

- [ZARID Final Target Architecture v1.1](../../architecture/2026-12-12/ZARID-FINAL-ARCHITECTURE-v1.1.md) — consolidated English target architecture for all domains.
- [Seven-Day Execution Roadmap v1.0](ZARID-7-DAY-EXECUTION-ROADMAP-v1.0.md) — gated daily plan for Web, Android, iOS, backend, financial integrity and release verification.
- [Day 1 Execution Log 001](DAY-1-EXECUTION-LOG-001.md) — task-level execution status and evidence checklist.

**Execution control:** Day 1 is IN PROGRESS. D1.1 (obtaining the exact archive bytes) is BLOCKED pending attachment of the two owner-designated ZIPs or an authorized raw-byte path. The previously recorded hashes remain owner-provided and have not been independently recomputed. Production and deployment remain unauthorized.


## Detailed Day 1 execution control

- [Day 1 Detailed Execution Playbook v1.0](DAY-1-DETAILED-EXECUTION-PLAYBOOK-v1.0.md) — 17 work packages (D1.1–D1.17), acceptance criteria, archive integrity and safe extraction, historical remediation carry-forward checks, Backend/API/security/financial audits, Web/Mobile readiness, toolchain, secrets, architecture conformance, timeboxes and seven-day alignment.
- The owner will attach the two canonical working ZIPs after this plan is recorded. D1.1 remains BLOCKED until exact bytes are available; owner-provided hashes are not independently verified.
- Historical findings from final.zip and zarid-mobile.zip are to be revalidated against the canonical working ZIPs, not presumed to persist and not blindly reapplied.


## Day 1 / Day 2 continuation — 2026-12-12

- [Day 2 Execution Log 001](DAY-2-EXECUTION-LOG-001.md) — work-package statuses and blockers.
- [Day 2 Execution Report 001](DAY-2-EXECUTION-REPORT-001.md) — WebSocket, webhook, financial remediation contracts and regression-test acceptance.
- The owner-provided Dropbox link was resolved to the canonical Web ZIP; metadata confirms the expected 93,469,205-byte size. Binary bytes could not be retrieved into the inspection environment; Dropbox's 5 MiB text-extraction limit applies. The owner-provided SHA-256 remains unverified.
- Day 1 remains PARTIAL. Mobile archive work is completed at the documented static/remediation level; Web archive hash/inventory and cross-client/backend provenance maps remain open.
- Day 2 remains PARTIAL/BLOCKED: exact maintainable Backend source revision and reproducible build provenance are not established. Security and financial remediation contracts are design deliverables only; no backend patch was applied.


## Web client execution evidence — 2026-12-12

- [Web Day 1 verification and remediation report](web/D1-WEB-REMEDIATION-REPORT-001.md) — canonical Web archive hash/integrity independently verified; safe inventory completed; seven isolated source changes and focused static checks recorded.
- Web remains **PARTIAL / NOT RELEASE READY**: full framework build/tests, missing source modules, backend provenance, server-side WebSocket authorization and financial integrity gates remain open.


## Financial-core and repository-boundary review

- [HamiFund financial-core readiness review 001](hamifund-financial-core-readiness-review-001.md) — confirms HamiFund is a separate Motoko/ICP prototype, not ZARID's Node backend source; documents caller-bound authorization, durable idempotency, persistent posting and API exposure blockers.


## Current Dropbox link verification — 2026-12-12

- [Dropbox canonical archive access checkpoint 002](DROPBOX-CANONICAL-ARCHIVE-ACCESS-CHECKPOINT-002.md) — both newly supplied links resolve to the expected ZIP filenames and byte sizes in `/ZARID/TEMP-TRANSFER-20261212/`; current Dropbox revision identities are recorded.
- Important distinction: the Web archive's prior independent SHA-256 and safe ZIP inventory are documented in [Web Day 1 verification report](web/D1-WEB-REMEDIATION-REPORT-001.md). The newly supplied Dropbox revision has matching filename/size, but byte-for-byte equivalence to that prior verified copy has not been recomputed in this session. The recorded owner SHA-256 remains the expected digest.
- The prior Mobile D1-R01..D1-R15 suite records independent verification of a 11,254,798-byte archive. The current Dropbox revision has matching filename/size; exact revision equivalence is not newly recomputed here.

## P0 implementation contract

- [P0 Security and Financial Remediation Specification v1.0](P0-SECURITY-FINANCIAL-REMEDIATION-SPEC-v1.0.md) — durable idempotency, ledger invariants, gateway webhook verification, SPOT deposit/order state machines, UNKNOWN outcome handling, WebSocket authorization, session contract, cross-client API parity and acceptance tests.
- This is a normative implementation contract. It does not claim that backend code patches have been applied. Exact backend source/runtime provenance remains a hard prerequisite.


## Unified Web / Mobile readiness

- [Cross-Client Readiness and Parity Matrix 001](CROSS-CLIENT-READINESS-PARITY-MATRIX-001.md) — consolidates recorded Web and Mobile evidence by domain, separates client containment from backend proof, defines API parity fields and immediate shared work packages.
- Decision remains: Web, Android, iOS and unified ZARID are NOT RELEASE READY. No release gate is promoted based solely on client-side controls.

## Day 3 API contract and cross-client test plan

- [Day 3 API Contract and Cross-Client Test Plan 001](DAY-3-API-CONTRACT-AND-CROSS-CLIENT-TEST-PLAN-001.md) — defines a common API inventory schema, operation request/response semantics, Web/Android/iOS parity acceptance, and contract/auth/idempotency/financial/recovery test groups.
- This is a contract and test plan only. Exact current archive bytes, backend source provenance, implementation and test execution remain blocked/open. No release gate is promoted by this document.


## Provenance and P0 test controls — 2026-12-12

- [Backend Source Provenance and Build Gate ADR-001](BACKEND-SOURCE-PROVENANCE-AND-BUILD-GATE-ADR-001.md) — formalizes the closed build gate, source recovery paths, required evidence and prohibited destructive build actions.
- [P0 Regression Test Traceability Matrix 001](P0-REGRESSION-TEST-TRACEABILITY-MATRIX-001.md) — maps authentication, WebSocket, webhook, ledger, SPOT, withdrawal, parity and reconciliation controls to deterministic acceptance tests.
- Both documents are **design/control records only**. No new Backend implementation or regression test execution is claimed. Build and release gates remain CLOSED / NOT READY until source provenance and exact canonical archive bytes are established.

## Backend source repository boundary review

- [Backend Source Repository Boundary Review 001](BACKEND-SOURCE-REPOSITORY-BOUNDARY-REVIEW-001.md) — read-only inspection of the known GERAM-ICP ZAR, HamiFund and engineering repositories. Neither ZAR nor HamiFund is the missing maintainable Node/TypeScript source revision for the archived ZARID runtime; G1 remains BLOCKED.


## Day 3 continuation — financial-core execution control

- [Day 3 Execution Log 001](DAY-3-EXECUTION-LOG-001.md) — records financial-core work packages, API parity fields, ledger invariants and carry-forward blockers. Day 3 is preparation partial; implementation remains blocked by canonical archive byte verification and Backend source provenance.


## Dropbox Web archive access recheck 003

- [DROPBOX-WEB-ARCHIVE-ACCESS-RECHECK-003](DROPBOX-WEB-ARCHIVE-ACCESS-RECHECK-003.md) — confirms current shared-link/file identity, revision and permissions; raw-byte transfer to the inspection workspace remains blocked, so exact SHA-256 and ZIP inventory are not re-verified for this Dropbox revision.

## Backend current working archive review — 2026-12-12

- [Backend Day 2 security and financial-path review 001](backend/D2-BACKEND-SECURITY-FINANCIAL-REVIEW-001.md) — independently revalidated the local Web working archive and traced backend source/Dist, private WebSocket identity, Spot deposit, Spot withdrawal, Spot order, money representation and idempotency.
- Current local Web archive: 93,469,205 bytes; SHA-256 `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d`; ZIP integrity PASS. Current Dropbox object byte identity remains unverified.
- Backend provenance remains BLOCKED: 215 TypeScript files outside `dist/`, only 2 under `backend/src/`, versus 1,617 compiled API route JS files. No build was run.
- Static P0 findings remain OPEN: private WebSocket user identity spoofing; SPOT deposit completed-before-credit failure; withdrawal approval state mismatch; provider order before local reserve; DOUBLE money fields; non-durable idempotency.
- No Backend patch, Production action, database mutation, provider transaction, Mainnet operation or release approval is claimed.

## Fiat gateway callback review — 2026-12-12

- [Gateway Webhook Review 001](backend/D2-GATEWAY-WEBHOOK-REVIEW-001.md) — static inventory of 15 gateway directories, 12 webhook handlers and 15 verify handlers. Confirms P0 fail-open signature paths, 2Checkout client-status self-credit path, PayFast fail-open ITN validation, direct wallet balance mutations and amount/currency validation gaps. Paystack raw-body handling and Adyen status/credit atomicity are additional P1 findings.
- No provider sandbox/live API call or payment operation was performed. Gateway routes remain NOT RELEASE READY pending source recovery, permanent fixes and provider-specific tests.

- Gateway follow-up: the authenticated PayFast and Authorize.Net verify endpoints also trust caller-supplied status/local pending references without provider-authoritative server-side verification. See Addendum 1 in [Gateway Webhook Review 001](backend/D2-GATEWAY-WEBHOOK-REVIEW-001.md). The 2Checkout, PayFast and Authorize.Net customer-facing verify routes are all P0 self-credit blockers.

- Backend financial-core follow-up: the archived WalletService is not a general double-entry ledger; the only `ecosystemPrivateLedger` tracks ecosystem off-chain difference. See BE-LEDGER-001 in [Backend Day 2 review 001](backend/D2-BACKEND-SECURITY-FINANCIAL-REVIEW-001.md). Chapter 5's general ledger gate remains BLOCKED.
