# GERAM Ecosystem — Master Operating Architecture

**Architecture:** 3.0.0  
**Status:** Target operating architecture  
**Date:** 2026-11-28

## 1. Executive definition

GERAM (Global Economic Real Asset Mechanism) is an ICP-first, institutionally governed infrastructure for registering, documenting, verifying, valuing, representing and monitoring eligible real-world assets, projects, contractual rights and measurable economic outcomes. It provides the trusted asset record and connects that record to authorized guarantee, finance, identity, wallet, token, settlement and market services.

GERAM is not merely an NFT collection, token issuer, wallet, marketplace, fund, bank, guarantor, exchange or general-purpose workflow engine. Its purpose is to close the operational gap between real economic activity and controlled digital records while preserving legal, institutional and financial authority boundaries.

## 2. Mission and outcomes

The ecosystem is intended to make it possible to identify an asset or project through a persistent GERAM-ID; connect the record to a documented legal or contractual basis; collect, version, protect and reference evidence; record who verified what, when, under which authority and using which evidence; preserve time-bound valuation and technical/MRV records; distinguish legal title, economic rights, NFT ownership, collateral and financial positions; evaluate eligibility and risk with explainable decision support; route eligible cases to an authorized guarantee institution and specialized financing providers; create a certificate or token representation only when rights, authorization and applicable requirements are established; monitor obligations and outcomes; coordinate transactions through the system that owns the relevant settlement state; and reconcile records for audit.

## 3. Institutional operating model

The Cooperative Investment Guarantee Services Organization is the intended institutional operator and coordinating body for the guarantee and investment-protection workflow, within its actual legal powers, contractual mandates, approved policies, available capacity and applicable regulations.

The organization may operate or commission the guarantee service domain historically referred to in project material as **ICPCooperative**. That label identifies an architectural service boundary; it does not itself establish legal status, licensing or guarantee authority.

The institutional operator is responsible for policy ownership, underwriting governance, approval authority, capacity management, contract execution, claims and recovery processes as legally applicable. GERAM provides records, evidence references, workflow support and auditability. Software does not become the guarantor.

Independent experts, valuers, auditors, verification providers, funds, investors, financial institutions, asset owners and project sponsors participate under scoped contracts and role-based access.

## 4. Ecosystem capability domains

### GERAM Core — canonical asset and economic record
GERAM Core owns GERAM-ID and GERAM-side records for projects, assets, contracts, evidence references, verification, valuation references, certificates, recorded economic rights, collateral references and asset lifecycle facts. It preserves provenance and typed references to external systems. It does not own external legal title, external identity, external token balances, HamiFund positions, FlowChain settlement state, bank balances or official registry records.

### Cooperative guarantee service — institutional protection
The guarantee service manages case intake, eligibility, underwriting, capacity, decision workflow, issued commitment references, monitoring, claims, recovery and closure. The legal commitment is made by the authorized institution under an executed contract. The service must be separately accountable and auditable.

### HamiFund — financial utilization
HamiFund owns its financial products, funds, positions, exposures, credit and financing operations, repayment/collection records, financial risk and accounting domain. It consumes eligible GERAM references but does not become the asset registry or legal title authority.

### ZAR — token ledger
ZAR is a separate ICP token and ledger domain. Its supported ledger implementation is the source of truth for ZAR balances and ledger transactions. GERAM, HamiFund and ZARID must use the authoritative ledger interface and must not create shadow balances. The ZAR repository's own status and release evidence govern whether the token is in design, rebuild, test or production. A documented token target is not proof of a live ledger, fiat redemption, peg, reserve, exchange listing or liquidity.

### NFID.ONE — identity and signer services
NFID.ONE is the target identity and account-access provider for authentication, identity context, wallet/signing integration and user security, subject to the supported provider contract and product capabilities. Identity/authentication is distinct from institutional KYC/KYB decisions, legal capacity, authorization to act for an entity and asset ownership.

### ZARID — experience gateway
ZARID is the unified user-facing gateway for access to GERAM, ZAR, HamiFund and approved ecosystem services. It provides navigation, account context, service orchestration, portfolio presentation, notifications and a consistent interface. It is not a master ledger, identity authority, custodian or source of truth for financial positions.

### FlowChain — financial connectivity and settlement
FlowChain provides its designated blockchain/financial infrastructure, FLOW asset connectivity, and approved exchange, clearing, settlement or liquidity-routing services. GERAM provides asset and transfer-eligibility references; HamiFund provides financial instructions within its domain. FlowChain and the relevant external ledger/settlement provider own the transaction state they execute.

### ICP — execution and trust infrastructure
ICP provides canister execution, replicated update processing, inter-canister communication, persistent state facilities, certified data, HTTP capabilities and supported token standards. ICP is the primary technical foundation, not the legal source of real-world facts.

