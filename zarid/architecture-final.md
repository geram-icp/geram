# ZARID Final Target Architecture & Delivery Blueprint
**Document status:** Consolidated target architecture and preliminary delivery estimate  
**Date:** 2026-12-12  
**Repository:** geram-icp/geram — main  
**Scope:** Architecture, capability classification, delivery sequencing, and operational governance  
**Authorization boundary:** This document is architecture and planning only. It does not authorize source-code changes, production deployment, financial transactions, provider activation, or changes to customer assets.

---

## 1. Executive architecture decision

ZARID should evolve into a ZAR-denominated, ICP-first financial ecosystem with a secure and auditable internal financial core. It should not be built as a collection of loosely connected addons. The platform must have one coherent customer experience, one authoritative internal ledger, explicit asset and settlement boundaries, controlled integrations, and independently observable operational controls.

The recommended strategy is:

1. Preserve the existing Bicrypto Core where it is reliable and economical to do so.
2. Place ZARID-specific financial, identity, security, ICP, reconciliation, and product logic in a dedicated extension/domain layer.
3. Adopt a modular-monolith architecture first, with strict domain boundaries and APIs that permit later extraction into services.
4. Treat ICP as the primary blockchain infrastructure; use controlled adapters for other chains.
5. Make the ZARID ledger the authoritative internal accounting record. Never infer customer backing from a database balance, cached value, exchange screen, or token display alone.
6. Separate internal markets, external exchange execution, and on-chain DEX execution.
7. Deliver the safe financial foundation before adding complex products such as cards, cross-border banking, funds, RWA, or trade finance.
8. Treat every bank, card scheme, exchange, payment rail, custody provider, and jurisdiction as a separately approved integration with legal, operational, and technical gates.

**Product definition:** ZARID is a ZAR-denominated financial account and transaction platform, connected to ICP-native assets and selected external financial rails, with a staged path toward neobank, merchant, investment, trade, and tokenized-asset services.

**Important distinction:** ZAR as the account denomination or accounting unit does not itself create ZAR liquidity, a redeemable claim, a bank deposit, an exchange listing, or a right to settle in South African rand. Each product must specify its issuer, legal claim, reserve/backing, redemption path, settlement currency, and responsible regulated entity.

---

## 2. Current-state assessment: what is present, what is not proven

The following is a preliminary assessment based on prior review of the Bicrypto product documentation and the supplied/previously inspected archive. It is not a fresh source-to-runtime audit of the production server. Therefore, "documented" and "observed in archive" must not be interpreted as "verified operational".

### 2.1 Capability matrix

| Domain | Current evidence | Classification | Required action |
|---|---|---|---|
| Accounts, profiles, roles, permissions, API keys | Described in Bicrypto Core documentation | Existing product capability; deployed state unverified | Audit actual routes, permission enforcement, MFA, privileged access, and account lifecycle |
| KYC levels and review queue | Described in Core documentation | Existing product capability; provider and legal adequacy unverified | Map KYC states to risk tiers, sanctions screening, ongoing monitoring, and jurisdiction rules |
| Fiat / Spot / Ecosystem wallet screens | Described in Core documentation | Existing product capability; ledger correctness and backing unverified | Trace every balance mutation to authoritative journal entries and backing evidence |
| Deposits, withdrawals, internal transfers | Described in Core documentation | Existing product capability; control maturity unverified | Add idempotency, approval tiers, limits, reconciliation, screening, and incident controls |
| Binance / KuCoin / XT Spot adapters | Documented as alternative providers; only one active provider at a time | Conditional architecture approval | Reconcile customer liabilities against provider assets; provider switch requires a full settlement plan |
| Chart Engine | Documented chart and technical-analysis addon | Approved for presentation/analysis only | Use controlled ZARID APIs/streams; no ledger, custody, settlement, or order authority |
| EcoSystem Core | Addon documented, internal market behavior not yet fully verified | Pending review; not approved | Inspect matching, order states, price source, fees, wallet postings, settlement, and failure recovery |
| Payment providers | Core documentation describes multiple payment providers | Existing integration framework; individual providers unverified | Review provider contracts, country eligibility, callbacks, refunds, chargebacks, and reconciliation |
| Admin / audit / scheduled operations | Described in Core | Existing product capability; completeness unverified | Establish immutable audit events, maker-checker approvals, job monitoring, and operational runbooks |
| Frontend | Prior archive review found Next.js 16 / React 19 / TypeScript | Observed in prior archive | Verify deployed version, accessibility, responsive behavior, localization, and security |
| Backend | Prior archive review found a mixed TypeScript/compiled-JavaScript footprint; README indicated incomplete source | Observed in prior archive; source completeness concern | Establish source-of-truth repository, reproducible builds, dependency lock, SBOM, and deploy provenance |
| ICP SDK / packages | Prior archive showed ICP-related dependencies | Dependency presence only | Prove working Canister calls, transaction verification, confirmation handling, and reconciliation |
| NFID / Internet Identity | Target integration, not proven production-ready | Not verified | Design identity adapter and secure account-linking/authorization model |
| ZAR-specific ledger and reserve controls | No verified evidence of a complete independent ZARID ledger and reserve subsystem | Critical gap until proven | Build or substantially refactor |
| RWA / NFT certificates / funds | Bicrypto addon catalogue includes related capabilities | Product/addon presence does not prove legal or operational fitness | New product, legal, custody, issuer, investor-protection, and lifecycle review |
| Neobank / bank accounts / card issuance | No verified operational access or licensed issuing arrangement established | Not present as proven capability | Build partner-based integrations after legal and commercial approvals |
| Trade finance / cross-border bank connectivity | Target business scope only | Not verified | Design and implement from the beginning with partner/legal gates |
| Operational observability and resilience | Not yet evidenced as an end-to-end ZARID control plane | Needs assessment and likely improvement | Central monitoring, alerting, tracing, backup, disaster recovery, and incident response |

