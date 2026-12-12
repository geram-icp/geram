# ZARID Day 1 — Detailed Execution Playbook v1.0

Date: 2026-12-12  
Program: Seven-Day Web and Mobile Release Readiness  
Branch: zarid/complete-release-engineering-20261212  
Status: READY FOR EXECUTION; archive-dependent work is blocked until the owner attaches the exact canonical ZIPs.

## 1. Mission and exit criteria

Day 1 establishes a verified, reproducible engineering baseline and a source-linked backlog. It does not certify Web, Android, iOS or Backend as release-ready.

Day 1 is complete only when:
1. Both owner-designated archives are accessible and their SHA-256 digests and byte sizes are independently verified, or the exact access blocker is documented.
2. Archive inventories and safe extraction records are complete.
3. Legacy-to-canonical deltas and carry-forward status of prior client containment changes are documented.
4. Backend source/runtime provenance and build reproducibility are mapped, or a blocking gap is evidenced.
5. Web/Mobile API parity, authentication/session flows, WebSocket routes and financial mutation paths are mapped.
6. Previously reported P0/P1 findings are revalidated against canonical archives and marked CONFIRMED, NOT REPRODUCED or UNKNOWN.
7. Web, Android and iOS toolchain/test capability is recorded.
8. The Day 1 report, task statuses, evidence references, blockers and next-day priorities are committed to GitHub.

## 2. Canonical baseline identity

| Platform | Canonical filename | Expected bytes | Owner-provided SHA-256 |
|---|---|---:|---|
| Web | final-zarid-offline-working.zip | 93,469,205 | a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d |
| Mobile | zarid-mobile-offline-working.zip | 11,254,798 | 7c1cce17ebec467a8d5db136d3b174f43c37c4bd0c9646282e082bb2819db726 |

These hashes are owner-provided until recomputed from exact bytes. The Files service previously denied raw-byte materialization; the owner will attach both files after this plan is recorded.

Former final.zip (Web) and zarid-mobile.zip (Mobile) are historical comparison inputs, not active development baselines. Their previous findings and client-side containment changes must be revalidated against the canonical working ZIPs. Do not copy changes blindly or assume they survived.

Archive handling:
- Preserve original attached ZIPs unchanged.
- Compute SHA-256 independently and record tool/command, UTC timestamp, exact byte size and output.
- Stop on any digest or size mismatch pending owner clarification.
- Inspect entry names, absolute paths, traversal sequences, symlinks, duplicate paths, case collisions, compression ratios, nested archives, executables and unusually large entries before extraction.
- Extract only into isolated working directories after path-safety checks.
- Keep a manifest of archive entry path, size, type and hashes for relevant source files.
- Never upload source archives or intermediate packages to a server or public repository.

## 3. Work packages and acceptance criteria

### D1.1 — Obtain canonical archive bytes
Priority P0. Status BLOCKED until both exact ZIPs are attached.
1. Receive both files without renaming or recompression.
2. Confirm filenames, byte counts and readability.
3. Record attachment identity and exact working paths.
Acceptance: both exact files are readable and match expected sizes, or a precise mismatch/access blocker is recorded.

### D1.2 — Independent integrity verification
Priority P0. Depends on D1.1.
1. Calculate SHA-256 from each exact attachment.
2. Compare against the owner-provided values in Section 2.
3. Record digest, byte size, method, timestamp and result.
4. Stop extraction on mismatch.
Acceptance: exact match recorded for each archive, or mismatch remains BLOCKED with evidence.

### D1.3 — Preserve and isolate
Priority P0. Depends on D1.2.
1. Preserve original files unchanged.
2. Create separate Web and Mobile working copies.
3. Record copy paths and hashes.
4. Inspect archive entry paths for traversal and symlink risks.
5. Extract to isolated directories only after safety checks.
Acceptance: originals unchanged; isolated copies verified; safe extraction manifest recorded.

