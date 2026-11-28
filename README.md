# GERAM Ecosystem

**Global Economic Real Asset Mechanism**  
**Enterprise Architecture and Operating Blueprint — 28 November 2026**

GERAM is an ICP-first, institutionally governed infrastructure for registering, verifying, representing, monitoring and enabling the responsible economic use of real-world assets, projects, contractual rights and measurable economic outcomes.

GERAM connects real economic activity to trusted digital records and specialized services for evidence, verification, valuation, risk, guarantees, finance, digital identity, tokenization, settlement, reconciliation and audit. It is an ecosystem of independent domains with explicit authority boundaries—not a single application that attempts to own every asset, identity, wallet, financial position and ledger.

> **One canonical GERAM asset record. Specialized services retain their own authority. Every important action is evidence-based, permissioned, versioned and auditable.**

## What GERAM does

GERAM provides the canonical asset and economic-record layer for eligible real-world assets and projects. It maintains stable asset identity, structured evidence references, verification records, rights references, valuation history, certificates, eligibility information, lifecycle facts and traceable links to specialized services.

It does not by itself create legal title, a guarantee, liquidity, a regulated financial product, an official registry entry or a right to redeem a token. Those effects require an appropriate legal basis, authorized institutions, enforceable contracts and applicable regulatory permissions.

## Integrated ecosystem

| Domain | Primary responsibility | Authority boundary |
|---|---|---|
| **GERAM Core** | Asset/project records, GERAM-ID, evidence references, verification, valuation references, certificates, rights references and asset lifecycle facts | Canonical for GERAM records; not the legal registry or financial ledger |
| **Cooperative guarantee operator / ICPCooperative domain** | Institutional guarantee assessment, capacity policy, approval, issuance, claims and recovery | The authorized institution and executed guarantee contract—not GERAM software—create the guarantee commitment |
| **HamiFund** | Funds, financial products, positions, credit, financing, lending workflows, exposure, financial risk and accounting records | Canonical for HamiFund products, positions and financial records |
| **ZAR** | ICP digital-token ledger and supported token operations | The authoritative ZAR ledger owns balances and token transactions |
| **NFID.ONE** | Identity, authentication, account context, wallet/signing integration and user security | Identity provider and approved records own identity/authentication facts |
| **ZARID** | Unified user-facing gateway, ecosystem navigation, service orchestration and portfolio presentation | Experience layer only; not a parallel identity, asset, fund or token ledger |
| **FlowChain** | FLOW ecosystem infrastructure and approved exchange, clearing, settlement or liquidity-routing functions | FlowChain/FLOW and designated settlement systems own their respective transaction states |
| **ICP** | Canisters, replicated execution, persistent state, certified data, inter-canister communication and token standards | Protocol and canister execution layer; not a source of real-world legal truth |
| **External institutions** | Official registries, banks, custodians, payment systems, independent experts and regulated providers | Remain authoritative for records and obligations within their remit |

Each project keeps its own repository, release lifecycle, security boundary and data authority. Integration is performed through explicit, versioned and tested contracts.

## Operating model

Real-world asset or project → evidence → authorized verification → GERAM record → rights and valuation references → risk and eligibility → guarantee assessment where applicable → financial structuring → optional digital representation → authorized execution → monitoring → settlement → reconciliation → audit.

This is a business-process model, not a single global state machine. Domain records retain their own state transitions and approvals.

## Core non-negotiable rules

- **Digital representation is not the underlying asset.**
- **NFT ownership is not automatically legal ownership or ownership of an economic right.**
- **Guarantee is not collateral; collateral is not liquidity; liquidity is not a guarantee.**
- **A valuation is time-bound, methodology-bound and versioned.**
- **Expected benefit is not measured benefit; measured benefit is not verified benefit; verified benefit is not realized cash.**
- **GERAM does not copy external balances or financial ledgers into its canonical asset registry.**
- **HamiFund owns its financial positions; token ledgers own token balances; NFID.ONE owns its identity/authentication domain; FlowChain owns its designated settlement domain.**
- **AI analysis is advisory unless a separately approved, bounded automation policy explicitly authorizes a defined action.**
- **No product is offered and no guarantee is represented as issued unless legal, institutional, contractual and regulatory requirements are met.**
- **No secret keys, seed phrases, credentials, access tokens or sensitive personal data belong in Git.**

## Documentation map

