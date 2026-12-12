# ZARID Implementation Backlog and Execution Control

**Date:** 2026-12-12  
**Status:** Initial controlled backlog; planning/documentation only  
**Canonical architecture:** [architecture-final.md](../architecture-final.md)  
**Canonical application archive:** `https://zarid.ir/final.zip`  
**Canonical archive SHA-256:** `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`

> This is an execution register subordinate to the canonical architecture, not a second architecture or a replacement project structure. The reviewed `final.zip` remains the sole baseline for application paths and modules. This backlog does not authorize production changes.

## 1. Operating rules

1. Every task must map to a canonical architecture section and, before code work, to an exact path/module inside the reviewed archive.
2. Do not repeat the complete archive review unless its SHA-256 changes or the user requests it.
3. Do not treat archive presence, package presence, a UI screen, compiled route, vendor document or configuration flag as proof of operational capability.
4. Production actions require separate, explicit approval and a tested rollback plan.
5. No direct writes to another domain's tables. Financial workflows require idempotency, state machines, balanced double-entry postings and reconciliation.
6. Any unknown is recorded as UNKNOWN, not ABSENT.
7. Work may proceed in parallel only where dependencies and production safety permit.

## 2. Priority definitions

- **P0 — Integrity and safety:** customer assets, source provenance, authorization, financial correctness, backups/recovery.
- **P1 — Foundation:** ledger, treasury, reconciliation, ICP/ICRC, identity and core ZAR account.
- **P2 — Product enablement:** FX, payments, merchant, market data and exchange adapters.
- **P3 — Expansion:** crowdfunding, funds, GERAM RWA, cards, international corridors and trade finance.

## 3. First execution cycle — P0

| ID | Task | Required evidence / deliverable | Dependency | Priority | Status |
|---|---|---|---|---|---|
| ZB-001 | Lock canonical archive identity | Confirmed path, size, SHA-256 and ZIP integrity; no repeat full review | Complete | P0 | DONE |
| ZB-002 | Map deployed release to source provenance | Host release path, deployed version, source commit, build provenance, lockfile and artifact mapping | Authorized read-only audit | P0 | NOT STARTED |
| ZB-003 | Map application modules and API surface | Existing archive paths mapped to frontend, backend, APIs, permissions and domains | Prior archive review; targeted lookups only | P0 | IN PROGRESS |
| ZB-004 | Trace balance mutation paths | Every deposit, withdrawal, transfer, trade, fee and adjustment code path; identify posting authority | ZB-002, ZB-003 | P0 | NOT STARTED |
| ZB-005 | Establish ledger control assessment | Journal model, debit/credit invariants, reversals, idempotency, transaction states and audit trail | ZB-004 | P0 | NOT STARTED |
| ZB-006 | Establish liability/asset reconciliation assessment | Customer liabilities vs bank, exchange, Canister and custodian assets; exception workflow | ZB-004, ZB-005 | P0 | NOT STARTED |
| ZB-007 | Verify access and withdrawal authorization | Role/permission matrix, step-up approval, limits, dual control, recovery and audit evidence | ZB-002, ZB-003 | P0 | NOT STARTED |
| ZB-008 | Backup and recovery readiness | Backup inventory, age, integrity evidence, restore-test evidence, RPO/RTO gaps | Authorized read-only audit | P0 | NOT STARTED |
| ZB-009 | Security baseline | TLS metadata, exposed ports, file permissions, secret-handling evidence, dependency risk and incident controls | Authorized read-only audit | P0 | NOT STARTED |
| ZB-010 | Source-of-truth and build governance | Canonical source repository, reproducible build process, CI artifact provenance and release procedure | ZB-002 | P0 | NOT STARTED |

**P0 exit gate:** no unresolved critical risk to customer assets, no unexplained balance mutation path, a credible liability/asset reconciliation design, understood production source provenance, and evidence-backed backup/recovery readiness. This is an assessment gate; it does not itself authorize remediation.

## 4. Foundation cycle — P1

| ID | Task | Required evidence / deliverable | Dependency | Priority | Status |
|---|---|---|---|---|---|
| ZB-101 | Define ZARID ledger target model | Account classes, chart of accounts, journal schema, posting rules, reversals, idempotency and audit invariants | P0 assessment | P1 | PLANNED |
| ZB-102 | Define asset and treasury registry | Asset identifiers, precision, network, custody location, legal claim, reserve classification and limits | ZB-101 | P1 | PLANNED |
| ZB-103 | Define reconciliation engine | Source adapters, snapshots, matching rules, tolerances, exception queues and sign-off | ZB-101, ZB-102 | P1 | PLANNED |
| ZB-104 | Verify ICP/ICRC source and Canister contracts | Repo/tag/license, Candid, Canister IDs, standards, transaction verification and test environment | P0 provenance | P1 | PLANNED |
| ZB-105 | Design NFID/II identity linking | Principal/customer mapping, recovery, unlink, step-up and transaction authorization separation | ZB-007 | P1 | PLANNED |
| ZB-106 | Define ZAR account lifecycle | Account creation, holds, pending/available/settled states, fees, statements and closure | ZB-101, ZB-102 | P1 | PLANNED |
| ZB-107 | Define operational controls and dashboards | Reconciliation status, provider exposure, queue age, failed transactions, incident and audit dashboards | ZB-103 | P1 | PLANNED |

