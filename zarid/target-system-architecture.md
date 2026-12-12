# ZARID Target System Architecture

**Date:** 2026-12-12  
**Status:** Target architecture specification — design baseline, not implementation authorization  
**Repository:** `geram-icp/geram`, branch `main`  
**Canonical application baseline:** `https://zarid.ir/final.zip`  
**Canonical SHA-256:** `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`  
**Parent authority:** [architecture-final.md](architecture-final.md)  
**Execution register:** [implementation-backlog.md](implementation-backlog.md)

> This document refines the approved target architecture into module boundaries, ownership rules, financial flows, interfaces, security controls, and migration gates. It is documentation only. It does not authorize application-code changes, database migrations, provider activation, Canister deployment, customer transactions, or production rollout.

## 1. Architecture outcomes

ZARID shall be a ZAR-denominated financial platform with an auditable internal financial core and controlled links to ICP and approved external financial rails.

The target must deliver:

1. One authoritative, immutable double-entry internal ledger.
2. Explicit separation between customer liabilities, safeguarded assets, treasury funds, provider balances, and on-chain assets.
3. Clear ownership of customer, account, asset, transaction, order, investment, and settlement data.
4. Reliable asynchronous workflows with idempotency, durable events, bounded retries, and reconciliation.
5. A consistent customer, merchant, partner, and operations experience.
6. ICP-first digital-asset integration without confusing token denomination with legal backing, redemption, or liquidity.
7. A modular-monolith implementation that can later be decomposed without redesigning domain ownership.
8. Evidence-based migration from the current deployment, preserving safe Bicrypto capabilities without inheriting unsafe financial authority.

## 2. Binding architecture constraints

The following constraints inherit from `architecture-final.md` and its decision log:

- The reviewed `final.zip` is the sole canonical application archive baseline. Do not repeat its full review unless its SHA-256 changes or the user requests it.
- Preserve Bicrypto Core where its behavior, security, and economics are verified. Put ZARID-specific rules in owned domain modules; do not make vendor add-ons authoritative for customer funds.
- Start as a modular monolith with strict module contracts and data ownership. Do not introduce microservices merely for fashion.
- The ZARID ledger is the authoritative internal accounting record. UI balances, caches, exchange screens, Canister displays, and provider statements are not substitutes.
- ICP is the primary blockchain infrastructure. Mainnet deployment, mint/burn, controller changes, migrations, and other privileged Canister operations remain disabled until separately authorized.
- NFID / Internet Identity are identity mechanisms, not ledger, custody, or transaction-approval authorities.
- Binance, KuCoin, and XT remain alternative Spot providers with one active provider at a time under the documented Bicrypto configuration. Provider switching requires a complete liability/asset reconciliation and settlement plan, plus separate approval.
- Chart Engine is presentation and analysis only. EcoSystem Core remains pending independent review and is not approved as a financial authority.
- CBI ZAR reference rates must use only the official ETS ZAR banknote/cash (اسکناس) RSS buy and sell values, kept separate. If unavailable, do not estimate. An indicative rate is not executable liquidity.
- No implementation or production action follows from this design document alone.

## 3. Logical system topology

```mermaid
flowchart TB
  UX[Customer / Merchant / Partner / Operations UX]
  EDGE[Edge API · BFF · Rate Limits]
  IAM[Identity · Authorization · Policy]
  DOM[ZARID Domain Modules]
  CORE[Financial Core: Ledger · Treasury · Reconciliation]
  ADAPT[Integration Adapters]
  ICP[ICP / ICRC Canisters]
  EXT[Banks · Payment Rails · Exchanges · Card Partners]
  DATA[(Relational Store · Outbox · Object Storage)]
  OBS[Risk · Compliance · Audit · Monitoring]

  UX --> EDGE --> IAM --> DOM
  DOM --> CORE
  DOM --> ADAPT
  CORE --> DATA
  DOM --> DATA
  ADAPT --> ICP
  ADAPT --> EXT
  IAM --> OBS
  DOM --> OBS
  CORE --> OBS
  ADAPT --> OBS
```

This is a logical view, not a deployment diagram. The first implementation may run in a small number of deployable processes while retaining these boundaries in code, data access, and tests.

## 4. Runtime and architectural layers

### 4.1 Experience layer

