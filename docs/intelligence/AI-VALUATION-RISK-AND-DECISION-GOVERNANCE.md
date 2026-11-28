# GERAM AI, Valuation, Risk and Decision Governance

**Purpose:** Provide auditable decision support while preserving institutional authority and accountable human decisions.

## 1. AI role

GERAM's AI capabilities are decision-support services. They may analyze information, surface anomalies, summarize evidence, estimate scenarios and recommend next steps. They do not become the legal verifier, valuer, credit committee, guarantor, fund manager, ledger controller or authorized signer.

> **AI recommendation is not authorization.**

## 2. AI capability domains

- document extraction and classification;
- file completeness and consistency review;
- entity/asset relationship analysis;
- evidence anomaly and duplicate detection;
- technical/project analysis;
- valuation support and sensitivity analysis;
- cash-flow and scenario analysis;
- risk signals and concentration alerts;
- energy/MRV data quality analysis;
- portfolio and operational analytics;
- reporting and case summarization;
- compliance screening assistance where legally permitted.

## 3. Risk model

Risk should be multi-dimensional rather than compressed into one opaque score. Relevant categories include asset existence and integrity, legal title and enforceability of rights, evidence quality and source reliability, valuation uncertainty and freshness, project completion and operational performance, counterparty and applicant risk, cash-flow and repayment capacity, market/liquidity/concentration risk, collateral enforceability and priority, guarantee-provider exposure, technology/cyber/operational risk, environmental/social risk, jurisdiction/regulatory risk and fraud/sanctions/data-quality risk.

A rating must identify methodology, inputs, weights/thresholds, missing data, calibration population, date, limitations and accountable owner. Do not invent a production scoring formula before validation.

## 4. Valuation governance

Valuations must be time-bound, versioned and attributable to a qualified methodology owner. Record subject and scope, valuation date/effective date, currency/unit, approach/method, key assumptions and exclusions, market/data sources, valuer and reviewer, uncertainty/sensitivity where appropriate, supporting evidence, status and supersession history.

AI estimates are not independent valuation opinions. The user interface must distinguish indicative estimates from approved valuations.

## 5. Model record

Every AI output used in a workflow should record model/provider identifier and version, configuration or prompt-template version, input references and data timestamp, output and confidence/uncertainty where meaningful, known limitations, safety and policy checks, human reviewer and decision, override reason and production/test designation.

Do not store sensitive prompts or personal data in uncontrolled logs.

## 6. Decision workflow

**AI analysis → recommendation → policy checks → independent evidence review → authorized human/institutional decision → signer/approval → execution by the owning domain → monitoring**

A human reviewer must be able to challenge and override AI recommendations. Material adverse decisions require explanation, appeal/escalation and record retention as applicable.

## 7. Automation levels

- **Disabled:** no model action.
- **Advisory:** analysis/recommendation only.
- **Assisted:** prepares a proposal; authorized human executes.
- **Bounded automation:** only narrowly defined, reversible or low-risk actions under an approved policy, thresholds, monitoring, exception handling and kill switch.

Automated underwriting, guarantee approval, capital allocation, minting, transfers or collateral release must not be enabled by default.

## 8. Model risk management

Before production use: define purpose and prohibited uses; assess data rights, quality and representativeness; validate performance and error rates; test bias and disparate impact where relevant; test adversarial and prompt-injection scenarios; define human review and appeal; monitor drift and false positives/negatives; version and approve changes; define incident, rollback and disable procedures; independently review high-impact models.

## 9. Explainability and audit

A reviewer must be able to see source evidence, model/version, key factors, limitations, recommendation and final decision. Preserve the decision-maker's reason separately from the model output.

## 10. Prohibited claims

Do not advertise "AI-certified assets", "AI-approved guarantees", "risk-free projects", guaranteed return or autonomous financial approval merely because an AI model generated a score or report.
