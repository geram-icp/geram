# ZARID Integrated Execution Program — ZAR, ICP, GERAM, Wallet and Neobank

**Date:** 2026-12-12  
**Status:** Approved planning baseline; implementation and production activation remain separately gated  
**Scope:** ZARID web, Android, iOS, ZAR wallet, ZAR-based neobank proposition, ICP infrastructure, GERAM asset ecosystem, payments, markets, developer ecosystem and commercial operations.

> This program is subordinate to [architecture-final.md](architecture-final.md), [target-system-architecture.md](target-system-architecture.md), [unified-web-mobile-architecture.md](unified-web-mobile-architecture.md), [mobile-application-assessment.md](mobile-application-assessment.md) and [implementation-backlog.md](implementation-backlog.md). The canonical application baseline remains `final.zip` with SHA-256 `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`. This document authorizes planning and documentation only, not source changes, financial operations, deployment, token operations, launch, or Production release.

## 1. Executive direction

Build ZARID as one ZAR-centric digital financial product delivered through three coordinated clients—`zarid.ir`, Android and iOS—on one governed backend and one authoritative financial control plane. The product should combine:

1. A secure ZAR wallet and account experience.
2. A neobank-style service layer for payments, transfers, savings-like products, statements, cards and partner banking—only to the extent supported by licensed institutions and enforceable agreements.
3. ICP-native token and application infrastructure using verified ICRC interfaces and controlled Canister services.
4. GERAM as the governed asset, issuance, participation and servicing ecosystem for eligible real-world and digital assets.
5. ZARID market, merchant, investment, crowdfunding, trade and developer capabilities.
6. A unified web/mobile experience with shared identity, API contracts, product rules, financial state machines, risk controls and release governance.

The differentiator is not digitizing generic banking screens. ZAR must be economically material: account denomination, ledger accounting, settlement, liquidity, investment subscriptions/distributions, merchant pricing or cross-border use must genuinely depend on ZAR. A feature that works identically without ZAR is not automatically a ZAR-native priority.

## 2. Non-negotiable architecture and control principles

- **One product, three clients:** web, Android and iOS use the same domain services and versioned API contracts. Platform-specific UX is allowed; client-specific financial logic is not.
- **Modular Monolith:** preserve verified Bicrypto Core behavior where safe; place ZARID-specific capabilities in explicit domain modules. Do not split into microservices before operational and scaling evidence justifies it.
- **Ledger authority:** an internal double-entry ledger is the authoritative record of ZARID customer obligations. Token balances, bank balances, exchange balances, payment-provider balances and treasury balances remain distinct asset locations and must reconcile to liabilities.
- **No implied backing:** token denomination, supply metadata, a wallet display, a reference rate or an on-chain transfer does not prove reserve backing, redemption, liquidity, deposit protection, insurance or bank status.
- **ICP-first, evidence-led:** verify Canister IDs, Candid interfaces, ICRC standards, source revision, controllers, deployment history, fees, precision, supply and transaction semantics in a controlled environment before integration. The recorded `mainnet_deployment_authorized=false` remains a hard stop.
- **Identity is not financial authority:** NFID/Internet Identity may support authentication and identity linking. They do not independently authorize withdrawals, custody, treasury actions or financial signing.
- **One active Spot provider:** Binance, KuCoin and XT remain alternative providers under the existing Bicrypto constraint. A switch requires liability/asset reconciliation, open-order and pending-item treatment, a settlement plan, independent verification and legal/geographic clearance.
- **No hidden financial side effects:** every deposit, withdrawal, transfer, conversion, trade, fee, commission, refund, distribution and adjustment must have explicit state transitions, idempotency, balanced postings, reversals and audit evidence.
- **Legal perimeter:** ZARID must not describe itself as a bank, insured deposit account, licensed investment manager, card issuer, remittance provider or regulated exchange unless the relevant authorization and contractual structure actually support that claim.
- **Evidence before status:** distinguish PRESENT IN ARCHIVE, DOCUMENTED, STATICALLY VERIFIED, TESTED IN NON-PRODUCTION, PRODUCTION VERIFIED and NOT VERIFIED. Do not infer runtime capability from a screen, package, route name or vendor manual.

## 3. Product architecture and domain catalogue

### 3.1 ZAR wallet and account core