- Retail/customer workspace.
- Business and merchant workspace.
- Partner/institutional workspace.
- Operations and administration workspace.
- Responsive web first; mobile clients may follow through versioned APIs.
- Present balances with distinct available, pending, reserved, held, and settled states.
- Show the asset/legal claim and settlement route; never imply that an indicative quote or unbacked token amount is withdrawable.
- SMS Admin V5 and other specified administration interfaces remain English and left-to-right.

### 4.2 Edge and application interface

Responsibilities:
- API routing, versioning, schema validation, authentication enforcement, rate limiting, request size limits, abuse protection, and correlation IDs.
- Backend-for-frontend composition only; it must not own financial rules.
- Idempotency-key validation for mutating financial requests.
- Standard error envelope and stable external API contracts.
- No direct database access from clients or frontend code.

### 4.3 Identity and authorization

Separate these concepts:
- Authentication: who controls the session?
- Customer identity: which internal customer/person/business record is linked?
- Authorization: may this actor perform this operation under current policy?
- Transaction approval: has this specific operation passed required step-up and maker-checker controls?
- Signing/custody: which key or custodian authorizes the cryptographic movement?

Identity adapters may include existing Bicrypto login, NFID, and Internet Identity. Principal-to-customer linking must be explicit, unique where required, recoverable, and auditable. Never use an identity principal as a substitute for internal account ownership checks.

### 4.4 Domain application layer

The domain modules in Section 5 own business invariants and expose application interfaces. Modules may share approved infrastructure libraries, but must not mutate another module's tables or bypass its application contract.

### 4.5 Financial core

The financial core comprises:
- Ledger and balance projections.
- Asset and liability registry.
- Treasury and safeguarding.
- Reconciliation.
- Payment and settlement orchestration controls.
- Financial event journal and audit evidence.

This layer owns the financial truth and financial state transitions. Other modules submit commands or domain events; they do not directly update balances.

### 4.6 Integration layer

All external systems are accessed through adapters. Adapters normalize provider-specific requests, errors, state transitions, and evidence. Each adapter must support health status, bounded timeouts, idempotency, retry policy, circuit breaking, rate limits, reconciliation exports, and controlled suspension.

### 4.7 Platform layer

- Relational transactional database.
- Redis for cache, rate limiting, ephemeral coordination, and queues only—not as the financial system of record.
- Durable outbox/inbox processing.
- Object storage for documents and evidence with encryption and retention policy.
- Central logs, metrics, traces, security events, and immutable audit archive.
- Managed secrets and key custody; HSM or equivalent where required.
- CI/CD with dependency scanning, SBOM, signed artifacts, reproducible build controls, staged rollout, and rollback.
- Backup, point-in-time recovery, restore testing, and documented RTO/RPO.

## 5. Domain module catalogue and ownership

| Module | Owns | Must not own |
|---|---|---|
| Identity & Access | Login identities, principal links, sessions, roles, authorization policies | Customer balances or ledger postings |
| Customer & Business Profile | Person/business profile, contact and lifecycle state | KYC decisions without compliance workflow |
| KYC/KYB & Compliance | Verification cases, screening decisions, restrictions, review evidence | Custody or settlement balances |
| Accounts | Account lifecycle, account status, account-to-customer relationships | Journal truth |
| Asset Registry | Asset/network identity, decimals, issuer, legal claim, custody and redemption metadata | Proof of reserve without evidence |
| Ledger | Chart of accounts, journals, postings, balance projections, reversals | Provider credentials or order matching |
| Treasury & Safeguarding | Asset locations, reserve classification, exposure limits, safeguarding evidence | Customer identity authentication |
| Deposits & Withdrawals | Instructions, state machines, approvals, provider handoff and completion evidence | Direct balance mutation |
| Internal Transfers | Transfer intent, beneficiary validation, lifecycle and ledger command requests | Direct journal table writes |
| FX & Quotes | Reference feeds, executable quote, spread, expiry, fill and conversion workflow | Claiming indicative rates are executable |
| Payments & Merchant | Payment intent, checkout, refunds, disputes, merchant settlement instructions | Ledger authority |
| Exchange & Trading | Orders, fills, provider selection, market controls, execution lifecycle | Customer ledger authority |
| ICP / Canister Adapter | Canister calls, ICRC interactions, transaction observations, finality evidence | Internal customer liability truth |
| Investment & Funds | Fund lifecycle, subscriptions, redemptions, NAV and investor disclosures | Unapproved custody or guaranteed returns |
| Crowdfunding | Campaign, issuer eligibility, commitments, allocation and escrow workflow | Direct use of operating funds |
| GERAM RWA / Certificates | Issuer, asset evidence, rights, servicing, distributions and certificate lifecycle | Claiming enforceability from NFT issuance alone |
| Cards & Issuing | Card lifecycle, authorization events, clearing files and issuer integration | Card-scheme or issuer authority |
| International Trade | Corridor, counterparty, trade documents, shipment and settlement workflow | Circumvention of sanctions or licensing restrictions |
| Risk & Fraud | Rules, signals, cases, limits, fraud decisions and escalation | Silent journal adjustments |
| Notifications & Support | Message templates, delivery status, support cases and communication preferences | Authorization of financial actions |
| Admin, Audit & Reporting | Privileged workflows, evidence, audit views and reporting | Unlogged privileged changes |
| Partner Management | Partner contracts, capabilities, credentials metadata, health and limits | Uncontrolled provider activation |
| Data & Analytics | Read models, aggregate reporting and analytics | Financial posting authority |