### 2.2 Archive findings that must guide implementation

Prior archive analysis reported:
- Frontend stack: Next.js 16, React 19, TypeScript.
- Approximate archive inventory: 2,114 app files, 415 components, 171 TypeScript models, and 462 Swagger API paths.
- Backend layout included around 30 TypeScript API files, only two TypeScript files under backend/src, and a large compiled JavaScript footprint under backend/dist/src.
- Dependencies included Sequelize, MySQL2, Redis/ioredis, Bull/BullMQ, WebSocket/uWebSockets.js, Solidity/Hardhat, Wagmi/Reown/Ethers, and ICP-related packages.
- Prior documentation review showed a version-generation mismatch risk: the vendor's current documentation promotes Bicrypto v7 while the inspected archive appeared to belong to an older generation. The exact deployed and archived release must be confirmed before any upgrade.

These counts are archive observations from earlier work, not a current repository inventory or production measurement. The first delivery phase must revalidate them.

---

## 3. Target architecture: logical layers

### Layer A — Customer experience
- Responsive web application and later native mobile application.
- Retail, business/merchant, institutional/partner, and internal operations workspaces.
- Unified ZAR balance and activity views, but with clear labels for available, pending, reserved, held, and externally settled amounts.
- Accessible UX, clear transaction states, transparent fees and FX disclosures, localization, and consistent support journeys.
- No screen may imply that a pending, cached, indicative, or unbacked amount is withdrawable.

### Layer B — Edge, API, and identity
- API gateway / backend-for-frontend with rate limits, request validation, versioning, and abuse protection.
- Authentication adapters for existing Bicrypto login, NFID, and Internet Identity.
- Separate authorization service and policy engine for role, transaction risk, device/session, amount, jurisdiction, and product permissions.
- Transaction authorization and signing separated from login. High-risk actions require step-up authentication and, where appropriate, maker-checker approval.
- API keys scoped by capability, environment, amount, expiry, and IP/device policy.

### Layer C — ZARID domain modules
Recommended modular-monolith boundaries:
1. Identity & Access
2. Customer / Business Profile
3. KYC, KYB, AML & Sanctions
4. Accounts & Account Lifecycle
5. Ledger & Balance Projection
6. Treasury, Reserves & Safeguarding
7. Deposits, Withdrawals & Internal Transfers
8. FX Quotes & Conversion
9. Payments & Merchant Services
10. Exchange & Trading
11. Asset Registry & Tokenization
12. ICP / Canister Integration
13. Investment, Funds & Crowdfunding
14. RWA / NFT & Marketplace
15. Trade Finance & Commercial Workflows
16. Cards & Issuing Integration
17. Notifications & Customer Support
18. Risk, Fraud & Disputes
19. Admin, Audit & Reporting
20. Reconciliation & Financial Control
21. Integration / Partner Management
22. Data, Analytics & Regulatory Reporting

Each module owns its domain rules and data contracts. Modules may share infrastructure but must not write directly into another module's tables or bypass its APIs.

### Layer D — Integration adapters
- ICP Canister / ICRC adapter.
- NFID / Internet Identity adapter.
- External chain adapters (only after separate approval).
- Binance, KuCoin, XT Spot adapters (mutually exclusive active-provider constraint inherited from documented Bicrypto behavior).
- Banking and open-banking adapters.
- Domestic payment rail adapters.
- Card issuer / processor / scheme adapters.
- KYC/KYB, sanctions, fraud, SMS, email, document, and notification providers.
- Trade-document, FX liquidity, and correspondent partners.

Every adapter must implement health checks, timeouts, retries with bounded backoff, idempotency, circuit breaking, provider-specific error normalization, reconciliation export, and a controlled disable/suspend path.

### Layer E — Platform infrastructure
- Relational database for transactional records.
- Redis only for cache, rate limits, short-lived coordination, and queues—not as the authoritative financial ledger.
- Durable message/outbox pattern for cross-module events.
- Object storage for documents with encryption, retention, and access controls.
- Central logs, metrics, traces, security events, and immutable audit archive.
- Secrets manager / HSM or equivalent managed key custody where appropriate.
- CI/CD with signed artifacts, dependency scanning, SBOM, tests, staged rollout, and rollback.
- Backups, point-in-time recovery, tested disaster recovery, and documented RTO/RPO.

---

## 4. The financial core: highest-priority design

### 4.1 Authoritative double-entry ledger

The ledger is the most critical ZARID component. It must provide:
- Immutable journal entries; corrections through compensating entries, never silent mutation.
- Balanced debit/credit postings for every financial event.
- Unique idempotency keys and deterministic transaction references.
- Explicit account types: customer liability, safeguarded asset, treasury, provider receivable, fees, suspense, settlement-in-transit, reserve, and operational expense.
- Available, pending, reserved, blocked, and settled balance projections.
- Currency and asset precision rules, including explicit ZAR decimal policy and token-unit conversion.
- Effective time, booking time, source, actor, authorization, reason, and correlation ID.
- Reversals, refunds, disputes, chargebacks, and failed/partial settlement states.
- Dual control for privileged journals and manual adjustments.
- Daily and intraday reconciliation with exception queues and escalation.

No user-facing balance is authoritative by itself. Balance screens are projections derived from journal entries and must be reproducible.

### 4.2 Asset and backing registry

For each asset, record:
- Canonical asset ID, symbol, issuer, network, contract/canister, decimals, and standard.
- Legal claim and redemption terms.
- Custodian / key-control model.
- Reserve or backing location and evidence source.
- On-chain and off-chain balance observations.
- Confirmation policy, finality status, and reconciliation cadence.
- Restrictions, freeze/hold rules, and jurisdictional availability.

