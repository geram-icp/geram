# ZARID Final Target Architecture v1.1
**Date:** 2026-12-12  
**Status:** Approved design baseline for engineering; implementation and release acceptance remain evidence-gated.  
**Scope:** Web, Android, iOS, backend, financial core, ZAR/ICP, commercial modules, operations and release governance.

## 1. Architecture decisions

1. **Modular Monolith first.** Retain a well-bounded modular monolith. Do not introduce microservices as part of the one-week release effort.
2. **Preserve compatible Bicrypto Core.** Reuse existing licensed Core components only where source provenance, security, behavior and compatibility are established. Keep ZARID domain logic in explicit modules.
3. **Server-authoritative system.** Backend owns identity, authorization, financial state machines, balances, pricing decisions, order state, fees and entitlements. Clients never create financial truth or synthetic success.
4. **One financial authority.** A double-entry journal is the target authority for posted financial facts. Wallet balances are projections/snapshots reconciled to the ledger, not independent sources of truth.
5. **Explicit asset and liability separation.** Separate customer liabilities, safeguarded assets, operational treasury, provider positions, receivables, blockchain assets, pending/unknown operations and investment client money.
6. **Shared contracts.** Web, Android and iOS consume versioned API contracts with consistent request/response semantics, error models, authorization and operation identifiers.
7. **Adapters at boundaries.** Payment gateways, banks, Spot providers, ICP canisters and external services are integrated through explicit adapters with provider-specific verification and reconciliation.
8. **Evidence before release.** Every critical change requires source path, rationale, test evidence, artifact identity and unresolved-risk disclosure.
9. **No production activity by implication.** Server upload, deployment, restart, migration, provider transaction, Mainnet action and app-store submission require separate explicit authorization.

## 2. Logical module map

| Domain | Responsibilities | Authoritative owner |
|---|---|---|
| Identity & Access | users, sessions, MFA, roles, permissions, device/session risk | Identity module/backend |
| Wallet & Accounts | asset accounts, available/reserved/frozen projections, history | Financial Core |
| Financial Ledger | journals, entries, reversals, operation idempotency | Ledger |
| Payments & Banking | deposits, withdrawals, transfers, gateway/bank adapters | Payments |
| Treasury & Reconciliation | safeguarded assets, provider positions, settlement, breaks | Treasury |
| Spot Exchange | orders, fills, fees, reservations, cancellations | Exchange + Ledger |
| ZAR Ecosystem | ZAR asset registry, wallets, transfers, settlement and product rules | ZAR domain + Ledger |
| ICP & Blockchain | canister adapters, chain evidence, signing boundary, confirmations | ICP adapter |
| Crowdfunding & Funds | offerings, subscriptions, allocations, distributions, redemptions | Investment domain |
| GERAM & RWA | asset evidence, tokenization records, rights and distributions | GERAM domain |
| Marketing | campaigns, channels, attribution, budget and spend | Marketing |
| Sales & CRM | leads, opportunities, quotes, contracts, orders, fulfillment | Sales |
| MLM & Network | network graph, eligibility, compensation rules, commission cases | MLM |
| Tools & Product Development | catalog, versions, licenses, subscriptions, usage and entitlements | Product domain |
| Fees, Rewards & Incentives | fee schedules, rewards, accruals and approval policies | Commercial rules; Ledger posts |
| Risk, Compliance & Fraud | screening, limits, cases, monitoring, controls | Risk/Compliance |
| Notifications & Communications | templates, delivery, preferences and audit | Communications |
| Admin, Operations & Support | operational workflows, support cases and controlled administration | Operations |
| BI & Analytics | governed read models, metrics and reporting | Analytics |
| Platform & Integration | API gateway, events, outbox/inbox, queues, observability and deployment config | Platform |

## 3. Financial architecture

### 3.1 Ledger
- Use immutable posted journals with balanced debit/credit entries per asset/currency.
- Use integer minor units or exact decimal arithmetic; never binary floating point for money.
- Enforce a unique, durable operation/idempotency record at the database boundary.
- Post the financial journal and transition the associated operation atomically where the datastore permits.
- Correct posted facts with linked reversal/adjustment journals; never delete or rewrite posted history.
- Record actor, source module, operation ID, correlation ID, timestamps, asset, amount, fee, exchange-rate evidence and external references.

### 3.2 Wallet
- Distinguish total ledger balance, available, reserved, pending incoming, pending outgoing and frozen amounts.
- Reserve before external order/payment submission where applicable.
- Prevent concurrent overspending using database-level concurrency controls.
- Treat caches and snapshots as rebuildable projections.
- Do not allow direct balance mutation from gateway, MLM, admin UI or client code.

### 3.3 Asset and liability separation
Maintain distinct accounts and reconciliation for:
- customer wallet liabilities;
- safeguarded/customer assets;
- operational treasury;
- bank cash;
- payment-provider receivables and balances;
- Spot provider assets and open-order exposure;
- blockchain/on-chain assets;
- unsettled receipts and withdrawals;
- investment/client-money liabilities where applicable.