### Module interaction rule

A module exposes:
- Commands for validated requests.
- Queries for owned read models.
- Domain events for completed or materially changed states.
- Versioned contracts and explicit error semantics.

A module may consume another module's published event or query contract. It may not write directly to another module's persistence tables.

## 6. Financial data model — logical entities

The following is a logical model, not a final physical schema. Names are provisional until mapped against the archive and database evidence.

### 6.1 Identity and account

- `Customer`
- `Business`
- `IdentityLink`
- `Account`
- `AccountHolder`
- `AccountStatusHistory`
- `Beneficiary`
- `AuthorizationPolicy`
- `ApprovalRequest`

### 6.2 Ledger and financial events

- `LedgerAccount`
- `JournalEntry`
- `JournalLine`
- `PostingRule`
- `BalanceProjection`
- `IdempotencyRecord`
- `FinancialTransaction`
- `ReversalReference`
- `FeeAssessment`
- `Hold`
- `Reservation`

Minimum journal metadata:
- Unique journal and transaction IDs.
- Asset/currency and precision.
- Balanced debit/credit lines.
- Source module and source reference.
- Effective and booking timestamps.
- Actor, authorizer, approval reference, reason, and correlation ID.
- Idempotency key and request fingerprint.
- Reversal/compensation linkage.
- Immutable audit metadata.

### 6.3 Asset, treasury and reconciliation

- `Asset`
- `AssetNetwork`
- `CustodyLocation`
- `ReserveEvidence`
- `TreasuryPosition`
- `ProviderAccount`
- `ExternalBalanceSnapshot`
- `CustomerLiabilitySnapshot`
- `ReconciliationRun`
- `ReconciliationItem`
- `ReconciliationException`
- `SettlementBatch`

### 6.4 Payments, markets and investment

- `PaymentIntent`
- `DepositInstruction`
- `WithdrawalInstruction`
- `TransferInstruction`
- `Quote`
- `Conversion`
- `Order`
- `Execution`
- `TradeSettlement`
- `Merchant`
- `Refund`
- `Dispute`
- `Campaign`
- `Fund`
- `Subscription`
- `Redemption`
- `RwaAsset`
- `Certificate`
- `Distribution`

### 6.5 Persistence invariants

- Ledger journal lines are append-only. Corrections use compensating entries.
- Unique constraints enforce idempotency and prevent duplicate financial posting.
- Financial amounts use exact decimal or integer minor/base units; never binary floating point.
- Currency, token decimals, and conversion rules are explicit and versioned.
- External references are unique within provider/account scope.
- State transitions are validated and recorded with actor, timestamp, reason, and correlation ID.
- Read models and cached balances are rebuildable from authoritative journal history.
- PII and sensitive documents are segregated, encrypted, access-controlled, and retained only under an approved policy.

## 7. Canonical financial workflows

All workflows use explicit state machines, idempotency, audit, and reconciliation. The following are target patterns; exact legal and provider semantics must be confirmed before implementation.

### 7.1 Deposit

1. Create a deposit intent with unique client idempotency key.
2. Validate customer/account status, asset, limits, and compliance restrictions.
3. Generate provider instruction or controlled deposit address.
4. Receive provider callback or independently poll/observe provider state.
5. Verify signature/authenticity, amount, asset, destination, reference, and finality.
6. Record external observation and risk/compliance result.
7. Submit a ledger posting command using a deterministic posting reference.
8. Post balanced journal lines only when configured credit conditions are satisfied.
9. Update the customer-facing projection and emit a durable completion event.
10. Reconcile provider/Canister evidence to the journal and customer liability.