ZAR denomination must not be conflated with a ZAR bank deposit or South African rand redemption right. Every product must declare the actual claim and settlement mechanism.

### 4.3 Treasury and safeguarding

- Separate customer assets from company operating funds and treasury risk.
- Maintain provider exposure and concentration limits.
- Reconcile bank, exchange, custodian, and Canister balances against customer liabilities.
- Require reserve evidence, independent verification, exception ownership, and signed reconciliation records.
- Withdrawal controls must support risk holds, cooling-off, velocity limits, dual approval, emergency suspension, and controlled resumption.
- Never switch a Spot provider before a customer-by-customer liability and asset settlement plan is complete.

### 4.4 FX and reference rates

- Separate indicative reference rate, executable quote, customer fill, and settled amount.
- Persist source, timestamp, buy/sell side, spread, fee, expiry, and quote ID.
- For Iranian ZAR/IRR analysis, use only the official CBI ETS ZAR banknote/cash (اسکناس) buy and sell RSS rates, keep buy and sell separate, and do not substitute remittance or free-market rates. If official data is unavailable, do not estimate.
- An official reference rate is not proof of executable liquidity or guaranteed conversion.

---

## 5. ICP, Canisters, ICRC, and identity

### 5.1 ICP-first model
- ICP is the primary blockchain target for ZARID-native assets and settlement workflows.
- Use maintained DFINITY SDKs and standards after exact repository, version, license, security, and compatibility review.
- Use ICRC-compatible token interfaces where appropriate; verify the exact standard and implementation rather than assuming all tokens behave identically.
- Design Canister lifecycle, cycles, monitoring, upgrade authorization, controller governance, backup/export, and recovery.
- Verify transaction status from authoritative network responses; handle pending, rejected, duplicate, and uncertain outcomes safely.
- Never credit customer balances solely because a client reports success.

### 5.2 NFID / Internet Identity
- Support identity linking without making an identity provider the financial ledger.
- Bind identity principals to internal customer/account IDs through secure, auditable linking.
- Define recovery, lost-device, compromised-identity, and account-relinking procedures.
- Separate login authentication from transaction approval, signing authority, and custody.
- High-risk withdrawals and key changes require step-up controls.

### 5.3 Other chains
- Add chains only through an asset/network registry and adapter contract.
- Each chain requires chain-specific confirmation/finality, token contract verification, fee handling, bridge/custody risk, and reconciliation.
- Cross-chain bridges are high-risk integrations and are not part of the minimum viable release.

---

## 6. Markets, exchange providers, and trading

### 6.1 Three execution venues must remain distinct
1. **Internal ZARID market:** orders matched by ZARID-controlled matching logic, if and only if that engine is independently validated and approved.
2. **External Spot provider:** orders routed to one selected provider (Binance, KuCoin, or XT under current documented design).
3. **On-chain DEX:** transactions executed on ICP or another approved chain, with on-chain settlement and network-specific risk.

They must not share ambiguous order states, balances, or settlement assumptions.

### 6.2 Binance / KuCoin / XT
- Retain as optional alternative Spot liquidity providers, not three simultaneously active venues under the documented Bicrypto configuration.
- Require provider account inventory, customer liability reconciliation, order/fill/fee/withdrawal records, and independent operational verification.
- KuCoin requires explicit Main/Trade account flow controls.
- XT requires complete settlement before switching, validation of pending-order processing, memo/tag behavior, and rate-limit/no-op failure handling.
- Provider credentials must be least-privilege, isolated, rotated, and never stored in source code.
- Confirm legal and geographic eligibility; do not design workarounds for restrictions.

### 6.3 EcoSystem Core decision
Status remains **pending review; not approved**.
Before adoption, prove:
- Matching engine type and determinism.
- Order lifecycle and cancel/replace semantics.
- Market creation and pair configuration.
- Price discovery, manipulation protections, circuit breakers, and market surveillance.
- Fee calculation and journal postings.
- Wallet separation and ledger integration.
- Partial fills, failed fills, stale orders, duplicate events, and recovery.
- Settlement, reconciliation, and audit evidence.

If these controls are absent, implement a ZARID-controlled internal matching/market service rather than allowing an addon to become an unverified financial authority.

### 6.4 Chart Engine
Use only as chart and technical-analysis UI. Market data must come from controlled ZARID feeds. It cannot authorize orders, post journals, custody assets, or settle transactions.

---

## 7. Product domains and delivery status

### 7.1 Core financial account
- Retail and corporate accounts.
- ZAR-denominated balances with clear asset/legal-claim descriptions.
- Statements, transaction history, internal transfers, beneficiaries, limits, and account status.
- Savings/holding features only after reserve, liquidity, legal claim, and withdrawal terms are defined.

**Action:** Build on verified Core account screens but redesign account/ledger/statement semantics around the ZARID ledger.

### 7.2 IRR ↔ ZAR and domestic payments
- Official reference-rate display with timestamp and buy/sell separation.
- Executable conversion only when authorized liquidity and settlement route exist.- Domestic bank/payment connectivity only through legally authorized institutions and permitted interfaces.
- Reconciliation of payment instructions, callbacks, reversals, refunds, and settlement.

**Action:** Build the quote/conversion and payment orchestration domains; connect providers only after legal and commercial approval.

### 7.3 Merchant and payment services
- Merchant onboarding and KYB.
- Payment links, invoices, QR, API checkout, refunds, reconciliation, settlement reports, and agent/representative network.
- Merchant risk limits, dispute management, and transaction monitoring.

**Action:** New ZARID merchant domain; reuse provider framework only after audit.

### 7.4 Cards
- Potential international card issuing through licensed issuer/processor and scheme-approved arrangements.
- Cardholder lifecycle, authorization, clearing, settlement, chargebacks, limits, tokenization, and card controls.
- ZAR account denomination does not imply scheme acceptance or direct ZAR settlement.