**P1 exit gate:** target ledger and reconciliation controls are reviewed; ICP and identity flows pass non-production end-to-end tests; mainnet remains disabled unless separately authorized.

## 5. Product cycle — P2

| ID | Task | Required evidence / deliverable | Dependency | Priority | Status |
|---|---|---|---|---|---|
| ZB-201 | CBI ZAR reference-rate adapter | Official CBI ETS ZAR اسکناس RSS, separate buy/sell values, timestamps, stale-feed behavior and no-estimation rule | ZB-101, ZB-102 | P2 | PLANNED |
| ZB-202 | Executable FX quote and settlement | Separate indicative reference vs executable quote, liquidity source, expiry, fees and settlement proof | ZB-201, treasury controls | P2 | PLANNED |
| ZB-203 | Payment and merchant flow design | Deposit/withdrawal/transfer/checkout/refund/chargeback states, idempotency and partner settlement | P1 gates | P2 | PLANNED |
| ZB-204 | Exchange adapter certification | Binance/KuCoin/XT adapters, one-active-provider guard, order lifecycle and reconciliation | ZB-103, ZB-107 | P2 | PLANNED |
| ZB-205 | XT conditional readiness review | Legal/geographic eligibility, customer liabilities, asset reconciliation, settlement plan and operational test evidence | ZB-204 | P2 | PENDING APPROVAL |
| ZB-206 | Chart Engine integration boundary | Controlled market-data API/stream, no order/ledger/custody authority | ZB-204 | P2 | PLANNED |
| ZB-207 | EcoSystem Core independent assessment | Matching, order lifecycle, pricing, fees, wallet isolation, ledger, partial fills, recovery and reconciliation | ZB-101, ZB-103 | P2 | PENDING APPROVAL |

## 6. Expansion cycle — P3

| ID | Task | Required evidence / deliverable | Dependency | Priority | Status |
|---|---|---|---|---|---|
| ZB-301 | ZAR crowdfunding | Issuer eligibility, investor suitability, escrow/segregation, allocation and disclosures | P1/P2 gates | P3 | PLANNED |
| ZB-302 | Decentralized investment funds | Fund governance, custody, valuation, NAV, subscriptions, redemptions and reporting | ZB-301 | P3 | PLANNED |
| ZB-303 | GERAM RWA/NFT certificates | Enforceable rights, issuer, asset evidence, custody, valuation, servicing and profit distribution | Legal and P1 gates | P3 | PLANNED |
| ZB-304 | Insured ZAR wallet proposition | Insurer, covered risk, policyholder/beneficiary, limits, exclusions, premium and claims evidence | Partner/legal approval | P3 | PENDING APPROVAL |
| ZB-305 | Card program | Licensed issuer, processor, scheme approval, settlement and geographic eligibility | Partner/legal approval | P3 | PENDING APPROVAL |
| ZB-306 | International corridors and trade finance | Country/counterparty sanctions and licensing review, shipment/trade documents, FX and settlement proof | P1/P2 gates | P3 | PENDING APPROVAL |

## 7. Definition of ready for implementation

A backlog item may move from PLANNED to READY only when all are recorded:

- exact archive path/module and relevant source files;
- current-state behavior supported by evidence;
- target behavior and acceptance criteria;
- API/data contract and domain owner;
- security, privacy, financial and legal impact assessment;
- migration/backward compatibility and rollback plan;
- unit, integration, failure/recovery and reconciliation tests;
- non-production validation plan;
- explicit approval where required.

A task may move to DONE only with evidence links, test results, reviewer and release reference. Documentation completion is not implementation completion.

## 8. Immediate next action

Execute the approved sanitized read-only production audit using a controlled PuTTY/JAM package or authorized read-only connector. Begin with deployment/source provenance, runtime topology, route/permission inventory, schema metadata, financial mutation paths, backups and security. No automatic remediation is part of this step.

## 9. Planning estimates

The architecture-level estimates remain preliminary: core platform and controlled pilot approximately 90–140 person-weeks; broader international ecosystem approximately 150–250 additional person-weeks. These are not delivery commitments. Re-estimate only after P0 evidence and exact module mapping. A 12-week coordinated discovery/design cycle is not a promise to implement or launch all product domains in 12 weeks.