Duplicate callbacks must be harmless. A callback alone is not proof of settlement unless the provider contract and verification model establish it.

### 7.2 Withdrawal

1. Create a withdrawal request with idempotency key.
2. Validate account status, available balance, limits, destination, asset/network, compliance and risk.
3. Place a ledger-backed hold/reservation; do not debit final settlement prematurely.
4. Apply step-up authentication and maker-checker approval according to risk tier.
5. Submit to the approved provider/custodian/Canister adapter.
6. Track submitted, pending, confirmed, failed, rejected, expired, and uncertain outcomes.
7. On confirmed settlement, post the final balanced journal entries and release/consume the reservation.
8. On failure, release the hold through a controlled compensating workflow.
9. Reconcile external evidence and journal records.
10. Escalate ambiguous or timed-out outcomes; never blindly resubmit a possibly completed withdrawal.

### 7.3 Internal transfer

1. Validate source and destination account ownership/status, asset compatibility, limits, and restrictions.
2. Reserve or atomically post according to the approved internal transfer policy.
3. Create balanced debit/credit postings within one transaction boundary.
4. Emit a durable transfer-completed event.
5. Make the operation idempotent and fully traceable.

### 7.4 FX conversion

Separate four distinct concepts:
- Indicative reference rate.
- Executable quote.
- Customer-accepted fill.
- Final settlement.

A quote records source, timestamp, side, bid/ask, spread, fees, amount, expiry, liquidity reservation, and settlement route. Expired quotes cannot be reused. A reference-rate feed cannot create a fill or imply guaranteed liquidity. CBI ETS ZAR banknote buy and sell values remain distinct and are never silently substituted with remittance or free-market data.

### 7.5 Provider exchange execution

- One selected active Spot provider at a time under the current Bicrypto behavior.
- Each order has a ZARID order ID and separate provider order/execution IDs.
- Track accepted, open, partially filled, filled, cancel-pending, cancelled, rejected, expired, and unknown states.
- Fills and fees are independently verified and mapped to ledger posting commands.
- Reconcile provider balances, fills, fees, open orders, deposits, withdrawals, and pending transfers.
- Provider switching is blocked until liabilities, assets, open orders, pending settlements, and customer entitlements are reconciled and a full settlement plan is approved.

### 7.6 Investment and RWA distribution

- Issuer and product eligibility precede campaign/fund publication.
- Investor suitability, disclosures, jurisdiction, and funding conditions are checked.
- Funds are segregated or escrowed through an approved legal/operational structure.
- Subscription, valuation, NAV, redemption, servicing, and distribution events are recorded.
- GERAM NFT/certificate issuance represents only the rights explicitly documented by the issuer and legal instruments; tokenization alone does not establish title, enforceability, yield, or guaranteed repayment.

## 8. Ledger control specification

The ledger must enforce:

1. Every posted journal balances per asset/currency.
2. Posted journals cannot be edited or deleted.
3. Reversal requires a new compensating journal linked to the original.
4. Posting is idempotent under retries and duplicate callbacks.
5. No negative available balance unless a specifically approved account policy permits it.
6. Holds, reservations, pending settlement, and final settlement are represented distinctly.
7. Customer liabilities are separately classified from company equity and operating funds.
8. Suspense accounts are monitored, aged, owned, and escalated.
9. Manual adjustments require reason, evidence, permission, and maker-checker approval.
10. Reconciliation differences cannot be hidden by direct balance edits.
11. All financial actions have actor, authorization, source, timestamp, and correlation trail.
12. Reports are reproducible from immutable journal entries and versioned posting rules.

A formal chart of accounts, posting matrix, and state transition tables must be approved as a separate P1 design deliverable before implementation.

## 9. Integration contracts and reliability

Every provider adapter must implement a common contract:

- `capabilities()`: supported assets, networks, operations, limits, and geography.
- `health()`: readiness, latency, degraded state, and last successful check.
- `submit(command, idempotencyKey)`: submit a validated external instruction.
- `getStatus(externalReference)`: query authoritative provider state.
- `verifyWebhook(headers, body)`: authenticate callback origin and integrity.
- `normalizeEvent(event)`: map provider events to canonical states.
- `exportReconciliation(window)`: retrieve balances and transaction evidence.
- `suspend(reason)` / `resume(approval)`: controlled adapter state.