**Action:** Design from scratch around a contracted issuer/processor. No card issuance claim before certification and partner readiness.

### 7.5 Investment, crowdfunding, funds, and RWA
- Issuer onboarding, investor suitability, offering documents, subscription, allocation, distributions, redemptions, transfer restrictions, and reporting.
- RWA registry, legal ownership evidence, servicing, valuation, custody, lifecycle events, and investor rights.
- NFT certificates must not imply legal ownership unless the governing legal structure explicitly provides it.
- Decentralized funds and protocols require smart-contract audits, governance, liquidity and investor-risk disclosures.

**Action:** Separate regulated product architecture; do not activate generic addons as a shortcut.

### 7.6 Trade finance and cross-border services
- Business onboarding, counterparty screening, trade orders, invoices, shipping/customs documents, milestone tracking, financing decisions, disbursement, collection, and settlement.
- Partner/bank/correspondent connectivity, sanctions and export-control screening, country risk, and audit.
- Oman, Türkiye, Russia, South Africa, China, and other corridors require separate country and counterparty approval.

**Action:** New domain from the beginning; partner-first delivery.

### 7.7 Support, notifications, and operations
- Unified support cases, complaint and dispute states, SLA tracking, and escalation.
- SMS/email/push delivery with consent, template governance, provider fallback, delivery evidence, and privacy controls.
- Admin dashboards for system health, queues, reconciliation exceptions, provider status, ledger controls, and security events.

**Action:** Improve existing capabilities; establish operational control tower and auditable runbooks.

---

## 8. Security, risk, compliance, and governance

Minimum controls before handling material customer value:
- Threat model and security architecture review.
- MFA, least privilege, role separation, privileged session controls, secrets management, encryption in transit and at rest.
- Secure software supply chain, dependency scanning, SBOM, signed builds, code review, and penetration testing.
- KYC/KYB, sanctions screening, transaction monitoring, fraud rules, suspicious activity escalation, and retention policy.
- Customer asset safeguarding, reserve verification, reconciliations, withdrawal controls, and incident playbooks.
- Privacy impact assessment and jurisdiction-specific data handling.
- Licensing and legal review per product, country, payment rail, issuer, custodian, and intermediary.
- Business continuity, backup restoration tests, disaster recovery exercises, and incident communication.
- Maker-checker approval for manual ledger adjustments, high-risk withdrawals, provider switches, key changes, and production releases.

No sanctions evasion, regulatory circumvention, or concealment of beneficial ownership is permitted.

---

## 9. User experience and operational usability

ZARID should present one coherent experience while keeping financial states explicit:
- Home dashboard: total portfolio value, available balance, pending items, recent activity, and service status.
- Accounts: account type, asset/legal claim, available/pending/reserved/blocked balances, statements.
- Transfer: recipient validation, fees, expected settlement time, limits, confirmation, and traceable receipt.
- Conversion: separate buy/sell quote, source timestamp, spread, fees, expiry, and final settlement status.
- Markets: venue clearly identified as internal, external Spot, or on-chain DEX.
- Investments: risk, issuer, legal rights, liquidity lockups, fees, and documents before subscription.
- Merchant: payment collection, refunds, reconciliation, and settlement.
- Support: visible case status and complaint escalation.
- Security center: sessions, devices, MFA, linked identities, API keys, and recovery controls.

Design for mobile-first responsiveness, accessible contrast and navigation, plain-language explanations, clear error recovery, and no misleading "success" status before the underlying operation is confirmed.

---

## 10. What to keep, correct, improve, and build from scratch

### Keep (subject to verification)
- Bicrypto Core account, profile, role, permission, KYC, admin, support, and basic transaction workflows.
- Existing frontend foundations if dependency and security audits pass.
- Chart Engine for presentation and technical analysis.
- Optional Spot adapters under the single-active-provider constraint and strict reconciliation.

### Correct / refactor
- Any wallet balance mutation not backed by a journal transaction.
- Permission checks that exist only in the UI rather than the backend.
- Ambiguous pending/success/failed transaction states.
- Missing idempotency and duplicate callback protection.
- Incomplete provider reconciliation and weak provider health detection.
- Unclear separation between internal market, external exchange, and on-chain DEX.
- Mixed/incomplete backend source and non-reproducible build/deployment process.
- Unclear version alignment between archive, installed release, and vendor documentation.
- Logs that do not provide an end-to-end correlation ID or immutable audit trail.

### Improve
- KYC/KYB and risk-based controls.
- Withdrawal approvals, limits, velocity controls, and incident suspension.
- Monitoring, alerting, reconciliation dashboards, audit, backup, and disaster recovery.
- API documentation, test coverage, performance, accessibility, localization, and customer-facing transaction clarity.
- Merchant, support, reporting, and notification workflows.

### Build from scratch or treat as new ZARID domains
- Authoritative double-entry ledger if existing Core cannot prove required properties.
- Asset/backing registry and treasury/safeguarding controls.
- ICP/ICRC transaction adapter with authoritative verification and reconciliation.
- NFID / Internet Identity integration with account linking and signing separation.
- ZAR reference-rate, executable quote, conversion, and settlement orchestration.
- Merchant acquiring orchestration and ZARID payment experience.
- Neobank account and banking partner abstraction.
- Card issuing/processing integration.
- RWA legal-asset registry and lifecycle, investment/crowdfunding governance, and trade-finance workflows.
- Unified risk/fraud and reconciliation control tower if current modules are insufficient.

---

## 11. Delivery roadmap and priority

