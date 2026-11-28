# GERAM Energy, Measurement, Reporting and Verification (MRV) Framework

**Domain:** Energy, efficiency, infrastructure and measurable environmental/economic outcomes  
**Status:** Target data and assurance framework

## 1. Purpose

GERAM should support energy and sustainability projects as one important asset class within a wider real-asset platform. MRV converts operational observations into traceable measurement records and, after appropriate independent verification, usable economic evidence.

The framework must not assume that all energy savings, renewable generation, carbon reductions or environmental benefits are tradable credits or financeable assets.

## 2. MRV chain

**Project definition → Baseline → Measurement plan → Data capture → Quality control → Calculation → Independent verification → Attestation → GERAM record → Valuation → Eligibility → Finance/guarantee assessment → Monitoring**

## 3. Core concepts

- **Baseline:** approved counterfactual or reference period and methodology.
- **Measurement:** observed values with units, timestamps, meters, calibration and source identifiers.
- **Adjustment:** documented treatment of weather, occupancy, production mix, operating hours or relevant factors.
- **Calculated result:** output of a versioned methodology applied to measured inputs.
- **Verification:** independent assessment of conformance and data quality.
- **Attestation:** responsible verifier's scoped statement.
- **Realized benefit:** economically realized outcome supported by actual cash/operational evidence.

Keep projected, measured, calculated, verified and realized values distinct.

## 4. Supported project types

Potential categories include industrial energy efficiency, solar and wind generation, storage, equipment upgrades, demand response, heat recovery, building efficiency, water/energy systems, transport/logistics efficiency and infrastructure optimization.

Each category requires its own baseline and measurement protocol.

## 5. Measurement data requirements

A measurement record should include project and equipment IDs, meter/sensor identity and calibration status, location and time basis, measurement interval and unit, raw data reference/hash, collection method and provider, missing-data and interpolation flags, quality-control results, operating conditions and adjustments, methodology/version, calculation output and uncertainty, verifier/attestation reference, revision and audit trail.

Telemetry should be protected against replay, tampering, sensor substitution and unapproved recalibration.

## 6. Verification and independence

The verification body must be competent and independent for the scope. The verifier must identify methodology, boundary, period, evidence, sampling method, exceptions, uncertainty, limitations and conclusion. A data-provider signature alone is not independent verification.

## 7. Economic assessment

After verification, an authorized valuer may assess economic value using documented assumptions, market prices, avoided cost, contract terms, operating savings or another suitable methodology. GERAM stores the valuation reference and evidence. HamiFund independently determines whether the project is eligible for a particular financial product. The guarantee operator independently determines whether a guarantee is available.

## 8. Integrity safeguards

- calibrated and traceable measurement sources;
- signed ingestion and provenance;
- immutable raw-data references or hashes;
- methodology versioning;
- duplicate and anomaly detection;
- independent verification;
- conservative treatment of missing data;
- uncertainty disclosure;
- separation of gross, net and monetized benefits;
- periodic revalidation;
- audit and correction workflow.

## 9. AI in MRV

AI may identify anomalous readings, estimate missing data for review, detect sensor drift and draft reports. AI-generated substitutions must never be mislabeled as measured readings. Any estimate must carry an explicit method, uncertainty and reviewer approval. Only the approved methodology and competent verifier can determine the verified result.

## 10. Digital representation

An MRV record may support a GERAM Certificate or other representation only if the underlying rights and applicable rules permit it. A verified saving is not automatically a carbon credit, emission allowance, receivable, guarantee, collateral or tokenized security.

## 11. Acceptance criteria

A project class is ready for pilot only when baseline methodology, meter/data requirements, quality assurance, verifier qualifications, calculation method, uncertainty treatment, valuation process, legal claims review and reporting format are approved.
