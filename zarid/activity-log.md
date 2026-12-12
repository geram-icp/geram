# ZARID Activity Log

This file records material documentation and architecture actions in chronological order. It is not a runtime or production audit log.

## 2026-12-12 — Workspace initialization

- Connected to GitHub repository `geram-icp/geram` using the linked GitHub integration.
- Confirmed repository default branch: `main`.
- Reviewed the repository root listing to confirm that a lowercase `zarid/` directory did not already exist.
- Created `zarid/README.md` to establish the ZARID architecture workspace and governance rules.
- Recorded the target architecture baseline, approved decisions, and pending EcoSystem Core review.
- No application source code, deployment configuration, production service, wallet, ledger, customer data, or secrets were changed.


## 2026-12-12 — Consolidated final architecture blueprint

- Added `zarid/architecture-final.md`.
- Consolidated the target ZARID architecture, current-state evidence classification, keep/correct/improve/build-from-scratch decisions, financial core, ICP/NFID model, exchange and market boundaries, product domains, security/compliance controls, roadmap, preliminary person-week estimates, team assumptions, release gates, and KPIs.
- Preserved prior approval boundaries: EcoSystem Core remains pending; other addons and financial products require individual approval; architecture documentation does not authorize implementation or production changes.
- Current-state statements are explicitly marked as preliminary findings from prior product-documentation and archive review, not a fresh production/source audit.
- Documentation-only change. No application source code, deployment configuration, production service, wallet, ledger, customer data, or secrets were changed.
- Architecture document commit: `79ce90323627f23162d3a60bb885a6ca32e5a4f8`.
- Verification: created the new file through the repository contents API; follow-up repository read-back is required to confirm final path/content.


## 2026-12-12 — Read-only audit scope approved and documented

- Added `zarid/operations/read-only-audit-plan.md`.
- Defined the approved read-only scope across deployment/version provenance, runtime topology, source/API/permissions, database schema, financial flows, ICP/NFID, exchanges/payments, security, backups, and operations.
- Defined evidence classifications, severity levels, required outputs, and strict no-write/no-restart/no-transaction/no-secret-disclosure controls.
- Audit execution has not occurred. No SSH/remote-shell execution capability is established in this ChatGPT session; the document explicitly records this limitation.
- Documentation-only change. No application source code, deployment configuration, production service, wallet, ledger, customer data, or secrets were changed.
- Commit: `7516bc222bc115cf9e5ff2949d9662f8d4777d3b`.

## Recording policy

For each subsequent action, record:
- Date (UTC)
- Repository and branch
- Files added or changed
- Commit SHA / commit URL when available
- Purpose and review status
- Whether the action was documentation-only or involved implementation
- Verification performed and outstanding limitations

Never record credentials, private keys, access tokens, customer personal data, or other secrets in this directory.

## 2026-12-12 — Canonical architecture amendment based on latest user requirements

- Updated the existing canonical document `zarid/architecture-final.md`; no parallel architecture document or replacement project structure was created.
- Integrated the verified server-side `final.zip` identity with the previously reviewed archive: 93,470,232 bytes, 53,159 entries, SHA-256 `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`, ZIP integrity PASS.
- Clarified that the earlier snapshot archive is not the canonical project baseline and that the full archive review should not be repeated unless its hash changes or the user asks.
- Added binding architecture invariants for Bicrypto Core preservation, ZARID extension layer, modular monolith, ICP-first infrastructure, NFID/Internet Identity separation, authoritative double-entry ledger, asset/backing distinction and no unapproved production operations.
- Expanded the ZARID product-domain architecture for ZAR accounts/FX, merchant services, ICP/ICRC, crowdfunding, decentralized funds, GERAM RWA/NFT certificates, international transfers, insured wallet propositions, cards through licensed partners and trade finance.
- Reaffirmed conditional Binance/KuCoin/XT single-active Spot-provider selection, Chart Engine presentation/analysis-only scope, and EcoSystem Core pending/not approved status.
- Added source/repository discipline, the ZAR necessity test, UI/operations standards, 12 coordinated workstreams, feature classification rules and staged delivery gates.
- Updated `zarid/decision-log.md` with ADR-007 through ADR-010.
- Documentation-only change. No final.zip, application source, deployment configuration, production service, database, wallet, ledger, customer data or secrets were changed.
- Architecture commit: `2ee213f5ca52cf00f08737dce997c8d802f88b8d`.
- Decision-log commit: `eb173a31c4ccff3878fd6d2f7df86e1008d9dba7`.
- Verification status: write operations returned successful commit identifiers; final read-back verification is the next check.

