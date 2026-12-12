# ZARID Seven-Day Execution Roadmap v1.0
**Start date:** 2026-12-12  
**Target:** Prepare verified final Web, Android and iOS release candidates within seven calendar days, if prerequisites and blockers permit.  
**Execution mode:** parallel workstreams, daily evidence updates, hard release gates.  
**Current status:** Day 1 started; archive bytes not yet available in this session; no release readiness claim.

## Operating rules
1. The only active client baselines are owner-designated `final-zarid-offline-working.zip` and `zarid-mobile-offline-working.zip`. Older `final.zip` and `zarid-mobile.zip` are superseded.
2. Preserve originals. Work on verified copies/branches; never overwrite the owner archives.
3. Recompute SHA-256 independently before extraction or code inspection. Compare exact byte size and hash with owner-provided values.
4. No production server commands, uploads, restarts, migrations, provider transactions, customer-impacting actions, Mainnet operations or app-store submissions in this engineering phase.
5. Do not run destructive clean/build scripts until backend source-to-runtime provenance is proven.
6. No task is complete without evidence: paths/line ranges, commands, environment, output, tests, result, artifact hash and remaining risks.
7. Do not mark a gate passed based on a plan, static assumption, user-provided hash or client-side workaround.
8. If a hard blocker prevents safe completion in seven days, report it immediately and preserve the gate; do not lower acceptance criteria.

## Workstreams
- **WS-A Backend & Security:** source provenance, authorization, APIs, webhook security, operation state machines.
- **WS-B Financial Integrity:** ledger, wallet, idempotency, payments, withdrawals, Spot, treasury and reconciliation.
- **WS-C Web:** archive verification, API parity, UX and reproducible production build.
- **WS-D Mobile:** archive verification, API parity, Android/iOS toolchains, release signing and build.
- **WS-E QA & Release:** contracts, automated tests, security, artifact provenance, rollback and Go/No-Go.

## Seven-day schedule

### Day 1 — Canonical inputs, provenance and system inventory
**Objective:** establish verified inputs and a trustworthy map of the actual code and build system.

Tasks:
- D1.1 Obtain both owner-designated ZIPs as actual conversation attachments or another authorized raw-byte path.
- D1.2 Independently compute SHA-256 and byte size; compare with recorded owner values.
- D1.3 Preserve originals and create isolated working copies only after hash match.
- D1.4 Inventory ZIP entries, file types, top-level layout, symlinks, executable files, nested archives and generated/build artifacts; identify suspicious paths before extraction.
- D1.5 Map Web, Mobile, Backend, API, models, services, compiled dist, configuration, CI, tests and deployment manifests.
- D1.6 Record package manifests, lockfiles, runtime/toolchain declarations and exact versions.
- D1.7 Build an API matrix for every client call: method, path, auth, request fields, response fields, errors, retries and financial effect.
- D1.8 Trace identity/session/auth and every financial mutation from client to handler, service, database and provider.
- D1.9 Inventory WebSocket routes and authorization metadata; inventory gateway callbacks and signature/replay logic.
- D1.10 Establish backend source-to-dist provenance and identify missing source. Do not execute destructive build scripts.
- D1.11 Record baseline test/build capability and unavailable toolchains.
- D1.12 Publish Day 1 evidence report and update issue/checklist.

**Day 1 deliverables:** independently verified archive manifest; source/runtime map; API parity matrix; auth/financial flow maps; toolchain matrix; prioritized blocker register.
**Exit criteria:** both archives independently hash-verified and safely inventoried; unknowns explicitly recorded. Backend provenance may remain a blocker but must be conclusively characterized.
**Hard stop:** if archive bytes cannot be accessed or hashes mismatch, do not claim inventory or continue against unverified inputs.

### Day 2 — Backend provenance, security and critical financial remediation design
- D2.1 Recover exact maintainable backend source revision matching runtime artifacts.
- D2.2 Verify source-to-dist mapping, build scripts, lockfiles and reproducible build in disposable environment.
- D2.3 Review WebSocket route auth and deny-by-default authorization.
- D2.4 Review all gateway webhook raw-body signature verification, provider lookup, amount/currency/account checks, replay and idempotency.
- D2.5 Specify safe remediation for P0/P1 findings and add regression tests.
- D2.6 Trace deposit, withdrawal, transfer, refund, reversal, fee and approval paths.
- D2.7 Document unresolved vendor/provider behavior and legal/geographic constraints.
**Deliverables:** provenance report, security threat map, remediation patches/design, regression test plan.
**Exit:** backend changes are made only against proven source; no patch against unexplained compiled artifacts.