Reliability rules:
- Use bounded exponential backoff with jitter only for retry-safe operations.
- Never retry a non-idempotent external instruction without resolving its prior outcome.
- Use transactional outbox for events emitted from database transactions.
- Use inbox deduplication for consumed events.
- Apply circuit breakers and provider-specific rate limits.
- Route dead-letter and uncertain transactions to an owned operations queue.
- Preserve raw provider evidence securely with redaction and retention controls.
- No integration may silently fall back to another provider for financial execution.

## 10. API and event boundaries

Initial internal API families:
- `/identity/*`
- `/customers/*`
- `/accounts/*`
- `/ledger/*` (restricted to approved internal callers)
- `/treasury/*` (restricted operations)
- `/deposits/*`
- `/withdrawals/*`
- `/transfers/*`
- `/quotes/*`
- `/conversions/*`
- `/payments/*`
- `/merchants/*`
- `/orders/*`
- `/assets/*`
- `/icp/*`
- `/investments/*`
- `/crowdfunding/*`
- `/rwa/*`
- `/reconciliation/*`
- `/operations/*`

These are logical API families, not assertions that such routes currently exist. External APIs must be versioned and documented. Internal ledger posting endpoints must never be exposed as generic customer-facing balance mutation APIs.

Canonical event families:
- `AccountOpened`, `AccountRestricted`
- `DepositObserved`, `DepositVerified`, `DepositSettled`
- `WithdrawalRequested`, `WithdrawalApproved`, `WithdrawalSubmitted`, `WithdrawalSettled`, `WithdrawalFailed`
- `TransferInitiated`, `TransferSettled`
- `QuoteIssued`, `QuoteAccepted`, `ConversionSettled`
- `OrderAccepted`, `ExecutionObserved`, `TradeSettled`
- `ReconciliationCompleted`, `ReconciliationExceptionRaised`
- `ProviderSuspended`, `ProviderSwitchApproved`

Events must include schema version, event ID, aggregate ID, occurred-at timestamp, correlation ID, causation ID, producer, and non-sensitive payload. Events are immutable; schema evolution must be backward-compatible or explicitly versioned.

## 11. Security, risk and operational control plane

- Least privilege for users, services, database roles, provider credentials, and deployment identities.
- MFA/step-up for privileged and high-risk customer actions.
- Maker-checker for sensitive operations, provider activation, treasury movement, and manual journal adjustments.
- Segregation of duties between development, deployment, financial operations, and approval.
- Secrets never appear in source, reports, logs, command output, or Git history.
- Encrypt sensitive data in transit and at rest; rotate keys and credentials under controlled procedures.
- Webhook authentication, replay protection, timestamp windows, and idempotency.
- Rate limits, anomaly detection, withdrawal velocity limits, device/session risk, and emergency suspension.
- Immutable audit trail for privileged access, policy changes, financial commands, and provider configuration.
- Vulnerability management, dependency scanning, SBOM, signed build artifacts, and reproducible release provenance.
- Backup encryption, isolated copies, restore testing, RPO/RTO, and disaster-recovery exercises.
- Monitoring for ledger imbalance, unmatched liabilities, stale external snapshots, stuck transactions, queue age, provider exposure, unusual withdrawal patterns, and failed jobs.
- All incidents have severity, owner, timeline, evidence, containment, recovery, and post-incident review.

## 12. Deployment topology and environments

Target environments:
- Local development with synthetic data.
- Shared development/integration.
- Staging with provider sandbox/test Canisters and masked data.
- Production with restricted access, approved secrets, monitoring, backups, and change control.

Initial production topology may retain a modular-monolith deployment with separately managed workers and scheduled jobs. The exact process layout is decided only after current runtime and source provenance are established.

Required separation:
- Web/API process.
- Background worker process(es).
- Scheduler process with singleton/lease protection.
- Database.
- Redis/cache/queue infrastructure.
- Object storage.
- Observability and audit pipeline.
- External adapter network boundaries.

No assumption is made that these components are currently deployed in this topology. The P0 audit is incomplete and is evidence for migration planning, not a constraint on target design.

## 13. Migration strategy

Migration must be incremental, reversible, and evidence-led.

### Phase A — Baseline and mapping
- Map archive paths to domain modules and current API routes.
- Establish exact production source/build provenance.
- Identify all balance mutation paths and existing financial tables.
- Inventory scheduled jobs, queues, callbacks, and external providers.
- Establish backup and restore evidence.
- No writes or production changes.