A token balance, reserve claim, displayed exchange rate or canister supply does not by itself prove backing, liquidity, redemption or settlement capability.

### 3.4 Payment lifecycle
Deposit and withdrawal workflows must support CREATED, PENDING, RESERVED, PROCESSING, CONFIRMED, POSTED, FAILED, REJECTED, UNKNOWN, RECONCILIATION_REQUIRED, REVERSED and CANCELLED as appropriate. Verify provider signatures using raw request evidence and provider-specific official rules; validate transaction ID, amount, currency, merchant/account, status and replay protection. Never credit based solely on a caller-supplied status.

For UNKNOWN outcomes, query provider evidence and reconcile before retry, refund or releasing funds. Do not infer non-execution from timeout or generic provider error.

### 3.5 Spot lifecycle
Persist a durable local order and reserve funds before provider submission. Persist provider correlation identifiers. Account for actual fills, partial fills, exact fees, cancellation races, unfilled release and unknown outcomes. Never equate requested amount with filled amount. Only one active Spot provider may be configured at a time where the existing Core imposes that constraint. Provider switching requires a full liability/asset/order/fill/fee/deposit/withdrawal reconciliation, settlement plan, eligibility review and explicit approval. XT remains an independent provider, not part of ICP infrastructure or ZAR treasury.

## 4. ZAR and ICP boundaries
- Maintain explicit ZAR asset metadata, precision, network, contract/canister identity and transaction evidence.
- Keep customer ZAR liabilities, treasury ZAR, provider positions and on-chain balances distinct and reconcilable.
- Treat ICP as blockchain infrastructure and adapter boundary; Internet Identity/NFID is identity, not custody or financial signing authority.
- Separate mint/burn, transfer, custody, settlement, redemption and valuation permissions.
- Mainnet deployment authorization remains false unless separately and explicitly approved.
- No ZAR valuation, backing or redemption promise without independently evidenced assets, liquidity, legal rights and settlement process.

## 5. Commercial architecture
- Marketing owns campaign planning, budgets, channels and attribution; attribution alone does not create commission entitlement.
- Sales owns CRM lifecycle, quote, contract, order, payment association and fulfillment.
- MLM owns network structure, eligibility and calculation proposals. It cannot credit wallets or post journals directly.
- MLM rewards must be tied to eligible genuine product/service sales, subject to refund/chargeback windows and legal review. No compensation solely for recruitment or entry fees.
- Tools own product catalog, versions, licenses, subscriptions, usage and entitlements.
- Crowdfunding, investment funds and GERAM/RWA are segregated from ordinary sales and operating revenue, with offering, eligibility, custody, valuation, disclosure and distribution controls.

## 6. Data and integration
- Each domain owns its write model and publishes versioned contracts/events.
- Use transactional outbox/inbox, deduplication, bounded retries, dead-letter handling and correlation IDs.
- Redis is a cache/session/ephemeral coordination layer, not a financial source of truth.
- Analytics consumes governed read models and cannot write financial state.
- Store raw webhook evidence securely with retention and access controls.
- Audit sensitive admin, treasury, financial and permission changes.

## 7. Security and governance
- Deny-by-default authorization for HTTP, WebSocket and background jobs.
- Never trust user IDs, roles, amounts, asset codes, fee values or transaction statuses supplied by clients without server-side verification.
- Enforce MFA/step-up approval for sensitive actions and separation of duties.
- Apply rate limits, replay protection, idempotency, secrets management, least privilege and security logging.
- Scan dependencies, licenses, secrets and build artifacts; pin toolchains and preserve lockfiles.
- Do not mix major vendor architectures (e.g. a Rust rewrite) into the current Node runtime without a separately approved migration plan and matching source/license/build provenance.

## 8. Client architecture
- Web, Android and iOS are presentation and interaction clients; they do not own balances or transaction truth.
- All clients use the same documented API semantics and operation state model.
- No synthetic order IDs, fake pending states, optimistic financial success or private unauthenticated WebSocket subscriptions.
- Polling or authenticated realtime is selected based on backend authorization and operational reliability.
- Release signing identities, bundle IDs, entitlements, manifests and build provenance are mandatory acceptance evidence.

## 9. Release gates
G0 Stage 0 evidence and canonical archive verification; G1 backend source/build provenance; G2 architecture and contract approval; G3 P0/P1 implementation; G4 dependency/supply-chain readiness; G5 automated and integration tests; G6 reproducible Web/Android/iOS release builds and signing; G7 independent review and owner approval; G8 separate deployment authorization.

**Current baseline status:** architecture is a target design. Existing GitHub evidence states source provenance and raw archive access remain unresolved, critical financial/security findings remain open, full builds/tests are outstanding, and deployment is not authorized. This document does not assert implementation compliance or production readiness.