Target capabilities:
- Customer ZAR account lifecycle: create, verify, restrict, suspend, close and recover.
- Available, pending, reserved, held and settled balance views, each derived from ledger-backed state.
- Internal ZAR transfers with recipient validation, limits, fees, idempotency, fraud checks and clear finality.
- Deposit and withdrawal orchestration through approved banking, payment or on-chain partners.
- Transaction history, statements, downloadable records, notifications, dispute and support workflows.
- Multiple asset sub-accounts where needed, while clearly separating ZAR denomination from the underlying asset and custody location.
- Address book, payment references, QR/payment requests and merchant checkout where supported.
- Account-level risk controls, limits, step-up authentication and recovery.

Required controls:
- Double-entry journal and immutable audit trail; corrections through compensating entries, never silent balance edits.
- Reconciliation across customer liabilities, safeguarded/partner assets, Canister balances, exchange balances and in-flight transactions.
- Per-transaction idempotency keys, replay protection, state machines and timeout recovery.
- Withdrawal allowlists or risk-based controls, cooling-off/step-up rules where appropriate, dual control for privileged operations and independently logged approvals.
- Clear customer disclosures for fees, settlement time, reversibility and the legal nature of each balance.

### 3.2 ZAR-based neobank proposition

Deliver a neobank-style interface and service orchestration, not an unsupported claim that ZARID itself is a bank.

**Potential services, subject to partner and jurisdiction approval:**
- Named or virtual accounts through a licensed banking partner, if available.
- Local collection and payout rails through licensed payment partners.
- Salary, contractor, bonus and commission receipt in ZAR where lawful and operationally supported.
- Scheduled payments, recurring transfers, beneficiary management and payment status tracking.
- Card-linked spending through an approved issuer/processor and scheme program.
- Savings or yield products only where the legal structure, custody, risk, liquidity, valuation and disclosure are explicit; do not imply guaranteed returns.
- Merchant acquiring/checkout and settlement in ZAR.
- International transfers and trade-related payments through permitted corridors and verified counterparties.
- Account statements, confirmations, fees, limits, complaints and customer support.

**Partner feasibility gates:** identify the licensed entity, countries served, account holder and beneficial owner, safeguarding model, settlement bank, payment scheme, safeguarding/insolvency treatment, sanctions and AML/KYC responsibilities, complaint ownership, data residency, outsourcing obligations, fees, service levels, termination and customer migration plan. If no qualifying partner exists, classify the feature as DEFERRED—not as a simulated live banking service.

### 3.3 ICP and ZAR token infrastructure

- Verify the live token and Canister identity against authoritative sources; confirm ICRC-1/2/3 support, decimals, fee behavior, supply, mint/burn permissions, controllers, upgrade policy and transaction history.
- Create a versioned ZAR asset registry containing network, Canister ID, token standard, precision, fee, custody/ownership model, legal claim, reserve classification, supported operations and risk status.
- Build a controlled ICP adapter boundary for balance queries, transfers, approvals, transaction verification, notifications and recovery.
- Separate user wallet access, platform custody (if any), treasury, operational Canisters and application Canisters.
- Use test Canisters/local replica/test environment first. No mainnet deployment, migration, mint, burn, controller change or production token operation without a separate explicit authorization.
- Treat finality and confirmation according to the verified network and application contract; never label a submitted transaction as settled before verification.
- Design key management, threshold/signing policy, controller governance, monitoring, upgrade safety and incident recovery before custody-sensitive use.

### 3.4 GERAM asset and participation ecosystem

GERAM should become the governed issuance and lifecycle layer for eligible asset-backed and participation products, connected to ZARID but not allowed to bypass its ledger and risk controls.

Product families:
- Real-world asset (RWA) registration and evidence dossier.
- Issuer onboarding, beneficial ownership, authority and asset eligibility.
- Legal rights and claim mapping: ownership, debt, revenue share, profit share, use rights or contractual participation must be distinguished.
- Independent valuation, custody/registry evidence, insurance (if any), servicing and periodic reporting.
- GERAM NFT or tokenized certificate as a digital representation of specified rights—not proof of title by itself.
- ZAR-denominated subscription, allocation, distribution, redemption or repayment where legally enforceable.
- Investor eligibility, risk disclosures, concentration limits, suitability/appropriateness and transfer restrictions.
- Corporate actions, income collection, fees, defaults, disputes, maturity and wind-down.
- Public evidence and audit trail with privacy-preserving access to confidential documents.

Every issuance must have an approved term sheet, enforceable legal documents, verified issuer and asset, valuation methodology, custody/servicing arrangement, cash-flow waterfall, default and recovery process, investor disclosures and an independently reconciled ZAR ledger flow. Do not tokenize first and define the legal right later.

### 3.5 Markets, liquidity and investment