### Architecture
- [Architecture documentation index](docs/architecture/README.md)
- [Architecture v3.0.0 — integrated operating blueprint](docs/architecture/v3.0.0/README.md)
- [Master operating architecture](docs/architecture/v3.0.0/00-ECOSYSTEM-MASTER-OPERATING-ARCHITECTURE.md)
- [Domain boundaries and sources of truth](docs/architecture/v3.0.0/01-DOMAIN-BOUNDARIES-AND-SOURCES-OF-TRUTH.md)
- [ICP technical architecture](docs/architecture/v3.0.0/02-ICP-REFERENCE-TECHNICAL-ARCHITECTURE.md)
- [Cross-ecosystem integration contracts](docs/architecture/v3.0.0/03-CROSS-ECOSYSTEM-INTEGRATION-CONTRACTS.md)
- [Trust, evidence and data governance](docs/architecture/v3.0.0/04-TRUST-EVIDENCE-AND-DATA-GOVERNANCE.md)

### Operating domains
- [Guarantee operating model](docs/guarantee/COOPERATIVE-GUARANTEE-OPERATING-MODEL.md)
- [HamiFund and asset-finance integration](docs/finance/HAMIFUND-GERAM-ASSET-FINANCE-MODEL.md)
- [NFID.ONE and ZARID identity and experience model](docs/identity/NFID-ONE-ZARID-IDENTITY-AND-EXPERIENCE.md)
- [ZAR and FlowChain settlement model](docs/settlement/ZAR-FLOWCHAIN-SETTLEMENT-AND-TRANSACTION-BOUNDARIES.md)
- [RWA, certificate and NFT policy](docs/assets/RWA-CERTIFICATE-NFT-AND-TOKENIZATION-POLICY.md)
- [Energy MRV framework](docs/energy/ENERGY-MRV-AND-SUSTAINABILITY-FRAMEWORK.md)
- [AI, valuation and risk governance](docs/intelligence/AI-VALUATION-RISK-AND-DECISION-GOVERNANCE.md)
- [Security, privacy and regulatory readiness](docs/security/SECURITY-PRIVACY-AND-REGULATORY-READINESS.md)
- [Institutional governance and decision rights](docs/governance/INSTITUTIONAL-GOVERNANCE-AND-DECISION-RIGHTS.md)

### Delivery and evidence
- [Implementation roadmap and acceptance gates](docs/implementation/ROADMAP-RELEASE-GATES-AND-ACCEPTANCE.md)
- [Repository implementation-status register](docs/implementation/REPOSITORY-AND-INTEGRATION-STATUS.md)
- [Documentation baseline release notes](docs/releases/2026-11-28-ENTERPRISE-ARCHITECTURE-DOCUMENTATION-BASELINE.md)
- [Archived README before this baseline](docs/history/README-PRE-2026-11-28.md)

## Repository reality and status language

This repository contains an existing Motoko backend, a Candid interface, ICRC-7-related code, a React/Vite frontend workspace, architecture documents and historical implementation baselines. It also contains snapshots, backup files and legacy workspaces that must be reviewed carefully before cleanup or source migration.

This documentation does not claim every target integration is implemented or deployed. End-to-end production integration with ZAR, ZARID, NFID.ONE and FlowChain must be evidenced by the corresponding repository, versioned interface, test results, deployment identifiers and operational acceptance records.

Use these status labels consistently: **Repository-observed**, **Baseline-recorded**, **Implemented, test-evidenced**, **Integrated, test-evidenced**, **Deployed, verified**, **Target / planned** and **Blocked / pending specification**.

## Development and change control

1. Read the architecture baseline and relevant domain contract before changing code.
2. Identify the authoritative domain and source of truth for every field being changed.
3. Preserve historical snapshots and baselines unless a separately reviewed archival change is approved.
4. Define API/Candid changes, compatibility, idempotency, retries, error behavior and audit evidence before implementation.
5. Test upgrade compatibility and persistent-state behavior before deployment.
6. Do not deploy to Mainnet, mint, burn, transfer, issue a guarantee, allocate capital or mutate production ledgers without required release and institutional authorization.
7. Record commit, toolchain, build hash, tests, deployment evidence, recovery plan and release decision.

## Current documentation baseline

- Architecture documentation version: **3.0.0**
- Documentation baseline date: **2026-11-28**
- Scope: integrated ecosystem operating model, domain boundaries, ICP reference architecture, integration contracts, governance and delivery gates
- Code deployment status: **not changed by this documentation baseline**