## 2026-12-12 — Controlled implementation backlog created

- Added `zarid/implementation-backlog.md` as an execution register subordinate to `architecture-final.md`; it is not a parallel architecture or application structure.
- Established P0 integrity/safety, P1 foundation, P2 product enablement and P3 expansion priorities.
- Created task IDs ZB-001 through ZB-010, ZB-101 through ZB-107, ZB-201 through ZB-207 and ZB-301 through ZB-306, with evidence requirements, dependencies, priority and status.
- Defined P0/P1 exit gates, implementation readiness criteria, acceptance evidence and change-control requirements.
- Marked the archive identity check complete using the verified `final.zip` SHA-256. Production audit, source provenance, ledger, reconciliation, authorization, backup and security evidence remain not started or partial; no production state is assumed.
- Immediate next action: execute the approved sanitized read-only production audit. No remediation or production change is included.
- Documentation-only change. No application source, final.zip, production configuration, services, database, wallets, ledger, customer data or secrets were changed.
- Backlog commit: `ad0bc940556189b337ca5c9c39ee336a630f1cb8`.


## 2026-12-12 — Target system architecture specification added

- Added `zarid/target-system-architecture.md` as a detailed subordinate specification of the approved `architecture-final.md`.
- Defined logical system topology, modular-monolith layers, domain module ownership, logical financial entities, ledger invariants, deposit/withdrawal/transfer/FX/trading/investment workflows, integration contracts, API/event boundaries, security controls, deployment environments, migration phases, quality gates and pending approval boundaries.
- Established TZA-001 through TZA-010 design work packages. Immediate design priority is TZA-001 domain/archive mapping together with TZA-002 ledger specification.
- Preserved the canonical `final.zip` identity and all existing architecture constraints, including ICP-first design, double-entry ledger authority, one-active-Spot-provider rule, Chart Engine boundary, EcoSystem Core pending status, CBI banknote RSS rule, and no unapproved mainnet or production operations.
- Documentation-only change. No application source, archive, deployment configuration, production service, database, wallet, ledger, customer data or secrets were changed.
- Target architecture document commit: `88bd5313b9fcd6e9aad40cffa4e950b8a1e628f5`.
- Read-back verification completed: the target document and activity-log entry were fetched from `main`; the target document contains all 17 sections and TZA-001 through TZA-010.


## 2026-12-12 — Market growth, commercial operations and developer ecosystem added to target architecture

- Added zarid/market-growth-and-developer-ecosystem-architecture.md defining market intelligence, marketing/campaigns, CRM, sales, customer success, channel/agency/partner management, referral and conditional MLM controls, developer portal/sandbox/API/SDK/webhook/certification, product marketplace, ecosystem grants, attribution, KPIs and legal/privacy/anti-fraud safeguards.
- Extended zarid/target-system-architecture.md with a first-class commercial-growth and developer-ecosystem domain section and a link to the detailed specification.
- Amended zarid/architecture-final.md and recorded ADR-011 in zarid/decision-log.md.
- Explicitly separated ordinary referrals from MLM; MLM remains disabled pending jurisdiction-specific legal review and separate activation approval. Commission obligations must pass through approved ledger commands; agents/developers have no custody or ledger-write authority.
- Documentation/design baseline only. No application source, deployment configuration, production service, database, wallet, ledger, campaign, partner, commission, customer data or secrets were changed.


## 2026-12-12 — Market growth and developer ecosystem backlog registered

- Added MG-001 through MG-009 to zarid/implementation-backlog.md, covering market/CRM, sales, partner/agency, referral/commission, developer portal/sandbox, API/SDK/webhooks/certification, marketplace/grants, growth analytics and legal/privacy/claims controls.
- MLM and commission activation remain gated; this backlog entry is planning only and does not authorize implementation or commercial launch.
- Backlog commit: d34628da87f270af790820a45bfcc5dce711d1f8.


## 2026-12-12 — Flutter mobile application static assessment added

