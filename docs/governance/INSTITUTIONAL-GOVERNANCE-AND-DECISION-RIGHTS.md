# Institutional Governance and Decision Rights

**Scope:** GERAM and ecosystem operating institutions  
**Purpose:** Make accountability, delegated authority, conflict management and audit requirements explicit.

## 1. Governance principles

- authority follows the legal mandate and executed agreement;
- software permissions must reflect approved authority, not create it;
- proposer, reviewer, approver, executor and auditor are separated for material actions;
- conflicts of interest are declared and managed;
- limits and exceptions are versioned;
- decisions are reasoned and evidence-linked;
- domain owners retain responsibility for their own records;
- independent audit must be possible without mutation rights.

## 2. Proposed governance bodies

The following target organizational design must be adapted to the organization's actual bylaws and legal mandate:

- **Executive / Institutional Sponsor:** strategic direction, resources and institutional accountability.
- **Architecture Review Board:** domain boundaries, interfaces, technical standards and architecture decisions.
- **Guarantee and Risk Committee:** underwriting policy, risk appetite, guarantee capacity, delegated authority and exceptions.
- **Product and Finance Committee:** HamiFund product governance, capital allocation policy and product lifecycle.
- **Data, Privacy and Security Function:** data classification, access, privacy, cyber risk and incident controls.
- **Technical Operations:** builds, deployments, cycles, monitoring and recovery.
- **Internal Audit / Independent Assurance:** evidence, controls, reconciliation and policy compliance.
- **Legal and Compliance Function:** jurisdiction/product analysis, contracts, disclosures and regulatory obligations.

## 3. Decision-rights matrix

| Action | Propose | Review | Approve / authorize | Execute | Audit |
|---|---|---|---|---|---|
| Asset registration | Applicant/operator | Asset team | GERAM policy role | GERAM service | Independent audit |
| Verification | Verifier | Verification lead | Authorized verifier under scope | Verification service | Audit |
| Valuation | Qualified valuer | Valuation reviewer | Designated methodology owner | Valuation record service | Audit |
| Guarantee policy | Risk/guarantee team | Legal and risk | Authorized institutional body | Policy service | Internal/independent audit |
| Individual guarantee | Underwriter | Risk/legal | Delegated authority/committee | Authorized institution | Audit |
| Finance product | HamiFund product owner | Risk/legal/compliance | Authorized product body | HamiFund | Audit |
| Capital allocation | Fund/finance manager | Risk/operations | Authorized investment/credit body | HamiFund | Audit |
| Token issuance | Issuer/operator | Legal, asset and technical review | Authorized issuer authority | Token/issuance service | Audit |
| Settlement | Transaction initiator | Domain checks | Authorized signer/policy | Ledger/FlowChain/provider | Reconciliation/audit |
| Production deployment | Engineering | Security/architecture | Release authority | Deployment operator | Independent review |

Actual titles, thresholds and delegated limits must be approved by the institution. This table is a design template, not a grant of authority.

## 4. Digital policy governance

Maintain versioned registers for roles and permissions, delegated limits, product policies, asset-class evidence rules, valuation methodologies, guarantee capacity and concentration rules, token issuance policies, settlement limits, AI automation permissions and retention/access rules.

Each policy version must include owner, approval evidence, effective date, superseded version, review date and change rationale.

## 5. Change management

**Change Request → Impact Analysis → Security/Legal/Domain Review → Decision → Implementation → Tests → Release Approval → Monitoring**

The analysis must identify data migration, API/Candid compatibility, source-of-truth impact, financial/legal impact, upgrade/recovery path and affected integrations.

## 6. Audit and transparency

Maintain evidence for identity and role authorization, asset and evidence changes, verification and valuation decisions, guarantee approvals and exposure, fund/product/position operations, minting and ledger transactions, settlement/reconciliation, AI-assisted recommendations and human decisions, configuration/controller/upgrade changes, incidents, exceptions and recovery.

Public transparency should disclose aggregate and non-confidential information. Underwriting files, personal data, private contracts and keys must remain protected.

## 7. Conflict and independence

Where the same organization participates in asset origination, valuation, guarantee, financing or investment, identify conflicts and impose independent review, separation of duties, disclosure and recusal rules. A guarantee decision must not be treated as independent solely because it is recorded on-chain.

## 8. Review cadence

Review policies on a defined periodic schedule and after material legal, technical, market, security or incident changes. Every policy must have a named owner and next-review date.
