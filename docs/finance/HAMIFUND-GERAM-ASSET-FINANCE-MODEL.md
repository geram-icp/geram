# HamiFund–GERAM Asset Finance Model

**Domain owner:** HamiFund  
**Asset reference provider:** GERAM  
**Interface:** Versioned adapter and typed references

## 1. Purpose

HamiFund is the ecosystem's specialized financial domain for funds, capital allocation, financial products, positions, credit, financing, lending/borrowing structures where permitted, financial exposure, financial risk, repayment, accounting and financial workflows.

GERAM establishes the asset/project record and provides evidence, valuation, legal-right and eligibility references. HamiFund decides whether and how an asset can be used in a specific financial product under HamiFund policy and applicable legal/regulatory rules.

## 2. Domain separation

GERAM owns GERAM-ID and asset/project records, evidence and verification references, valuation references, GERAM certificates, recorded economic-right references and GERAM-side transferability/restriction/lifecycle facts.

HamiFund owns funds and financial products, investor/member positions, credit facilities and finance contracts, financial exposure and portfolio risk, financial transactions, accruals and repayment records, accounting records and financial reporting.

A GERAM reference is not an approval to lend, invest, accept collateral or allocate capital.

## 3. Finance intake contract

A HamiFund intake should receive only information needed for its decision: GERAM-ID and Project ID, asset class and jurisdiction, verified status and evidence references, legal-basis and rights references, valuation ID/date/method/limitations, collateral/encumbrance references, guarantee case/commitment reference where applicable, transferability/restriction status, external source references and freshness metadata.

HamiFund should independently validate current GERAM state and any external document/contract it relies on. It must not trust a stale cached summary for an irreversible action.

## 4. Financial product lifecycle

1. Product definition and legal/regulatory classification.
2. Product risk, target market and governance approval.
3. Fund/resource availability verification.
4. Applicant and investor onboarding.
5. Asset/guarantee/collateral eligibility checks.
6. Financial analysis and approved risk assessment.
7. Investment or credit committee decision.
8. Contract execution and conditions precedent.
9. Capital allocation or disbursement.
10. Position and exposure recording.
11. Monitoring and covenant tracking.
12. Payment, repayment, distribution or settlement.
13. Accounting reconciliation and investor reporting.
14. Maturity, redemption, restructuring, recovery or closure.

## 5. Potential product families

Potential product families include project finance, equipment finance, energy-efficiency finance, working capital, receivables finance, supply-chain finance, infrastructure finance, participation structures, investment funds, credit facilities and other eligible asset-backed or project-based products.

Each product requires independent legal classification, permissions, capital/risk policy, contract, accounting and operational acceptance. This document does not authorize any particular product.

## 6. Fund and portfolio controls

HamiFund should define for every fund/product its manager and governance authority, base currency and permitted settlement assets, target/minimum/maximum size, subscription/redemption rules, investor eligibility and restrictions, asset concentration limits, single-project and sector exposure limits, liquidity policy, valuation frequency and stale-price treatment, fees and expenses, distribution policy, risk limits, conflicts and related-party controls, accounting policies and audit requirements.

The code model's presence does not prove that a fund is legally constituted, funded or open to investors.

## 7. Collateral and guarantee handling

HamiFund may reference collateral or guarantee records as risk mitigants, but it must validate their legal effectiveness, priority, value, expiry, enforceability and availability. A GERAM collateral reference is not proof of perfected security. A guarantee reference is not proof that a valid commitment exists or that a claim will be paid.

## 8. ZAR and settlement

ZAR may be an approved settlement or payment asset only where product terms, ledger capability, custody arrangements, legal status and applicable rules permit it. HamiFund records the financial obligation and accounting treatment; the ZAR ledger records token transfers. The two records are reconciled through immutable references and explicit status.

Never use a frontend balance or unverified price feed as proof of payment. Never create a shadow ZAR balance in GERAM or HamiFund.

## 9. Accounting and reconciliation

Financial operations must produce traceable journal/event references, transaction IDs, valuation basis, timestamps and correction/reversal records. Reversals should be explicit entries, not deletion of history. HamiFund must identify its authoritative accounting records and reconcile them to ledgers, banks, custodians and settlement providers.

## 10. AI and risk

AI may support screening, scenario analysis, portfolio concentration monitoring, cash-flow projections and anomaly detection. HamiFund retains responsibility for financial decisions, accounting and risk limits. Model output must be explainable, versioned and reviewable.

## 11. Repository status note

The separate [geram-icp/HamiFund repository](https://github.com/geram-icp/HamiFund) contains a Motoko codebase and documentation for core primitives, accounting, ledger abstractions, domain maps, governance, risk, value and marketplace concepts. Its presence is not proof that every financial product or production accounting/settlement integration is complete. Use its own tests, release tags, interface contract and deployment evidence to establish implementation status.

## 12. Acceptance criteria

- no duplicate authority for GERAM assets;
- no duplicated ZAR/FLOW/bank balances;
- every financial action is authorized and idempotent;
- product and investor restrictions are enforced;
- accounting entries balance under adopted policy;
- settlement state is confirmed by the authoritative provider;
- collateral and guarantee references are current and legally reviewed;
- audit, monitoring, recovery and incident procedures are tested.