### D1.4 — Inventory and archive delta
Priority P0. Depends on D1.2/D1.3.
1. Enumerate every archive entry and classify file type.
2. Identify top-level folders, nested archives, generated/build outputs, binaries, assets and manifests.
3. Compare canonical Web with historical final.zip, and canonical Mobile with historical zarid-mobile.zip, if historical bytes remain accessible.
4. Report added, removed, changed and unchanged files.
5. Identify prior containment changes in the canonical archives.
6. Classify each prior change as PRESENT_AND_VALID, PRESENT_NEEDS_REVIEW, MISSING, CONFLICTING or NOT_APPLICABLE.
7. Do not reapply any change until current implementation and surrounding code are reviewed.
Acceptance: archive inventory and delta report with paths, hashes and carry-forward decisions.

### D1.5 — Backend source, runtime and build provenance
Priority P0. Depends on canonical Web archive and matching backend source repository.
1. Inventory backend/src, backend/api, backend/models, backend/services, backend/dist, root dist/src and runtime entrypoints.
2. Map each active route/handler to source, compiled artifact, service, model and database effect.
3. Identify compiled files with no matching maintainable source.
4. Inspect package.json, lockfiles, tsconfig.json, build scripts, CI workflows and runtime configuration.
5. Verify whether TypeScript include patterns cover API and service directories.
6. Inspect clean/build/minify scripts and destructive side effects.
7. Identify exact Core/vendor version, license evidence, local modifications and source revision.
8. Determine whether a clean reproducible build is possible in a disposable environment.
9. Do not run any clean/build operation that can delete the only complete dist tree before source mapping and backup are proven.
10. Do not mix a major Rust-based vendor architecture into the current Node runtime without a separately approved migration plan.
Acceptance: source-to-runtime matrix, provenance status, build recipe or explicit blocker, and safe next action.

### D1.6 — Web/Mobile API contract parity
Priority P0. Depends on D1.4/D1.5.
For every endpoint and socket, record client, feature, method/event, route, authentication/session/CSRF, roles, request fields/types/validation, response fields/types, errors, pagination, timeout/retry behavior, idempotency/correlation key, financial side effect, backend handler/service/model and tests.
Compare Web and Mobile request/response contracts field-by-field. Identify missing endpoints, divergent names/types, incompatible enums, inconsistent nullability and error handling.
Acceptance: API parity matrix with each mismatch linked to exact client and backend paths.

### D1.7 — Identity, session and authorization trace
Priority P0. Depends on D1.4-D1.6.
Trace registration, login, verification/MFA if present, session creation, refresh, renewal, logout, revocation, password recovery, device management, admin roles and privileged operations.
Verify server-side identity derivation, expiry/rotation, CSRF/cookie attributes, refresh concurrency, revocation, rate limits, authorization at every sensitive handler, absence of credentials in logs/URLs, and rejection of caller-supplied user IDs as proof of identity.
Acceptance: end-to-end auth sequence and route permission matrix with confirmed gaps.

### D1.8 — WebSocket and realtime authorization
Priority P0. Depends on D1.5/D1.7.
1. Enumerate every WebSocket route and event.
2. Record route metadata, auth middleware and identity source.
3. Verify authorization for user, order, wallet, deposit, notification and support data.
4. Inspect origin/session validation and reconnect behavior.
5. Test whether a caller can select another user through query/body identifiers.
6. Revalidate /api/user, /api/exchange/order, /api/finance/deposit/spot and /api/ecosystem/deposit.
7. Verify prior client containment changes in canonical Web/Mobile archives.
8. Treat client-side changes as containment only; they do not close backend authorization defects.
Acceptance: route-by-route auth matrix and reproducible evidence.

### D1.9 — Payment gateway and callback integrity
Priority P0. Depends on D1.5/D1.7.
Reconcile the 15 previously inventoried gateway directories against the actual canonical archive; do not assume all have active routes.
For each gateway trace webhook route/method, raw-body handling, signature algorithm, required secret/header, behavior when signature/config is absent, provider event ID, transaction lookup, merchant/account identity, amount/currency/fee validation, provider status verification, replay/duplicate delivery, idempotency persistence/concurrency, transaction boundaries, refunds, chargebacks, reversals, reconciliation and logs.
Acceptance: per-gateway matrix with CONFIRMED, NOT_REPRODUCED or UNKNOWN status and exact source evidence. Financially mutating events must fail closed when signature validation is absent or invalid.