### P0 — Immediate / stop-the-line foundation (0–4 weeks)
1. Freeze assumptions: identify exact production version, source commit, archive version, database schema, deployment topology, and active providers.
2. Create complete module inventory and route-to-code map.
3. Map every balance mutation and transaction state to database tables, API routes, queues, and external calls.
4. Verify source completeness, build reproducibility, secrets handling, access controls, and backup restoration.
5. Produce threat model and financial control gap assessment.
6. Define asset registry, ledger posting rules, and reconciliation requirements.
7. Do not expand customer-facing financial scope until critical ledger/backing gaps are closed.

**Exit gate:** signed current-state audit, critical risk register, architecture decision records, and testable ledger/reconciliation specification.

### P1 — Financial integrity MVP (weeks 5–12)
1. Implement or refactor double-entry ledger and balance projections.
2. Add idempotency, outbox/event handling, transaction state machine, and immutable audit.
3. Build reconciliation engine for database ledger vs ICP vs exchange/bank/provider sources.
4. Implement asset registry, treasury separation, exposure limits, and withdrawal control workflow.
5. Integrate ICP test environment and prove end-to-end deposit/transfer/withdrawal lifecycle.
6. Add NFID / Internet Identity account linking and step-up authorization.
7. Add core operations dashboard and alerts.

**Exit gate:** independently repeatable end-to-end tests, no unexplained reconciliation breaks, successful backup restore, security review, and controlled pilot readiness.

### P2 — ZARID account and payment MVP (months 4–6)
1. Customer and business account journeys.
2. ZAR statements, internal transfers, beneficiaries, limits, and receipts.
3. CBI official reference-rate ingestion for IRR/ZAR with separate اسکناس buy/sell values and timestamped provenance.
4. Authorized domestic payment partner integration, where legally and contractually available.
5. Merchant onboarding, payment links/API/QR, refunds, and settlement reconciliation.
6. KYC/KYB, AML, sanctions, fraud and dispute workflows.
7. Support, reporting, notifications, and customer operations.

**Exit gate:** pilot with limited product/corridor scope, operational support, documented customer terms, and reconciled settlement.

### P3 — Market and asset expansion (months 6–9)
1. Complete EcoSystem Core review and decide adopt/refactor/replace.
2. Internal ZAR markets only after matching, price integrity, and ledger posting validation.
3. Optional Spot provider activation only after provider and customer liability reconciliation.
4. ICP-native token and asset workflows with audited Canister integration.
5. Investment/crowdfunding/RWA design pilot after legal and custody model approval.
6. Chart Engine integration through controlled feeds.

**Exit gate:** venue separation, market surveillance, asset lifecycle, audit evidence, and legal product approval.

### P4 — International financial ecosystem (months 9–18+)
1. Card issuer/processor program.
2. International banking and correspondent integrations.
3. Trade finance and import/export workflow.
4. Additional country corridors and currency settlement.
5. Multi-chain adapters where justified.
6. Native mobile application and advanced institutional products.

**Exit gate:** each corridor/product independently licensed, contracted, tested, funded, reconciled, and supported.

---

## 12. Preliminary work estimate

These are planning ranges, not a quote or a guarantee. They assume an existing product codebase can be built and maintained, access to the relevant archive and environments, and timely decisions from product/legal/partner stakeholders. Rework may increase the estimate if source code is incomplete or financial logic is deeply coupled.

| Workstream | Indicative effort (person-weeks) |
|---|---:|
| Current-state audit, version/source/deployment mapping | 8–14 |
| Ledger, balances, asset registry, treasury and reconciliation | 22–36 |
| ICP / ICRC / Canister adapter and transaction verification | 10–18 |
| NFID / Internet Identity and authorization | 5–9 |
| Security, risk, AML/KYC and operational controls | 12–20 |
| ZAR account, FX quote, conversion and domestic payment orchestration | 14–24 |
| Merchant payments and reconciliation | 10–16 |
| Exchange / internal market / chart integration | 8–16 |
| Investment, crowdfunding and RWA first controlled release | 16–28 |
| Banking, cards and trade-finance partner integrations | 24–45 |
| UX, accessibility, mobile responsiveness and customer support | 10–18 |
| QA automation, performance, release engineering and resilience | 12–20 |

**Indicative core platform and controlled pilot:** approximately **90–140 person-weeks**, depending on how much of the existing Core can be safely reused and whether the ledger requires replacement.

**Broader international ecosystem:** approximately **150–250 additional person-weeks** beyond the core, with substantial external dependencies. Banking, card scheme, licensing, correspondent, and corridor approvals can dominate calendar time and are not solved by adding developers.

A team of 8–10 people with product/architecture, backend, frontend, blockchain, QA/security, DevOps, and compliance support could target a controlled core pilot in roughly 6–9 calendar months. A broader multi-country neobank and trade ecosystem is more realistically an 18–30+ month program, subject to partner and regulatory lead times.

Suggested minimum delivery team:
- Product owner / program lead: 1
- Solution architect / technical lead: 1
- Backend engineers: 2–3
- Frontend engineers: 1–2
- ICP/blockchain engineer: 1
- QA automation engineer: 1
- DevOps/SRE and security: 1 shared or dedicated
- Compliance/legal/payment specialists: part-time or dedicated by corridor

---

## 13. Critical dependencies and decision gates

1. **Source of truth:** exact Bicrypto version, complete source, reproducible build, and production provenance.
2. **Ledger design:** no financial expansion without approved ledger invariants and reconciliation.
3. **Asset definition:** legal claim, issuer, backing, custody, redemption, and settlement route for every asset.
4. **ICP implementation:** verified Canister and ICRC behavior, transaction finality, controller governance, and recovery.
5. **Identity model:** NFID/II linking, account recovery, transaction authorization, and signing custody.
6. **Provider eligibility:** exchange, bank, card, and payment provider country eligibility and contractual permissions.
7. **Regulatory approval:** jurisdiction and product-specific licensing, AML/KYC, sanctions, data, consumer, and investor rules.
8. **Operational readiness:** monitoring, support, reconciliations, incident response, and disaster recovery.
9. **Explicit approval:** every addon, provider, financial product, and production rollout requires its own recorded decision.