- Preserve existing Spot functionality only after tracing order lifecycle, wallet separation, fees, fills, partial fills, cancellation, settlement, ledger posting and reconciliation.
- Keep Chart Engine limited to chart display and technical analysis through controlled market-data interfaces.
- Keep EcoSystem Core pending until matching, pricing, fees, asset isolation, ledger effects, partial fills, cancellation, recovery, surveillance and reconciliation are independently assessed.
- Treat Binance, KuCoin and XT as mutually exclusive active Spot-provider alternatives, not parallel active providers.
- Build internal ZAR markets only with defined market operator, asset admission, market integrity, custody, pricing, liquidity, settlement and surveillance controls.
- Decentralized funds require governance, NAV/valuation, subscriptions/redemptions, custody, liquidity terms, reporting and legal review.
- Crowdfunding requires issuer and project due diligence, investor eligibility, escrow/segregation, milestone release, refunds/default handling and transparent disclosures.

### 3.6 Payments, merchant, trade and cross-border services

- ZAR merchant accounts, payment intents, QR/request-to-pay, checkout, refunds, disputes and settlement.
- Partner-based local collection/payout, with explicit settlement evidence and reconciliation.
- International corridors only after country-by-country licensing, sanctions, counterparty, FX, bank, logistics and beneficial-ownership review.
- Trade finance only with verified trade documents, goods/services evidence, shipment milestones, counterparty screening, payment waterfall, dispute/default handling and approved financing structure.
- CBI reference rates: for ZAR and IVU calculations use only the official CBI ETS ZAR banknote/cash (اسکناس) RSS rates; preserve buy and sell separately. Do not substitute remittance rates, free-market rates or other sources. If unavailable, do not estimate. This reference is not an executable liquidity quote.

### 3.7 Commercial growth and developer ecosystem

- Market intelligence, approved product positioning and evidence-backed claims.
- Campaigns, consent-aware CRM, lead and sales pipeline, customer onboarding and customer success.
- Partner/agency due diligence, territory, role scopes, certification, performance and offboarding.
- Referral and commission plans with versioned rules, verified qualifying events, reversals, disputes and ledger payable interface.
- MLM remains disabled pending jurisdiction-specific legal review, anti-pyramid/fraud safeguards and separate activation approval.
- Developer portal, versioned API catalog, SDKs, sandbox, webhook simulator/logs/retry, scoped credentials, rate limits, certification and integration support.
- Product directory/marketplace and ecosystem grants with independent governance, milestone evidence and conflict-of-interest controls.
- KPIs must measure verified ZAR use, reconciled transaction value, repeat usage, settlement success, customer outcomes and partner quality—not downloads, impressions or nominal token volume alone.

## 4. Web and mobile unification

The web app and Flutter mobile app must converge on the same backend contracts and customer journeys.

### Shared foundations
- Canonical API inventory mapping every web and mobile repository call to the exact backend handler, method, path, request/response schema, auth/permission, error, pagination, idempotency and financial effect.
- Verified OpenAPI contract and generated TypeScript/Dart clients; compatibility tests and controlled adapters for legacy endpoints.
- One identity/customer model with separate revocable browser/device sessions.
- Real server-issued access/refresh token lifecycle, rotation, expiry, revocation and secure storage; no placeholder refresh tokens.
- No sensitive token, user payload, response header or personal data in application logs.
- Dev/staging/production origins and app identities explicitly separated; no demo endpoint in release configuration.
- Server-side feature policy and authorization. A hidden mobile button is not access control.
- Shared design tokens, terminology, status/error semantics, localization, RTL/LTR, accessibility and platform-appropriate navigation.
- Realtime updates are advisory; clients reconcile against authoritative server state. Offline actions must not create unverified financial effects.
- Coordinated CI, SBOM, signed reproducible artifacts, compatibility matrix, staged rollout, kill switches and rollback.

### Existing mobile archive blockers to resolve
The static archive review recorded a demo API/WebSocket origin, Android INTERNET permission only in the debug manifest, debug signing configured for release, placeholder refresh-token persistence and sensitive authentication/session logging. These remain blockers until corrected in source, built as release artifacts and tested. iOS release settings require separate verification. The existing archive has not been runtime-tested in this environment.

## 5. Execution phases and decision gates

The phases are sequential at their financial dependencies; independent discovery and documentation can run in parallel. Calendar ranges below are planning windows, not delivery commitments.