- Retrieved `final.zip` and `zarid-mobile.zip` from the user's Library; no re-upload was needed.
- Reconfirmed canonical `final.zip` SHA-256 `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`; ZIP integrity passed.
- Verified mobile archive SHA-256 `0db876c81a3cf52539aa1a460cf1cb91264cf7899e5cddaeec7728e69e33b971`; ZIP integrity passed.
- Static inventory: 1,195 Dart files under `lib/`, approximately 235,261 Dart lines, with auth, wallet, deposits, withdrawals, transfers, market/trading, KYC, profile, support and notification feature areas.
- Recorded release blockers: demo API/WebSocket origin in packaged config; Android INTERNET permission only in debug manifest; release build uses debug signing; placeholder refresh token persistence; sensitive user/auth response logging.
- Compared route families against the canonical backend archive. Route artifacts exist, but endpoint-by-endpoint contract and deployed behavior remain unverified.
- Added `mobile-application-assessment.md`, registered MOB-001 through MOB-006 in the implementation backlog, and added the mobile client/financial-authority boundary to target architecture.
- Static inspection/documentation only. No app source, archive, database, customer data, wallet, ledger, canister, production config, service, external API or financial operation was changed. No release or deployment is authorized.
- Assessment document commit: `91ba4e46c552c0834dfe62a4241e19dd0615b6a7`.


## 2026-12-12 — Unified ZARID web, Android and iOS architecture approved as design baseline

- Recorded ADR-012: ZARID is one coordinated product across `zarid.ir`, Android and iOS, sharing backend domain authority, identity, versioned API contracts, financial state machines, ledger authority, capability policy and release governance.
- Added `unified-web-mobile-architecture.md` with target topology, contract-first API/code-generation policy, session/security model, environment alignment, financial and realtime consistency, shared experience requirements, release coordination and cross-client acceptance matrix.
- Extended `target-system-architecture.md` with section 20 and registered UNI-001 through UNI-010 in the implementation backlog.
- Preserved Modular Monolith, authoritative ledger and no-client-financial-authority constraints. Explicitly prohibited unverified route rewrites and premature mobile-specific backend duplication.
- Static archive findings remain release blockers; iOS release-specific configuration is pending dedicated inspection.
- Documentation and design baseline only. No application source, API, database, customer data, wallet, ledger, canister, production configuration, running service, signing key, deployment or store submission was changed or authorized.
- Unified architecture document commit: `5e9eb573c11f71fe570140590ef856e5ed3a36fc`.


## 2026-12-12 — Integrated ZAR, ICP, GERAM and neobank execution program

- Added `zarid/integrated-zar-icp-geram-neobank-execution-program.md` as the consolidated execution program for ZAR wallet, neobank-style partner services, ICP/ICRC infrastructure, GERAM/RWA, payments, markets, developer ecosystem and unified web/Android/iOS delivery.
- Defined five gated phases, twelve integrated workstreams, P0–P3 priorities, product-domain scope, cross-client controls, partner/legal prerequisites, weekly dashboard measures and pilot acceptance criteria.
- Linked the program from `zarid/implementation-backlog.md`; existing ZB, MOB, UNI, MG and TZA task identifiers remain authoritative.
- Explicitly distinguished a neobank-style product proposition from licensed banking activity; no bank, deposit protection, insurance, backing, redemption, yield or investment claim is implied without enforceable evidence.
- Reaffirmed CBI ZAR cash/banknote RSS-only reference rule, ICP mainnet hard stop, one-active-Spot-provider rule, ledger authority and separate approval for implementation and Production.
- Documentation/planning only. No application source, API, database, customer funds, wallet, ledger, Canister, mainnet, Production configuration, running service, banking partner or external transaction was changed or activated.
- Execution program commit: ce5002417afccc4299f7f723383e3f54f8db8b59.
- Backlog link commit: c2cc2fe7cdd7dd99bf5ae0244753d1ed57006e25.


## 2026-12-12 — Stage zero execution started: initial cross-client API trace

- Reused the previously verified canonical `final.zip` and mobile archive identities; no full archive re-audit was performed.
- Inspected the archived OpenAPI specification (462 paths), compiled backend route artifacts, and Flutter mobile data sources for the critical authentication, wallet, deposit, withdrawal, transfer, transaction-history and Spot-order journeys.
- Added `operations/stage-zero-initial-cross-client-api-trace.md` with source paths, initial route mapping, contract observations, P0/P1 findings, unresolved items and next steps.
- Recorded concrete archive-level issues for follow-up: mobile refresh route not matched to the archived auth/OpenAPI inventory; registration referral field optionality differs between mobile request construction and OpenAPI schema; auth response/header logging exposes sensitive data; Spot order client fabricates a success-like fallback object when the response shape is unexpected.
- Updated ZB-003, MOB-003 and UNI-001 to IN PROGRESS. Full web mapping, complete mobile mapping, backend ledger/service trace, authorization trace, deployed source provenance and live runtime verification remain open.
- Inspection was offline and read-only. No application source, configuration, database, wallet, ledger, customer data, Canister, mainnet, Production service or external transaction was changed.
- Stage-zero trace document commit: fcacc999b1b8263fe6207bbc3e0b20f17e7899b1.
- Backlog update commit: d4cc512dc120f7c1ed577037bb619294415027e7.