### Day 3 — Financial core, API contract and Spot integrity
- D3.1 Finalize API contract and Web/Mobile parity matrix.
- D3.2 Verify ledger posting, double-entry balance, exact decimal handling and operation-level unique idempotency.
- D3.3 Verify wallet projections, reserve/release and concurrency behavior.
- D3.4 Correct Spot deposit atomicity and durable idempotency.
- D3.5 Correct Spot order reserve-before-submit, fills, fees, partial fills, cancel and unknown outcomes.
- D3.6 Ensure withdrawal UNKNOWN never triggers unsupported automatic refund/release.
- D3.7 Verify treasury/customer/provider/on-chain segregation and reconciliation.
**Deliverables:** financial state diagrams, API contract, tested financial remediation.
**Exit:** all critical financial paths have deterministic state transitions and regression coverage.

### Day 4 — Web release candidate
- D4.1 Apply approved backend/API contract changes to Web.
- D4.2 Fix type, lint, dependency and production build issues.
- D4.3 Test identity/session, authorization, wallet, deposit/withdrawal, transfer, Spot and ZAR journeys.
- D4.4 Verify Marketing, Sales, MLM and Tools screens against actual backend capabilities; disable unsafe/incomplete actions rather than simulate success.
- D4.5 Test responsive layouts, error states, accessibility-critical flows and browser compatibility.
- D4.6 Produce reproducible Web RC, source revision, build logs and checksums.
**Deliverables:** Web RC and test evidence.
**Exit:** production build reproducible; critical user journeys pass; no P0/P1 client/API mismatch.

### Day 5 — Android and iOS release candidates
- D5.1 Apply approved API/auth changes to Mobile.
- D5.2 Verify session renewal, secure storage and logout/session invalidation.
- D5.3 Test wallet, financial operations, order status and ZAR journeys; fail closed where backend support is not verified.
- D5.4 Verify Android merged manifest, permissions, package ID, release signing and artifact.
- D5.5 Verify iOS bundle ID, team, certificates, profiles, entitlements, deployment target and archive.
- D5.6 Run formatter, analyzer, unit/widget/integration tests and platform builds.
- D5.7 Produce artifact hashes and build provenance.
**Deliverables:** signed Android RC; signed iOS archive/RC if signing infrastructure is available; test evidence.
**Exit:** valid release identity and reproducible builds. Missing Apple signing/toolchain is a blocker, not a pass.

### Day 6 — Integrated QA, security and recovery
- D6.1 Execute end-to-end Web/Android/iOS contract tests against disposable non-production backend.
- D6.2 Test duplicate, concurrent, delayed, reordered and replayed requests.
- D6.3 Test provider timeout, unknown outcome, partial fill, refund, reversal and reconciliation breaks.
- D6.4 Test auth/session/permission boundaries and WebSocket denial.
- D6.5 Run dependency/license/secret scans, static analysis and applicable security tests.
- D6.6 Verify backup/restore and rollback procedures without touching Production.
- D6.7 Triage all findings; close P0/P1 with evidence or block release.
**Deliverables:** consolidated QA/security report, regression evidence, residual risk register.
**Exit:** no unresolved release-blocking P0/P1 issues.

### Day 7 — Freeze, independent review and release decision
- D7.1 Freeze candidate commits and record source revisions.
- D7.2 Rebuild all artifacts from clean disposable workspaces using pinned toolchains.
- D7.3 Verify signatures, manifests, checksums and artifact provenance.
- D7.4 Conduct independent review of financial/security changes and release evidence.
- D7.5 Produce release notes, deployment/rollback plan and operations runbook.
- D7.6 Obtain explicit owner Go/No-Go decision.
- D7.7 If approved, prepare a separate deployment authorization checklist; do not deploy in this roadmap without that separate approval.
**Deliverables:** final Web/Android/iOS artifacts, manifests, signed test report, Go/No-Go record.
**Exit:** all applicable gates G0-G7 pass. G8 remains separate and requires explicit approval.

## Daily GitHub control loop
At the end of each work package:
1. Update its task status (NOT STARTED / IN PROGRESS / BLOCKED / DONE / NOT APPLICABLE).
2. Add evidence links, exact paths, commands, test results and artifact SHA-256.
3. Record decisions and deviations with rationale.
4. Update the execution log and release-gate dashboard.
5. Update GitHub issue #3 without closing it until all required gates are satisfied.
6. Do not change the next day's scope without recording the reason and owner decision.

## Status definitions
- **DONE:** acceptance criteria met with reproducible evidence.
- **IN PROGRESS:** work has started; acceptance evidence incomplete.
- **BLOCKED:** dependency or evidence unavailable; state blocker and owner action.
- **NOT STARTED:** no work performed.
- **NOT APPLICABLE:** documented rationale and approval.

## Initial status
- Day 1: IN PROGRESS.
- D1.1 archive byte access: BLOCKED pending user attachment/authorized raw-byte access.
- D1.2 independent SHA-256: BLOCKED by D1.1.
- Existing Library metadata and owner-provided hashes: recorded; not independently verified.
- Production/deployment: NOT AUTHORIZED.