### D1.10 — Financial mutation and ledger trace
Priority P0. Depends on D1.5/D1.6.
Enumerate every code path that increases, decreases, reserves, releases, transfers or otherwise alters balances. Trace deposit, withdrawal, internal transfer, SPOT deposit/order/cancellation/partial fill, fees, rewards, MLM commission, refunds, reversals, crowdfunding, GERAM/RWA and provider settlement.
Inspect double-entry journal, amount representation/precision, unique operation idempotency, transaction boundaries, row locking/concurrency, customer liabilities versus safeguarded assets/treasury/provider/on-chain balances, approvals/limits, audit immutability and reconciliation.
Revalidate historical risks: DOUBLE monetary storage; metadata-LIKE idempotency and pre-lock race; colliding withdrawal/transfer keys; swallowed fee errors; SPOT completion before credit; provider submission before durable reserve; refund on unknown withdrawal outcome; partial-fill and actual-fill accounting.
Acceptance: complete financial mutation map, severity-ranked findings and target repair designs. No balance mutation or real provider transaction.

### D1.11 — SPOT lifecycle deep trace
Priority P0. Depends on D1.10.
Deposit: trace provider confirmation, local state, idempotency propagation, credit/completion atomicity, duplicate callbacks, retries, crash recovery and reconciliation for completed-without-credit or credit-without-completion.
Order: trace validation, durable reserve before provider submission, provider correlation ID, accepted/rejected/timeout/unknown outcomes, fills, partial fills, actual filled quantity, fees, cancellation, expiry, reserve release, DB failure and worker authorization.
Acceptance: state machine and test matrix. Unknown external outcomes must not be treated as confirmed failure or success without reconciliation.

### D1.12 — Web readiness and containment verification
Priority P1. Depends on D1.4/D1.6.
Inspect framework/toolchain, manifests/lockfiles, routing, state management, API client, auth, error handling, forms, accessibility, responsive layouts, realtime, tests and build scripts.
Revalidate: no access token in WebSocket query; cookie auth for protected sockets; REST order polling; private notification socket disabled; REST SPOT status; SPOT initiation blocked while backend defect remains; ECO deposit blocked until supported; TypeScript errors enforced; lint/type-check actually run in CI.
For each change record presence, correctness, backend compatibility and regression status.
Acceptance: Web readiness matrix and remediation tickets.

### D1.13 — Mobile readiness and containment verification
Priority P1. Depends on D1.4/D1.6.
Inspect Flutter/Dart constraints, BLoC, repositories, API client, secure storage, navigation, localization, tests, Android Gradle/Kotlin/JDK and iOS project settings.
Revalidate: GET /api/auth/session renewal; server-side session handling; no persisted refresh token; required access/session/CSRF headers; single-flight renewal; secure cache and sensitive-log removal; no synthetic pending timestamp order IDs; authenticated REST order polling; SPOT fail-closed; ECO unsupported/fail-closed; private notifications disabled; authenticated support socket; Android INTERNET permission.
Android: application ID, variants, merged manifest, permissions, network security, SDK levels, Gradle/AGP/Kotlin/JDK compatibility, release signing and R8. Recheck historical debug-signing-in-Release finding.
iOS: bundle ID, Team ID, deployment target, signing certificate, provisioning, entitlements, capabilities, Info.plist, Pods and archive settings. Recheck prior Team/deployment inconsistencies.
Acceptance: separate Android/iOS readiness matrix; no signing claim without signed artifact verification.