### Phase B — Domain contracts and ledger design
- Approve account classes, chart of accounts, posting matrix, state machines, and reconciliation policy.
- Map current balances and transaction histories to target ledger concepts.
- Define coexistence and cutover strategy, including treatment of pending transactions.
- Create migration test fixtures from sanitized/synthetic data.

### Phase C — Non-production foundation
- Implement ledger and account lifecycle in an isolated non-production environment.
- Add idempotency, outbox/inbox, audit, and reconciliation.
- Run property-based, concurrency, duplicate-event, failure-injection, and recovery tests.
- Validate imports and balance proofs against a frozen test snapshot.

### Phase D — Controlled pilot
- Require explicit approvals, legal/partner readiness, security review, independent reconciliation, support readiness, and tested rollback.
- Start with a narrowly scoped non-production or limited pilot only when separately authorized.
- Maintain parallel observation/reconciliation before any authoritative cutover.
- No dual-write to two financial authorities without a formally proven consistency design.

### Phase E — Domain expansion
- Add FX, payments, exchange, merchant, investment, RWA, cards, and international workflows only after their dependencies and individual legal/partner gates pass.

Cutover must include a defined freeze window, transaction drain, pending-state resolution, snapshot, independent balance proof, rollback threshold, and named approvers.

## 14. Quality attributes and acceptance gates

| Attribute | Required evidence |
|---|---|
| Financial integrity | Balanced journals, immutable posting, idempotency, replay and reconciliation tests |
| Security | Threat model, authorization matrix, penetration/security tests, secret scanning |
| Reliability | Failure injection, retry safety, circuit breaker, queue recovery, provider outage tests |
| Performance | Defined workload model, latency/error SLOs, load and soak tests |
| Recoverability | Verified backups, restore test, RPO/RTO evidence, rollback drill |
| Auditability | End-to-end correlation, immutable audit, reproducible statements |
| Usability | Accessible responsive flows, clear pending/available/settled states |
| Compliance | Jurisdiction/product assessment, KYC/KYB, sanctions, privacy and retention controls |
| Operability | Dashboards, alerts, runbooks, incident ownership and reconciliation exception queues |
| Maintainability | Domain ownership, typed contracts, test coverage, dependency and build provenance |

No numeric SLO is invented here. Availability, latency, recovery, and throughput targets must be agreed from business risk and expected load before release.

## 15. Architecture decisions still requiring separate approval

- Physical database schema and chart of accounts.
- Exact Bicrypto modules to retain, replace, or isolate after source-level mapping.
- Production process topology and deployment platform.
- Mainnet Canister deployment, migration, controller, mint/burn, or upgrade operations.
- Active Spot provider and any provider switch.
- EcoSystem Core adoption.
- Banking, payment, custody, card, insurance, and trade-finance partners.
- Product legal claims, redemption promises, reserve structure, and jurisdiction eligibility.
- Production cutover, customer migration, and any live financial transaction.

## 16. Immediate design work packages

| ID | Deliverable | Output |
|---|---|---|
| TZA-001 | Domain and module map | Module dependency matrix, owner, data ownership, archive mapping |
| TZA-002 | Ledger specification | Chart of accounts, journal schema, posting matrix, balance-state model |
| TZA-003 | Financial state machines | Deposit, withdrawal, transfer, FX, trade and refund transitions |
| TZA-004 | Asset/treasury/reconciliation model | Asset registry, custody model, reserve evidence and reconciliation design |
| TZA-005 | Identity and authorization model | Principal linking, policy matrix, step-up and maker-checker |
| TZA-006 | API/event contracts | Versioned commands, queries, events, idempotency and error envelope |
| TZA-007 | ICP/ICRC adapter specification | Canister contracts, verification/finality, cycles, recovery and test plan |
| TZA-008 | Deployment and migration blueprint | Environments, process topology, cutover, rollback and observability |
| TZA-009 | Security and threat model | Trust boundaries, abuse cases, controls, incident and key management |
| TZA-010 | Architecture acceptance pack | Traceability matrix, quality gates, tests and sign-off record |

### Immediate next deliverable

Start with **TZA-001 and TZA-002 together**: map the actual archive's existing modules and data model to the target domains, then define the ledger contract and chart-of-accounts proposal. Do not invent physical file paths, tables, or live capabilities before evidence mapping. This work can proceed as documentation and design; implementation remains separately gated.