## 10. Change control

Changes to this backlog must preserve the canonical archive, architecture invariants, approved decisions and release gates. Any change to archive identity, active Spot provider policy, financial authority, mainnet authorization or production release scope requires a dated decision-log entry and any required explicit user approval.


## 11. Market growth and developer ecosystem design workstream

The following design packages are added as planning items. They are not implementation or launch authorization. They should be sequenced after the relevant P0/P1 controls and can proceed as documentation/discovery where no production access is required.

| ID | Task | Required evidence / deliverable | Dependency | Priority | Status |
|---|---|---|---|---|---|
| MG-001 | Market, campaign and CRM domain map | Segment/use-case model, consent, attribution, campaign controls and archive mapping | Architecture baseline; P0 privacy/security evidence | P2 | PLANNED |
| MG-002 | Sales pipeline and onboarding handoff | Opportunity stages, pricing/claims approvals, contract and customer-success handoff | MG-001 | P2 | PLANNED |
| MG-003 | Partner and agency lifecycle | Due diligence, beneficial ownership, territory/scope, access roles, certification and offboarding | P0 authorization/compliance assessment | P2 | PLANNED |
| MG-004 | Referral and commission engine | Versioned plans, verified qualifying events, calculation, reversals, disputes, ledger payable interface; MLM remains disabled | P1 ledger; jurisdiction-specific legal review | P2 | PENDING APPROVAL |
| MG-005 | Developer portal and sandbox | Developer/project identity, scoped credentials, test assets, environment separation and usage controls | P0 security; API inventory | P2 | PLANNED |
| MG-006 | API, SDK, webhook and certification architecture | Versioned API catalog, SDK lifecycle, signature/idempotency tests, integration certification | MG-005; P0 source/security evidence | P2 | PLANNED |
| MG-007 | Product marketplace and ecosystem grants | Listing policy, review, grants governance, milestones, conflicts and disbursement controls | MG-003, MG-006; legal review | P3 | PLANNED |
| MG-008 | Growth attribution and dashboards | KPI dictionary, cohorts, funnel, anti-fraud and privacy-aware analytics | MG-001, MG-003, MG-005 | P2 | PLANNED |
| MG-009 | Legal, privacy and marketing-claims matrix | Jurisdiction-by-jurisdiction controls for campaigns, referrals/MLM, agencies, APIs and products | MG-001 through MG-008 | P0/P2 gate | PLANNED |

MG-004 cannot progress to implementation or activation without separate approval. MLM requires independent jurisdiction-specific legal review; a single-level referral plan must remain distinguishable from any multi-level plan. Commission accruals and payouts must use approved ledger posting commands. No marketing claim, partner activity, grant or production API may bypass the relevant release gates.


## 12. Mobile application assessment and release gates

The evidence-based static assessment is maintained in [mobile-application-assessment.md](mobile-application-assessment.md). The following work packages are registered from the verified `zarid-mobile.zip` archive. They are planning and remediation-design tasks only; they do not authorize source changes or a Production release.

| ID | Task | Required evidence / deliverable | Priority | Status |
|---|---|---|---|---|
| MOB-001 | Mobile environment and release packaging audit | Approved environment flavors/origins, merged Android manifest, release signing plan, app identity and iOS release configuration | P0 | IN PROGRESS — canonical archive revalidated; main-manifest INTERNET confirmed; loopback defaults replaced with placeholders; iOS metadata aligned; approved Production origin/app IDs, signing and release builds remain open |
| MOB-002 | Authentication and session lifecycle | Exact backend token contract; real refresh-token handling; expiry/rotation/revocation; 401 concurrency; logout; secure storage and redacted logs | P0 | IN PROGRESS — session endpoint renewal, secure storage and no persisted refresh-token placeholder confirmed; targeted logs redacted; backend contract and runtime rotation/revocation tests remain open |
| MOB-003 | Mobile-to-backend API contract matrix | Every repository call mapped to exact backend method/path, request/response schema, auth, errors, pagination and idempotency | P0 | IN PROGRESS |
| MOB-004 | Wallet and financial-flow safety | Wallet/deposit/withdraw/transfer state machines; authoritative ledger boundary; retry/idempotency; step-up authorization; reconciliation behavior | P0 | IN PROGRESS — SPOT/ECO fail-closed and server-issued order-ID checks confirmed; full backend financial trace/reconciliation remains open |
| MOB-005 | Build, test and release quality baseline | Flutter analyzer/build evidence, unit/widget/integration tests, device matrix, SBOM/dependency review and signed artifact provenance | P1 | BLOCKED — Flutter/Dart/JDK/Gradle/Xcode/CocoaPods unavailable; static checks only; analyzer/tests/release builds/SBOM not run |
| MOB-006 | ZAR/ICP mobile integration design | Approved ICRC contract, asset identity, account lifecycle, finality/recovery and ZAR user journey | P1 | PENDING APPROVAL |