---

## 14. KPIs and release acceptance criteria

Financial integrity:
- 100% of posted financial transactions map to balanced journal entries.
- Zero unexplained ledger-to-provider/on-chain reconciliation differences at release gate.
- 100% idempotency coverage for payment callbacks and externally retried financial commands.
- Every manual journal adjustment has a reason, actor, approval, and audit reference.

Reliability and security:
- Defined service SLOs and measured error budgets.
- Tested backup restoration and disaster recovery.
- No unresolved critical/high security findings at production release.
- All privileged actions logged and attributable.

Customer experience:
- Clear status and traceable receipt for every financial instruction.
- No false success for pending or unconfirmed external transactions.
- Accessible responsive workflows and understandable fee/FX disclosure.
- Support and dispute escalation available before public launch.

Provider and asset controls:
- Daily reconciliation for every external custodian, bank, exchange, and chain.
- Exposure limits and emergency suspension tested.
- Provider switches blocked until the settlement checklist is signed off.

---

## 15. Immediate action list

The highest-value sequence is:
1. Run a read-only production and source audit; establish exact deployed version and code provenance.
2. Create the complete feature inventory and label each item: verified active, present but unverified, broken/incomplete, absent, or not approved.
3. Trace the full deposit-to-ledger-to-withdrawal lifecycle for each currently enabled asset and provider.
4. Approve the ZARID ledger and asset/backing model.
5. Implement reconciliation, treasury separation, and withdrawal risk controls.6. Prove ICP/ICRC end-to-end and NFID/II identity linking in a non-production environment.
7. Deliver ZAR accounts and authorized payment flows.
8. Only then expand into merchant, markets, investments, RWA, cards, and international corridors.

**Recommended strategic priority:** financial integrity first; ICP and identity second; ZAR account and payment experience third; markets and tokenized assets fourth; cards, banking corridors, and trade finance after partner/legal readiness.

---

## 16. Governance and implementation boundary

This blueprint is the consolidated target architecture, not blanket approval of all modules. Previously approved architecture decisions remain:
- Preserve Bicrypto Core with a ZARID extension layer.
- Binance, KuCoin, and XT as conditional alternative Spot providers, with only one active at a time under the documented design.
- Chart Engine for presentation and analysis only.

EcoSystem Core remains pending review. Other addons and product domains require individual assessment and explicit approval. Documentation work does not authorize source-code modifications, deployment, provider activation, customer messaging, financial transactions, or production changes.

---

# Architecture Amendment — 2026-12-12
**Status:** Integrated amendment to this canonical architecture. This section supplements and, where explicitly stated, supersedes earlier planning assumptions. It does not create a parallel architecture.

## A. Canonical project baseline and archive authority

1. The sole authoritative project archive is the previously supplied and fully reviewed `final.zip`, served on the ZARID host at `/var/www/zarid-download/final.zip` and published at `https://zarid.ir/final.zip`.
2. The server-side archive was verified against the previously reviewed copy:
   - Size: 93,470,232 bytes.
   - ZIP entries: 53,159.
   - SHA-256: `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`.
   - ZIP integrity: PASS.
3. The earlier `ZARID-COMPLETE-PROJECT-AND-DATABASE-SNAPSHOT-1691-20261211.zip` was a different snapshot and is not the canonical source of project structure. Its failure to contain an entry named `final.zip` was not evidence that the canonical archive was missing.
4. Do not repeat the full archive review unless the canonical archive hash changes or the user explicitly requests a new review. Future work must use the previously reviewed archive findings and the verified server-side hash above.
5. The public URL-to-file mapping is supported by the Nginx configuration and matching server path. A separate live HTTP response test was not performed by the read-only package; do not claim that HTTP delivery status was independently verified.
6. No architecture decision, implementation, generated artifact, or refactor may introduce a parallel project root, replace the archive's intended structure, or bypass the canonical roadmap. Before any future code change, map the change to the exact existing archive path/module and an approved roadmap item.

## B. Architecture invariants — binding

- Preserve Bicrypto Core as the existing application foundation where its behavior, source provenance, security, and financial controls pass verification. Do not perform a major-version upgrade merely because newer vendor documentation exists.
- Implement ZARID-specific capabilities in a clearly isolated extension/domain layer. Keep a modular monolith as the initial deployment topology; enforce module-owned data and APIs, with later service extraction only when justified by measured scale or isolation needs.
- ICP is the primary blockchain infrastructure for ZARID-native assets and workflows. External chains are adapters and require separate approval.
- NFID and Internet Identity are identity providers. Authentication, account linking, authorization, transaction approval, signing, custody, and recovery are distinct responsibilities; login alone must never authorize a financial transaction.
- The ZARID double-entry ledger is the authoritative internal financial record. Chain, exchange, bank, card, and custodian balances remain external evidence sources and must be reconciled; they are not substitutes for the ledger.
- Redis, queues, UI balances, exchange screens, cached values, and token displays must never become authoritative financial books.
- Do not infer liquidity, backing, redeemability, bank-deposit status, or settlement rights from the ZAR denomination or token symbol.
- No production change, restart, customer communication, real transaction, provider activation, or customer-asset movement is authorized by this architecture document.

## C. Canonical capability map and product domains

The ZARID product architecture is organized around these integrated domains. A capability is considered operational only after source, configuration, runtime, legal authority, and end-to-end evidence have been verified.