### D1.14 — Toolchain, tests and reproducibility
Priority P1. Depends on archive and client inspection.
Record exact versions and availability of Node, package manager, database tooling, Redis, Flutter, Dart, JDK, Gradle, Android SDK, Xcode/macOS and CI runners.
Inventory unit, component/widget, contract, integration, migration, concurrency, idempotency, security, recovery and end-to-end tests.
Use only these result states: NOT RUN, BLOCKED BY TOOLCHAIN, FAILED, PASSED WITH LOG, PASSED BUT INCOMPLETE.
Acceptance: toolchain matrix, test inventory and executable non-production test plan.

### D1.15 — Secrets, dependency and license inventory
Priority P1. Depends on D1.4.
Revalidate the earlier first-pass scan, including 90 candidate locations. Inspect environment files, certificates, keystores, service-account files, source literals, build configs, CI variables, backups and Git history where available.
Run full-history secret scanning where tools are available. Never print or commit secret values. Record only path, secret type, severity and remediation reference. Review dependency versions, advisories, maintenance, provenance, licenses and compatibility; produce an SBOM where possible.
Acceptance: classified findings, scan scope/exclusions and tool/version, with no secret values in GitHub.

### D1.16 — Architecture-to-code conformance
Priority P1. Depends on API and financial maps.
Map each target domain to actual code, APIs, data ownership, events, tests and release status: Identity; Wallet; Financial Core; Payments; Spot; ZAR; ICP; Crowdfunding; GERAM/RWA; Marketing; Sales/CRM; MLM; Tools/Product Development; Fees/Rewards; Risk/Compliance; Notifications; Admin/Support; BI/Analytics; Platform/Integration; Web; Mobile.
Verify boundaries:
- Financial Ledger is the authoritative financial record; Wallet is a projection/access layer.
- Marketing attribution does not itself create financial entitlement.
- Sales orders and fulfillment are distinct from payment settlement.
- MLM commissions require eligible verified commercial activity; MLM must not mutate wallet balances directly.
- Tools subscriptions produce entitlements through approved financial workflows.
- ZAR denomination does not prove backing, liquidity, redemption or settlement.
- ICP is blockchain infrastructure, not identity proof for financial authorization or custody.
- Charting is informational, not order/ledger authority.
- Provider assets, customer liabilities, safeguarded assets, treasury and on-chain assets remain separately reconcilable.
Acceptance: architecture-to-code traceability matrix with gaps and next actions.

### D1.17 — GitHub evidence and Day 1 closeout
Priority P0. Depends on all applicable packages.
For every task record Task ID, status, archive identity/hash, exact source paths and line ranges, finding/severity, impact, remediation, dependency, owner, test command/result, evidence reference and remaining work.
Commit archive report, delta, source map, API matrix, security/financial findings, client readiness, toolchain matrix and Day 1 summary. Update central README and Issue #3. Never mark blocked work complete.
Acceptance: traceable evidence-backed Day 1 record and prioritized Day 2 queue.

## 4. Suggested timebox

| Work block | Target | Outputs |
|---|---:|---|
| Archive receipt, hash and safety | 60 min | D1.1-D1.3 |
| Inventory and version delta | 90 min | D1.4 |
| Backend provenance and API map | 120 min | D1.5-D1.6 |
| Identity, WebSocket and gateway | 90 min | D1.7-D1.9 |
| Financial and SPOT lifecycle | 120 min | D1.10-D1.11 |
| Web/Mobile and platform readiness | 90 min | D1.12-D1.14 |
| Secrets, architecture and GitHub closeout | 90 min | D1.15-D1.17 |

Timeboxes are planning targets, not promises. If archive access is delayed, perform only work supported by existing evidence, prepare templates and record blocked dependencies. Never fabricate archive findings.

## 5. Historical client containment changes to preserve, not blindly reapply

