# GERAM Integrated Ecosystem Architecture v3.0.0

**Status:** Target architecture baseline for implementation planning and controlled adoption  
**Date:** 2026-11-28  
**Platform direction:** ICP-first  
**Scope:** GERAM and its integrated ecosystem

## Documents

| ID | Document | Primary concern |
|---|---|---|
| 00 | [Ecosystem Master Operating Architecture](00-ECOSYSTEM-MASTER-OPERATING-ARCHITECTURE.md) | Vision, operating model, capability domains and end-to-end lifecycle |
| 01 | [Domain Boundaries and Sources of Truth](01-DOMAIN-BOUNDARIES-AND-SOURCES-OF-TRUTH.md) | Authority, ownership, non-duplication and service boundaries |
| 02 | [ICP Reference Technical Architecture](02-ICP-REFERENCE-TECHNICAL-ARCHITECTURE.md) | Canisters, persistence, ledgers, storage, events, upgrades and security |
| 03 | [Cross-Ecosystem Integration Contracts](03-CROSS-ECOSYSTEM-INTEGRATION-CONTRACTS.md) | Candid/API contracts, adapters, events, errors, retries and idempotency |
| 04 | [Trust, Evidence and Data Governance](04-TRUST-EVIDENCE-AND-DATA-GOVERNANCE.md) | Evidence chain, verification, privacy, certificates and auditability |

## Executive architecture statement

GERAM is the canonical asset and economic-record domain. It connects verified real-world assets and projects to specialized institutional guarantee, financial, identity, wallet, token, settlement, market and analytics services. Each domain remains independently authoritative for the state it owns.

The ecosystem is ICP-first, but it is not a single-ledger system. GERAM Core does not become the ZAR ledger, NFT ownership ledger, NFID identity provider, HamiFund financial ledger, FlowChain settlement engine, bank, official registry or guarantor.

## Related domain specifications

- [Guarantee](../../guarantee/COOPERATIVE-GUARANTEE-OPERATING-MODEL.md)
- [HamiFund finance](../../finance/HAMIFUND-GERAM-ASSET-FINANCE-MODEL.md)
- [NFID.ONE and ZARID](../../identity/NFID-ONE-ZARID-IDENTITY-AND-EXPERIENCE.md)
- [ZAR and FlowChain](../../settlement/ZAR-FLOWCHAIN-SETTLEMENT-AND-TRANSACTION-BOUNDARIES.md)
- [RWA and tokenization](../../assets/RWA-CERTIFICATE-NFT-AND-TOKENIZATION-POLICY.md)
- [Energy MRV](../../energy/ENERGY-MRV-AND-SUSTAINABILITY-FRAMEWORK.md)
- [AI and risk](../../intelligence/AI-VALUATION-RISK-AND-DECISION-GOVERNANCE.md)
- [Security and compliance](../../security/SECURITY-PRIVACY-AND-REGULATORY-READINESS.md)
- [Institutional governance](../../governance/INSTITUTIONAL-GOVERNANCE-AND-DECISION-RIGHTS.md)
- [Implementation roadmap](../../implementation/ROADMAP-RELEASE-GATES-AND-ACCEPTANCE.md)
- [Repository status](../../implementation/REPOSITORY-AND-INTEGRATION-STATUS.md)

This version documents the proposed integrated target state. It supersedes v2.1.0 only after the project's architecture authority formally approves it. Until then, existing frozen implementation baselines and production constraints remain in force. This documentation does not authorize code migration, data migration, deployment, token issuance, guarantee issuance or financial activity.