| Phase | Indicative window | Primary work | Exit gate |
|---|---:|---|---|
| 0. Evidence and operational truth | Weeks 1–2 | Production/source provenance; web/mobile/backend map; permissions; schema and balance mutation paths; backups, restore evidence, security and runtime topology | Known source/release provenance; critical balance paths mapped; no unresolved critical custody/control unknowns |
| 1. Financial and identity foundation | Weeks 3–4 | Ledger target and posting contract; asset/treasury registry; reconciliation design; auth/session model; ICP/ICRC verification; API contract baseline | Reviewed ledger invariants, liability/asset reconciliation model, verified identity and token contracts in non-production |
| 2. Unified wallet and client parity | Weeks 5–6 | ZAR account lifecycle; wallet/deposit/withdraw/transfer state machines; web/mobile API parity; release blocker remediation design and tests | Same synthetic journeys pass across web/Android/iOS; financial state reconciles; mobile release build security gates pass |
| 3. Neobank and merchant pilot design | Weeks 7–8 | Partner due diligence; local payment and merchant flows; statements, recurring payments, limits, support and operational dashboards | Named licensed partners and approved legal structure; end-to-end non-production settlement/reconciliation evidence |
| 4. GERAM and investment product design | Weeks 9–10 | Issuer/RWA workflow; legal rights; valuation/custody/servicing; ZAR subscription/distribution; crowdfunding/fund controls | At least one product dossier passes legal, asset, valuation, custody, investor and ledger review; no public issuance implied |
| 5. Ecosystem and controlled pilot readiness | Weeks 11–12 | Developer portal/API/SDK; partner/referral operations; analytics; incident and support runbooks; pilot acceptance pack | Independent security, financial, legal, partner, support and operational sign-offs; explicit pilot/release authorization |

**Important:** a 12-week cycle completes coordinated discovery, architecture, contracts, evidence, non-production validation and pilot readiness where dependencies permit. It does not promise that banking partnerships, licensing, mainnet operations, card issuance, international corridors, investment products or public launch will be completed in 12 weeks.

## 6. Twelve integrated workstreams

1. **Identity and trust:** customer identity, KYC/AML partner responsibilities, authentication, MFA, device sessions, recovery, consent and audit.
2. **ZAR wallet and ledger:** account lifecycle, double-entry ledger, balances, statements, reversals, limits and reconciliation.
3. **ICP and token infrastructure:** Canister/ICRC verification, adapter, transaction evidence, key governance and test environment.
4. **Treasury and liquidity:** reserve/asset registry, partner exposure, executable quotes, liquidity and settlement.
5. **Neobank and payments:** partner accounts, collection, payout, merchant, salary and recurring payment workflows.
6. **Web/mobile unification:** API contracts, generated clients, shared journeys, app security, accessibility and release parity.
7. **Markets and exchange:** internal/external market boundaries, one-active-provider guard, order lifecycle and market integrity.
8. **GERAM and RWA:** issuer, asset evidence, legal rights, valuation, custody, servicing, distributions and default handling.
9. **Crowdfunding and funds:** issuer/investor eligibility, subscriptions, escrow, NAV, redemptions, disclosures and reporting.
10. **Trade and international corridors:** country/counterparty eligibility, documents, FX, logistics, sanctions and settlement.
11. **Commercial growth and developers:** CRM, sales, agencies, referral, SDK/API, sandbox, grants, marketplace and certification.
12. **Risk, compliance and operations:** security, fraud, privacy, audit, customer support, incidents, business continuity and control dashboards.

Each workstream uses the same delivery record: challenge → ZAR-specific solution → process → owner → dependencies → evidence → acceptance criteria → risk/legal gate → release gate.

## 7. Priority and feature disposition

### P0 — Must prove before financial rollout
- Deployed source/release provenance and complete route/permission map.
- Every balance mutation path and the authoritative posting boundary.
- Ledger invariants, reversals, idempotency and audit.
- Customer liabilities versus safeguarded/partner/Canister/exchange assets.
- Withdrawal and privileged-action authorization.
- Backup integrity and tested restore; incident and recovery readiness.
- Web/mobile API and authentication contract; mobile release blockers.
- ICP/ICRC asset identity and operation verification before any production integration.

### P1 — Core product foundation
- ZAR account and wallet lifecycle.
- Treasury and asset registry.
- Reconciliation engine and operations dashboard.
- Unified web/Android/iOS identity, API and financial journey parity.
- Controlled ICP adapter and transaction verification.
- Customer statements, notifications, support and dispute workflows.

### P2 — Controlled service enablement
- CBI reference-rate adapter with strict اسکناس buy/sell separation.
- Executable FX quotes and settlement evidence.
- Merchant and partner payment orchestration.
- Exchange adapter certification and Chart Engine boundary.
- Neobank partner feasibility and non-production integration.
- Developer portal, SDK, webhooks, CRM and partner governance.