| Area | Historical change | Required verification |
|---|---|---|
| Web auth | No access token in WebSocket query | Inspect all socket creation paths |
| Web realtime | Same-origin cookie auth | Verify server-side session enforcement |
| Web orders | REST polling replaces order socket | Verify auth, limits and state semantics |
| Web notifications | Private notification socket disabled | Check alternate private channels |
| Web SPOT | REST status; initiation blocked | Keep blocked until atomic backend credit fix |
| Web ECO | Flow blocked | Keep blocked until complete supported lifecycle |
| Web quality | TypeScript and lint checks enforced | Verify scripts run in CI |
| Mobile session | Server-side session renewal | Verify headers, expiry and revocation |
| Mobile storage | No persisted refresh token; secure cache | Inspect storage and logs |
| Mobile orders | No synthetic pending IDs; REST polling | Verify server-confirmed order IDs |
| Mobile SPOT | Fail-closed deposit flow | Verify backend dependency |
| Mobile ECO | Unsupported/fail-closed | Check for fake success paths |
| Mobile notifications | Private socket disabled | Check alternate channels |
| Mobile support | Authenticated support socket | Verify server authorization |
| Android | INTERNET permission | Verify merged release manifest |

## 6. P0/P1 issue register to revalidate

These are historical findings, not automatically confirmed against the new canonical archives.

P0:
1. Backend source/runtime provenance and reproducible build unknown.
2. Private WebSocket routes may accept caller-supplied identity or lack mandatory auth metadata.
3. Gateway webhook signature checks may be conditional or bypassable when configuration/header is absent.
4. SPOT deposit may complete transaction state before wallet credit succeeds.
5. SPOT order may submit externally before durable local reserve.
6. Withdrawal may refund on provider error despite unknown external outcome.
7. Financial idempotency may race or collide across legitimate operations.
8. Web/Mobile API contracts and financial side effects are not fully reconciled.

P1:
1. Android Release signing configuration and merged manifest.
2. iOS Team ID, bundle ID, deployment target, provisioning and entitlements.
3. Complete Node/Flutter/iOS dependency and build verification.
4. Full-history secret scan and manual triage of prior candidate locations.
5. Gateway refunds, chargebacks, fees and reconciliation.
6. Observability, alerting, backup/restore and rollback evidence.
7. Architecture domain conformance and end-to-end cross-client tests.

## 7. Seven-day program alignment

- Day 1: verified baseline, inventory, provenance, API/security/financial maps and evidence-backed backlog.
- Day 2: recover/confirm maintainable Backend source and establish isolated reproducible build/test environment; close architecture and contract decisions.
- Day 3: remediate highest-risk backend authorization, gateway, ledger/idempotency and SPOT lifecycle defects.
- Day 4: integrate Web against approved API contracts; regression and security tests.
- Day 5: integrate Mobile; Android/iOS configuration and platform-specific tests.
- Day 6: full integration, concurrency, recovery, security, financial reconciliation and release candidate builds.
- Day 7: independent review, artifact verification, final readiness decision and owner approval.

The schedule is conditional. If source provenance, signing identity, provider verification, legal eligibility or test infrastructure cannot be resolved, the affected gate remains open. Do not lower acceptance criteria to fit the calendar.

## 8. Global safety and authorization constraints

- Offline engineering only during this phase.
- No server commands, production changes, upload, restart, migration or database mutation.
- No real payment/provider transactions, customer balance changes or outbound communications.
- No ICP Mainnet deployment, canister/controller change, mint/burn or treasury action.
- No app-store submission.
- No destructive clean/build command until source provenance and recoverability are proven.
- No secret values in reports or GitHub.
- Any future deployment requires separate explicit owner authorization after complete final artifacts and rollback plan are reviewed.

## 9. Definition of release-ready

A platform is release-ready only with evidence of verified canonical inputs and source provenance; closed P0/P1 defects or formal owner risk acceptance; API parity and server-side authorization; financial integrity/idempotency/reconciliation/recovery tests; dependency/license/security review; reproducible automated and integration tests; verified Web production build, Android signed release and iOS signed archive as applicable; artifact hashes/manifests/release notes/monitoring/rollback plan; independent review and explicit owner approval.

Current decision: NOT RELEASE READY. Day 1 starts with canonical archive attachment and independent integrity verification.