### External institutions and standards
Banks, custodians, registries, courts, ministries, valuers, auditors, payment providers and other institutions remain authoritative for the records and obligations within their remit. Financial messaging standards such as ISO 20022 can structure messages between participants; they do not create a payment rail, license or legal settlement by themselves.

## 5. Canonical operating chain

~~~text
Real-world asset / project / contract
  -> Intake and applicant identity context
  -> Legal and contractual basis
  -> Evidence collection and provenance
  -> Authorized verification and attestation
  -> Canonical GERAM record and GERAM-ID
  -> Versioned valuation and risk references
  -> Eligibility and policy assessment
  -> Guarantee case (where requested and permitted)
  -> Financial product assessment (where requested and permitted)
  -> Optional certificate / RWA-NFT / token representation
  -> Authorized execution by the relevant domain
  -> Monitoring, measurement and obligation tracking
  -> Settlement by the authoritative settlement system
  -> Reconciliation and accounting by responsible domains
  -> Audit, reporting, renewal, release or closure
~~~

This is an orchestration model. It must not be implemented as a single global lifecycle state machine. Each domain owns its own states and transition rules.

## 6. Asset classes and sector coverage

The data model should support extensible classification, including energy, housing, real estate interests, production, equipment, logistics, tourism, infrastructure, technology, receivables, project rights, institutional assets, resource-based assets and other eligible economic resources.

A class is a taxonomy, not an eligibility decision. Each asset class requires a documented evidence standard, legal review, valuation methodology, risk policy and permitted representation/financing rules.

## 7. Core records and identifiers

The conceptual model includes GERAM-ID, Project ID, Asset ID, Contract ID, Evidence ID, Verification ID, Valuation ID, Certificate ID, EconomicRight ID, Collateral ID, Guarantee ID, HamiFund Product/Position IDs, Token/NFT ID and authoritative Transaction/Settlement IDs.

A change in token, wallet, beneficiary, valuation or financial exposure must not silently change GERAM-ID.

## 8. Valuation, rights and representation controls

Valuations are versioned and never silently overwritten. Every valuation records the subject, date, method, unit/currency, source data, responsible expert, limitations, status and supporting evidence reference.

Legal ownership, recorded economic right, NFT ownership, collateral, guarantee, financial position and settlement are separate concepts. A token or certificate represents only rights expressly defined in the relevant legal/contractual basis.

Tokenization is an optional representation path. It is not a prerequisite for registering an asset, assessing a project, requesting a guarantee or obtaining finance.

## 9. Guarantee and finance are distinct decisions

A project may be technically verified but not guarantee-eligible. It may be guarantee-eligible but not approved. It may have an issued guarantee but not be finance-approved. Finance may be provided without tokenization. A token may exist without being liquid or accepted as collateral. Each decision is separately authorized, evidenced, versioned and communicated.

## 10. User and institutional experience

ZARID provides the application gateway. NFID.ONE provides supported identity/signing services. Role-specific experiences include applicant, asset owner, project sponsor, expert, verifier, institutional reviewer, guarantee officer, fund manager, investor, auditor and platform operator.

A unified screen may aggregate data, but it must label the authoritative source, freshness, status and limitations for every external value or position.

## 11. AI and automation

AI supports document analysis, completeness checks, anomaly detection, technical/MRV analysis, valuation support, scenario analysis, risk signals and reporting. AI outputs must carry provenance, model/version, timestamp, input references, uncertainty/limitations and reviewer status.

AI does not independently create legal rights, approve guarantees, allocate capital, move funds, mint tokens, transfer ownership or release collateral unless a separately approved and narrowly scoped automation policy authorizes a specific action with enforceable controls.

## 12. Non-goals and prohibited conflations

GERAM Core must not become a bank, fund, lender, exchange, broker, payment processor, custodian, guarantor, settlement engine, accounting ledger or universal workflow engine. It must not duplicate token balances, user identity facts or HamiFund financial positions.

Digital representation is not the underlying asset; NFT ownership is not legal ownership; NFT ownership is not EconomicRight beneficiary; collateral is not guarantee; guarantee is not liquidity backing; valuation is not market price; expected return is not guaranteed return; market listing is not liquidity; transferability is not marketability; finance eligibility is not approved finance; AI recommendation is not authorization; blockchain record is not official registry title.

## 13. Operating KPIs

The organization should define governed metrics such as application completeness, time to first review, evidence rejection rate, verification turnaround, valuation freshness, decision turnaround, guarantee exposure and capacity utilization, claims and recovery, finance conversion, settlement exceptions, MRV data quality, system availability, security incidents, audit exceptions and user resolution times.

Every KPI requires a definition, calculation owner, data source, period, exclusions and validation method. Do not publish unverified aggregate asset values or implied guarantees.

## 14. Adoption and approval

This document defines a target operating architecture. Adoption requires formal architecture approval, domain-owner sign-off, legal/regulatory review where relevant, API contract approval, migration impact analysis, implementation plans, tests and release authorization. Existing frozen implementation baselines remain in force until explicitly changed.