1. **ZARID identity and account:** retail, business, institutional, and operational accounts; profile and lifecycle; identity linking; access policies; recovery; devices and sessions.
2. **Financial ledger and treasury:** immutable double-entry journals; balance projections; asset registry; reserve/backing evidence; safeguarding; exposure limits; reconciliation and exception management.
3. **ZAR and FX services:** ZAR-denominated accounts and internal accounting; separately sourced indicative reference rates; executable quotes; conversion; fees; settlement; official CBI ETS ZAR cash/banknote (اسکناس) buy and sell RSS rates retained separately. If the official feed is unavailable, do not estimate or substitute remittance/free-market values.
4. **Payments and merchant services:** deposits, withdrawals, internal transfers, beneficiaries, payment links, invoices, QR, API checkout, merchant onboarding/KYB, refunds, chargebacks, merchant settlement and agent/representative workflows.
5. **ICP and token services:** ICP Canister connectivity; ICRC-1/2/3 interfaces as supported by each asset; transaction verification; account mapping; token registry; cycles, controllers, upgrades, monitoring and recovery.
6. **Markets and liquidity:** internal ZARID markets, external Spot provider routing, and on-chain DEX execution are three separate venues with independent order, balance, risk and settlement states.
7. **Investment and capital formation:** ZAR crowdfunding, decentralized investment funds, subscriptions, allocation, distributions, redemptions, investor suitability, issuer governance and disclosures.
8. **GERAM RWA and digital certificates:** RWA/NFT lifecycle, legal rights, issuer and asset evidence, custody, valuation, servicing, profit-sharing and credit certificates. A token/NFT is not itself proof of legal ownership or a guaranteed return.
9. **International transfers and trade finance:** corridor-specific counterparties, trade documents, shipment milestones, financing, FX, settlement, sanctions/export-control screening and partner reconciliation.
10. **Cards and insured wallet propositions:** Visa or other card programs only through licensed issuer/processor and scheme-approved partners; ZAR wallet credit protection/insurance only with a defined insurer, covered claim, limits, exclusions, premium and claims process. Neither feature is considered live until contracted, licensed and tested.
11. **Banking and financial partners:** ZAR FX/bank-account propositions, payment gateways, domestic banks, international banks, custodians and liquidity providers are partner integrations, not implied platform capabilities.
12. **Customer operations and governance:** support, complaints, disputes, notifications, admin, reporting, compliance, risk, fraud, audit, operational dashboards and incident response.

A ZAR-specific product must pass the **ZAR necessity test**: the product's accounting, settlement, risk, liquidity, customer claim or commercial workflow must materially depend on ZAR as its unit or asset. Generic digitization or a generic payment feature is not sufficient justification to label a capability ZAR-native.

## D. ZAR asset and ICP implementation controls

- Treat the ZAR token's technical metadata as configuration evidence that must be verified against the actual Canister and ledger, not as proof of deployment or backing.
- Previously supplied ZAR technical references include ICRC-1/2/3 support, 3 decimal places, zero stated transfer fee, a stated supply figure of 133,000,000,000,000 units, and legacy Canister ID `fjcpj-hyaaa-aaaad-qmnca-cai`. Revalidate all values against authoritative live Canister responses and the reviewed source before relying on them.
- The previously recorded `mainnet_deployment_authorized=false` is a hard stop: do not claim or initiate a mainnet deployment, migration, mint, burn, controller change, or production token operation without a new explicit authorization and technical/legal release gate.
- ICP source repositories, including DFINITY and GERAM-ICP repositories, are evaluation sources. Before adopting any package or pattern, record exact repository, commit/tag, license, maintenance status, security posture, compatibility and tests. Do not copy dependencies solely because a repository is official or familiar.
- NFID and Internet Identity integrations must include secure principal-to-customer linking, unlink/recovery policy, phishing-resistant step-up controls where available, and separate transaction signing authorization. A compromised identity must not automatically grant unrestricted control of customer assets.

## E. Exchange, charting and addon decisions

- Binance, KuCoin and XT remain conditional alternative Spot liquidity providers. The documented Bicrypto configuration allows only one active Spot provider among these options at a time. No concurrent activation or assumed automatic failover.
- Before a provider switch: freeze new routed activity as required by the approved runbook; inventory open orders, fills, fees, deposits and withdrawals; reconcile every customer liability to provider assets; resolve or explicitly account for pending items; complete and sign a settlement plan; verify legal/geographic eligibility; then obtain separate activation approval.
- XT remains independent of ICP infrastructure and the ZAR treasury. Its adapter must explicitly test pending-order handling, memo/tag requirements where relevant, rate limits, retries, no-op responses, withdrawal states and reconciliation.
- Chart Engine is approved only for chart display and technical analysis using controlled ZARID market-data APIs/streams. It has no ledger, custody, settlement, wallet or order-execution authority.
- EcoSystem Core remains pending and not approved. Do not connect it to live customer balances or settlement until matching, order lifecycle, pricing, fees, wallet isolation, ledger postings, partial fills, cancellation, failure recovery, surveillance and reconciliation have been independently reviewed and approved.
- Every other addon, payment provider, wallet provider, custody provider or protocol requires individual review. Presence in the archive or vendor catalogue is not approval.

## F. Source, repository and implementation discipline

- The reviewed `final.zip` defines the baseline file structure. The GitHub architecture repository records decisions and plans; it does not silently redefine the deployed application's structure.
- Preserve the existing Bicrypto implementation where safe. Do not replace large subsystems or reorganize folders without a file-level mapping, dependency analysis, migration plan, test plan and explicit approval.
- Treat incomplete backend TypeScript source and compiled `dist` artifacts as a source-governance risk. Establish the authoritative source repository, reproducible build, dependency lock, release provenance and build artifact mapping before refactoring.
- Maintain API contracts and module ownership. No direct cross-module table writes. Use versioned contracts, transactional outbox/inbox, idempotency and correlation IDs for cross-domain workflows.
- All financial commands must use explicit state machines, authorization policies, idempotency keys, balanced journal postings, and reconciliation evidence.
- Every proposed change must identify: archive path/module, current behavior, target behavior, dependencies, data impact, security impact, migration/rollback, tests, release gate and acceptance evidence.