## 2026-12-12 — Canonical Mobile working archive independently verified and remediated

- Received the exact owner-designated `zarid-mobile-offline-working.zip` attachment and independently recomputed SHA-256 `7c1cce17ebec467a8d5db136d3b174f43c37c4bd0c9646282e082bb2819db726`; byte size 11,254,798; ZIP integrity PASS.
- Preserved the original archive unchanged and extracted only to an isolated working directory after path-safety checks.
- Completed Mobile archive inventory: 3,642 entries, 2,539 regular files, 1,196 application Dart files under `lib/`, 1,379 Dart files total, 3 root test files; no traversal paths, symlinks, duplicate paths, nested archives or case collisions.
- Added D1-R01 through D1-R15 Mobile evidence reports under `zarid/engineering/2026-12-12/mobile/`.
- Applied source-level remediations in a separate working copy: loopback config defaults replaced with placeholders; Stripe publishable key build injection; local SDK properties removed and ignored; root `.gitignore`; shell executable modes restored; app icon source/config fixed; app version/docs aligned; iOS target/permission metadata corrected; targeted sensitive logs redacted; native support WebSocket requires complete session credentials; unsafe 401 requests are not automatically replayed; SPOT/ECO fail-closed paths and server-issued order IDs retained.
- Remediated working archive: 11,101,453 bytes; SHA-256 `821f93e393d90365c0bbbcdb1d4bfcc65ffc8dab27a24d7353b43c10d51aae8c`; ZIP integrity PASS. Original canonical archive remains unchanged.
- Static validations passed for YAML/JSON/XML/plist/PNG, Podfile Ruby syntax, shell syntax, Gradle wrapper JAR and targeted security assertions.
- Flutter/Dart/JDK/system Gradle/Xcode/CocoaPods were unavailable; analyzer, tests, APK/AAB and IPA builds were NOT RUN. The old `zarid-mobile.zip` bytes were unavailable for legacy delta. The canonical Web ZIP raw bytes remain inaccessible; unified Day 1 closeout remains partial.
- No Production/server/database/customer/provider/Mainnet/app-store operation was performed.

- GitHub evidence commit: [2b7e4fba92b848c2b91df5acd6159538c6849c2f](https://github.com/geram-icp/geram/commit/2b7e4fba92b848c2b91df5acd6159538c6849c2f); report-index correction commit: [fa4e5e7e7d41c8eef3c95211040835f57721ca9f](https://github.com/geram-icp/geram/commit/fa4e5e7e7d41c8eef3c95211040835f57721ca9f).


## 2026-12-12 — Day 1 archive access recheck and Day 2 execution

- Rechecked the owner-provided Dropbox link for `final-zarid-offline-working.zip`. Dropbox metadata confirmed the expected 93,469,205-byte file at `/ZARID/TEMP-TRANSFER-20261212/`; Dropbox content_hash was recorded distinctly from SHA-256.
- The 93 MB binary could not be retrieved into the inspection environment; Dropbox text extraction has a 5 MiB limit. The owner-provided SHA-256 remains unverified, so Day 1 remains partial and the Web ZIP was not extracted or inspected.
- Discovered the three available `geram-icp` repositories. No exact maintainable Backend source revision matching the archived runtime was established.
- Executed Day 2 to the safe extent possible: documented deny-by-default WebSocket authorization requirements, mandatory gateway webhook signature/replay/idempotency controls, atomic ledger/credit expectations, financial mutation trace fields, regression test cases and provider/legal boundaries.
- Added `DAY-2-EXECUTION-LOG-001.md` and `DAY-2-EXECUTION-REPORT-001.md`; updated the Day 1 execution log and engineering index.
- Day 2 status is PARTIAL/BLOCKED. No backend patch, destructive build, Production/server/database/customer/provider transaction, Mainnet or app-store action was performed.
- GitHub evidence commits: `ddceb4235205dcbe7ecf2c56dc180810bce0ebff`, `062f4d0b389d7c4ed06872d2686fa4ea3442e50a`, `925f48118b2455dfe7c2eca0c51c06f3ef807889`, `526a393e14877ff179eafd2c6f1c07449472dab3`.