## 17. Change control

- This document is subordinate to `architecture-final.md` and must not weaken its binding constraints.
- Record material changes in `decision-log.md` with a dated decision and rationale.
- Record each repository documentation action in `activity-log.md`.
- Update `implementation-backlog.md` only when task scope, dependency, priority, evidence, or status materially changes.
- A documentation commit is not an implementation milestone.
- No production change, customer-asset operation, provider activation, mainnet action, or financial transaction is authorized by this document.


## 18. Market growth, commercial operations and developer ecosystem

The target architecture includes a dedicated commercial-growth and ecosystem capability layer. It is not an external afterthought. The detailed domain boundaries, workflows, roles, data entities, APIs, KPIs, legal controls and design work packages are specified in [market-growth-and-developer-ecosystem-architecture.md](market-growth-and-developer-ecosystem-architecture.md).

The logical module catalogue is extended by Market Intelligence & Strategy; Brand, Content & Communications; Campaign & Growth Operations; CRM & Lead Management; Sales & Deal Management; Channel, Agency & Partner Management; Referral & Commission Administration (with MLM disabled pending jurisdiction-specific legal review and separate approval); Customer Onboarding & Success; Developer Relations & Ecosystem (portal, sandbox, SDKs, API catalog, webhooks and certification); Product/Integration Marketplace; Ecosystem Grants; and Growth Analytics & Attribution.

These domains may initially reside in the modular monolith. They must use shared identity, compliance, payment, ledger, notification and analytics contracts; they cannot create independent customer balances or bypass financial controls. Commercial agents and developers receive no custody, signing, treasury or ledger-write authority. The architecture distinguishes verified ZAR utility and settled economic activity from registrations, referral counts, speculative token transfers or vanity metrics.


## 19. Mobile application boundary and release acceptance

The Flutter mobile artifact is assessed separately in [mobile-application-assessment.md](mobile-application-assessment.md). It is a client application within the ZARID system boundary, not an independent financial authority.

The client may present account and transaction state and submit authenticated commands, but it must not determine authoritative balances, authorize withdrawals, post ledger entries, custody private keys on behalf of the platform, or treat a displayed token denomination as proof of backing or redeemability. All financial state transitions must be validated and recorded by approved backend/domain services and the authoritative ledger.

Mobile release acceptance is gated by environment-specific API configuration, Android/iOS release packaging and signing, authentication/session lifecycle, exact API contract mapping, secure logging, financial-flow idempotency and authorization, test evidence, and release provenance. The current mobile archive has static-review release blockers recorded in the assessment; therefore it is not approved as a Production release baseline. This assessment does not authorize implementation, signing, deployment, app-store submission, canister operations or any Production action.

## 20. Unified web, Android and iOS product architecture

ZARID is one product delivered through the `zarid.ir` web client and Android/iOS applications. All clients share the backend domain authority, identity/customer model, versioned API contracts, financial state machines, authoritative ledger, server-owned capability policy, product terminology and coordinated release governance. Platform-specific presentation and device integrations may differ; business rules and financial authority must not be duplicated in clients.

The detailed binding target, topology, API contract governance, identity/session policy, environment configuration, financial/realtime consistency, shared experience system, release gates and cross-client acceptance matrix are specified in [unified-web-mobile-architecture.md](unified-web-mobile-architecture.md).

Key constraints:
- Retain the approved Modular Monolith as the backend target; do not introduce a separate mobile backend or microservices without evidence and a separately approved decision.
- Establish a verified OpenAPI contract from actual backend handlers and schemas. Generate Dart and TypeScript clients from the same contract; maintain compatibility adapters for legacy paths rather than assuming or mass-renaming routes.
- One user identity with individually revocable browser/device sessions. Mobile credentials use platform secure storage; refresh credentials must be server-issued and never placeholders.
- Balances, fees, limits, authorization, settlement and transaction states are server/ledger authoritative. WebSocket messages are updates, not the source of truth.
- Use environment-specific configuration, server-published capability policy, shared design/language standards and coordinated CI/release gates.
- The current mobile archive's static release blockers and the pending iOS-specific inspection remain documented in the mobile assessment. No Production release is approved.

This section and its detailed specification authorize architecture/design and backlog planning only. Source implementation, API migration, signing, deployment, app-store submission, financial operations and mainnet actions require their respective evidence and explicit approvals.