Release remains blocked until all P0 findings are remediated, tested on release artifacts and explicitly accepted. Canonical mobile revalidation and source-level remediation evidence are recorded in [the D1-R01–D1-R15 report suite](engineering/2026-12-12/mobile/README.md). Flutter/platform builds and backend contract tests remain blocked; the static archive review is not proof of deployed app behavior.

## 14. Unified web, Android and iOS delivery workstream

The binding target is one ZARID product across `zarid.ir`, Android and iOS. Detailed architecture and acceptance requirements are in [unified-web-mobile-architecture.md](unified-web-mobile-architecture.md). These tasks extend MOB-001..006 and the existing P0/P1 platform backlog; they do not authorize implementation or release.

| ID | Task | Required deliverable / exit evidence | Priority | Status |
|---|---|---|---|---|
| UNI-001 | Cross-client source and runtime inventory | Trace web/mobile/backend modules, deployed provenance, API calls and data ownership | P0 | IN PROGRESS |
| UNI-002 | Canonical API contract and code generation | Verified OpenAPI, shared schemas, Dart/TypeScript clients, contract diff and compatibility CI | P0 | PLANNED |
| UNI-003 | Shared identity and device-session policy | One identity model; per-device sessions; MFA/recovery/refresh/revocation tests | P0 | PLANNED |
| UNI-004 | Environment and app identity alignment | Dev/staging/prod configuration, ZARID app IDs/branding, deep links, signing and secure public config | P0 | BLOCKED pending approved identifiers and mobile release remediation |
| UNI-005 | Financial journey parity | Cross-client wallet/deposit/withdraw/transfer/FX/order state machine tests tied to authoritative ledger | P0 | PLANNED |
| UNI-006 | Capability and feature-policy service | Server-published entitlements, app compatibility, maintenance and feature flags; authorization remains server-side | P1 | PLANNED |
| UNI-007 | Shared design language and localization | Design tokens, terminology, status/error patterns, RTL/LTR, accessibility and platform adaptation | P1 | PLANNED |
| UNI-008 | Realtime, offline and notification consistency | Authenticated event contract, REST reconciliation, bounded retries, notification preferences and delivery semantics | P1 | PLANNED |
| UNI-009 | Cross-client CI and coordinated release governance | Compatibility matrix, signed reproducible builds, SBOM, staged rollout/rollback and separate release approvals | P1 | PLANNED |
| UNI-010 | Android and iOS parity acceptance | Synthetic-account test matrix across web/Android/iOS including upgrade and session revocation | P1 | PLANNED |

**Sequencing:** UNI-001 + MOB-003 first; then UNI-002; in parallel, MOB-001/MOB-002 and UNI-003/004 design; then MOB-004/UNI-005; then experience and release work. Do not start a financial UI rewrite before its API contract and server state machine are verified. No estimate or launch date is committed until UNI-001 is complete.


## 15. Integrated ZAR, ICP, GERAM and neobank execution program

The detailed execution program is maintained in [integrated-zar-icp-geram-neobank-execution-program.md](integrated-zar-icp-geram-neobank-execution-program.md). It consolidates the ZAR wallet, neobank partner proposition, ICP/ICRC infrastructure, GERAM/RWA, payments, markets, web/mobile parity, developer ecosystem and 12 coordinated workstreams into phased gates. It does not replace existing task IDs or authorize implementation/Production.

Immediate sequencing remains: UNI-001 + MOB-003; P0 operational/source/financial evidence; TZA-001 + TZA-002 + ZB-101; mobile auth/release remediation design; asset/treasury/reconciliation and ICP verification; then cross-client financial journey parity. Partner, legal and GERAM feasibility discovery may proceed in parallel without financial activation.

Additional work-package IDs are intentionally not duplicated here: the existing ZB, MOB, UNI, MG and TZA registers remain the controlling task identifiers. Feature disposition must use KEEP, CORRECT, IMPROVE, BUILD, PENDING APPROVAL or DEFER, with exact archive and test evidence.


## 16. Stage-zero initial execution evidence

The initial static critical-path trace is recorded in [operations/stage-zero-initial-cross-client-api-trace.md](operations/stage-zero-initial-cross-client-api-trace.md). ZB-003, MOB-003 and UNI-001 are now IN PROGRESS. The report identifies an unmatched mobile refresh route, a registration referral-field contract inconsistency, sensitive mobile auth logging, a synthetic order fallback, and outstanding financial-ledger/runtime/web mapping work. These are archive-level findings only; none is a verified live Production defect until deployed provenance and runtime behavior are established.