### P3 — Expansion, only after product-specific gates
- GERAM RWA/NFT certificates and revenue/profit-sharing structures.
- ZAR crowdfunding and decentralized investment funds.
- Insured wallet proposition with actual policy and coverage terms.
- Cards through licensed issuer/processor.
- International ZAR transfers and trade finance.
- Ecosystem marketplace and grants.

### Feature classification
Every existing archive feature must receive one of: **KEEP**, **CORRECT**, **IMPROVE**, **BUILD**, **PENDING APPROVAL**, or **DEFER**. No feature is considered KEEP merely because its UI exists. Each classification must include archive path, source evidence, API/handler, data ownership, security/financial effect, test status and dependency.

## 8. Management, delivery and reporting

### Required roles
- Executive sponsor / product owner.
- Chief architect / technical lead.
- Backend and financial-domain lead.
- Ledger/treasury/reconciliation lead.
- ICP/Canister engineer.
- Web and Flutter mobile leads.
- Security/SRE and release engineering.
- Compliance/legal and partner due-diligence lead.
- GERAM asset/product lead.
- QA automation and independent financial-control reviewer.
- Customer operations, support and growth/developer-relations leads.

One person may hold multiple roles initially, but financial approval, code implementation and independent reconciliation should not collapse into one unchecked authority.

### Weekly control dashboard
Report by workstream and phase:
- Planned / in progress / blocked / verified / accepted.
- Evidence links and exact archive paths.
- API contract coverage and unresolved mismatches.
- Financial paths mapped and tested.
- Unreconciled liabilities/assets and aged exceptions.
- Deposit/withdrawal/transfer success, failure and pending age.
- Authentication/session and security findings.
- ICP transaction verification and Canister health in the approved environment.
- Mobile build/test status by OS and release flavor.
- Partner/legal approvals and outstanding conditions.
- Customer support/dispute backlog.
- ZAR active users and repeat usage only when measured from verified, non-duplicated records.

### Change and release control
- Architecture/design acceptance is not source or Production authorization.
- Implementation requires an explicit scoped approval, code review, tests and rollback plan.
- Mainnet, mint/burn, controller change, custody movement, banking/card activation, external funds transfer and customer-facing launch require separate approvals and applicable legal/partner sign-off.
- No Production restart, deployment, database migration or real customer transaction is included in this program by default.

## 9. Immediate execution sequence

1. **UNI-001 + MOB-003:** complete exact cross-client/backend mapping. For every mobile and web call, record the exact handler, contract, authorization, errors, pagination, idempotency, ledger effects and equivalent journey.
2. **ZB-002 through ZB-009:** close the P0 operational evidence gaps, building on the actual baseline audit report rather than repeating completed archive checks.
3. **TZA-001 + TZA-002 + ZB-101:** map real archive modules and data model to target domains, then specify the ledger chart of accounts and posting contract.
4. **MOB-001/MOB-002 + UNI-003/UNI-004:** define and remediate mobile release configuration, authentication/session lifecycle, app identity and environment alignment.
5. **ZB-102/ZB-103/ZB-104:** asset/treasury registry, reconciliation and ICP/ICRC verification in a controlled non-production environment.
6. **MOB-004 + UNI-005:** validate identical wallet and financial journeys across web and mobile against the authoritative ledger.
7. Start partner, legal, GERAM and developer ecosystem feasibility work in parallel as documentation only; do not activate financial products before their gates.

The first deliverable is a traceable evidence matrix, not a UI redesign or a new production deployment.

## 10. Acceptance definition

The integrated product is ready for a controlled pilot only when:
- customer balances are ledger-derived and all material asset/liability positions reconcile;
- every financial command has authorization, idempotency, state transitions, reversals and audit;
- the ZAR asset and ICP contracts are verified and the approved environment passes transaction tests;
- web, Android and iOS use the same verified API and financial rules;
- mobile release artifacts pass security, signing, build and device tests;
- partner banking/payment/card services have enforceable agreements and clear responsibility;
- each GERAM product has enforceable rights, asset/issuer evidence, valuation, custody/servicing, disclosures and servicing/default procedures;
- security, legal/compliance, operations, customer support and independent financial-control reviewers sign off;
- a separate explicit pilot/release authorization is recorded.

Until then, the correct status is design, assessment or non-production validation—not live banking, insured wallet, guaranteed investment, backed token or production-ready service.