## G. User experience and operational standards

- Customer-facing ZARID interfaces must distinguish available, pending, reserved, blocked, held and settled values, with explicit asset/legal-claim labels, fees, FX quote source/time, expiry and settlement status.
- Never display success before the authoritative external or internal operation has reached the defined success/finality state.
- SMS Admin V5 and its associated administrative interface must remain entirely English and left-to-right (LTR), including navigation, labels, statuses, help and messages.
- JAM operational packages must be self-contained, auditable and conservative: read-only by default; no `exit` or shell-closing behavior; no unapproved restarts; no Redis/session/account/customer-data deletion; no real SMS/email or financial action without the relevant approval; syntax-check before execution; create reports with stable package IDs and explicit begin/end markers. Never invent a report URL or claim a package ran until its actual report is available.
- User-facing operational controls must expose only actions that are implemented and verified. Copy operations must copy a local, complete bundle; report-send actions must submit the actual verified report link or explicitly request the report output when publication is unavailable.

## H. Delivery roadmap — sequencing and parallel work

The phase gates in Section 11 remain binding. Within those gates, work may proceed as parallel, integrated workstreams where there is no dependency or production risk:

- **Workstream 1 — Baseline and source provenance:** final.zip path/hash, deployed version, source commit, dependency and build provenance.
- **Workstream 2 — Core module and route inventory:** map existing Bicrypto features, APIs, permissions and UI to ZARID domains.
- **Workstream 3 — Ledger and financial invariants:** account model, journal schema, state machine, posting rules, reversals and idempotency.
- **Workstream 4 — Treasury and reconciliation:** customer liabilities, bank/exchange/canister assets, reserves, provider exposures and exception queues.
- **Workstream 5 — ICP/ICRC:** Canister adapter, transaction verification, token registry, lifecycle and test environment.
- **Workstream 6 — NFID/II and authorization:** identity linking, recovery, step-up authentication and transaction authorization.
- **Workstream 7 — FX and ZAR account:** CBI reference feed, buy/sell separation, executable quote and settlement orchestration.
- **Workstream 8 — Payments and merchant:** domestic partner feasibility, deposits/withdrawals, merchant flows, refunds and settlement.
- **Workstream 9 — Exchange and market data:** provider adapter review, single-active-provider control, EcoSystem Core assessment and Chart Engine.
- **Workstream 10 — Investment and GERAM RWA:** crowdfunding, funds, certificate lifecycle, legal claim, custody and investor protection.
- **Workstream 11 — International, cards and trade:** corridor/partner/legal feasibility, Visa issuer/processor, banking and trade-finance workflows.
- **Workstream 12 — Security, UX, QA and operations:** threat model, accessibility, English LTR admin requirements, monitoring, JAM runbooks, backup/DR and acceptance testing.

These workstreams may be planned in a 12-week coordinated discovery/design cycle, but this does not mean all 12 product domains can be implemented or launched in 12 weeks. P0/P1 financial and security gates take precedence; dependent build and rollout remain staged.

## I. Revised classification rule

Every feature in the implementation backlog must carry one status:
- **KEEP:** present in final.zip and suitable for reuse after verification.
- **CORRECT:** present but behavior, security, financial semantics, UX or integration is defective or ambiguous.
- **IMPROVE:** present and usable, but requires reliability, scale, observability, accessibility or control improvements.
- **BUILD:** absent or unsuitable; implement as a ZARID-owned domain/adapter within the existing project structure.
- **PENDING APPROVAL:** technically possible but not approved for integration, activation or production.
- **NOT APPLICABLE / DEFERRED:** outside the approved release scope or blocked by legal/partner/dependency gates.

No feature may be called "existing and operational" based only on documentation, dependency presence, a UI screen, an addon listing or a compiled route.

## J. Supersession and governance

This amendment is part of `architecture-final.md` and must be read with Sections 1–16. If an earlier generic statement conflicts with a specific binding control in this amendment, the more specific control in this amendment prevails. The previously approved decisions in `decision-log.md` remain in force. Any change to the canonical archive hash, architecture invariants, provider selection, financial controls, roadmap gates or production authorization requires a new dated decision-log entry and explicit approval where applicable.


## Architecture Amendment — 2026-12-12: Market growth and developer ecosystem

The ZARID target architecture explicitly includes market development and commercial distribution as first-class domains alongside financial, product and infrastructure domains. This includes market intelligence, brand/content, campaigns, CRM, sales pipeline, customer onboarding and success, partner/agency management, referral and commission administration, and privacy-aware growth analytics.

A dedicated developer ecosystem is also in scope: developer portal, project workspaces, scoped API credentials, sandbox/test assets, versioned APIs and SDKs, webhooks, integration certification, technical support, product directory/marketplace and ecosystem grants.

Referral and MLM capabilities must be architecturally distinguishable. A basic referral mechanism does not imply authorization for multi-level compensation. MLM remains disabled pending jurisdiction-specific legal review, transparent plan terms, anti-pyramid safeguards, independent approval and separate explicit activation approval. No commission may be based solely on recruitment, unverified signups, speculative token appreciation or fictitious volume. Commission obligations must pass through approved ledger commands; commercial users have no financial posting or custody authority.

All marketing and sales claims require an approved evidence-backed claims process. ZAR adoption KPIs must measure real, reconciled utility and repeat economic activity, not registrations or raw token transfer counts. See [market-growth-and-developer-ecosystem-architecture.md](market-growth-and-developer-ecosystem-architecture.md) for the detailed target specification. This amendment is documentation-only and does not authorize campaigns, recruitment, commission payments, production APIs, partner activation or source-code changes.
