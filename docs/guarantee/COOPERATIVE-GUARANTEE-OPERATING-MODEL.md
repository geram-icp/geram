# Cooperative Guarantee Operating Model

**Domain:** Institutional guarantee and investment protection  
**Digital support:** GERAM records, workflows and audit references  
**Institutional operator:** Cooperative Investment Guarantee Services Organization, subject to confirmed mandate and applicable law

## 1. Purpose and boundary

The guarantee function is a specialized institutional service. The cooperative organization, or another expressly authorized guarantee provider, owns underwriting policy, capacity limits, approval authority, executed guarantee commitments, claims, recovery and institutional reporting.

GERAM provides the connected asset/project record, evidence references, valuation and risk inputs, case traceability and status integration. GERAM software does not guarantee an investment and must not be presented as the guarantor.

Project documentation has historically used **ICPCooperative** for the independent guarantee/protection domain. That label identifies an architectural service boundary; it does not evidence legal status, licensing or authority.

## 2. Product governance

Every guarantee product requires an approved specification covering:
- legal basis and permitted jurisdictions;
- eligible applicants, beneficiaries and obligations;
- eligible assets/projects and evidence;
- guarantee type and covered event;
- amount, currency/unit, coverage percentage and limits;
- tenor, effective date, expiry and renewal;
- exclusions, conditions precedent and ongoing covenants;
- fee and disclosure methodology;
- counter-guarantee/collateral requirements, if any;
- capacity, concentration and exposure limits;
- underwriting methodology and delegated authority;
- claims notice, evidence, decision and payment process;
- recovery, subrogation and recourse;
- accounting, reserves and reporting;
- complaints, disputes and appeals;
- model risk and periodic policy review.

No guarantee product is operational merely because its fields or workflow are implemented in software.

## 3. Guarantee case record

A guarantee case should reference Guarantee ID, GERAM-ID and Project ID, applicant and beneficiary references, obligation/contract reference, issuer/guarantor identity and authority, product/policy version, requested and approved amount, currency and calculation basis, coverage/exclusions/conditions, asset valuation and collateral references, risk-assessment version, decision authority and approval record, executed instrument reference/hash, effective and expiry dates, fee/payment reference, exposure and capacity reservation, monitoring obligations, amendments/suspension/cancellation/expiry, claims/recovery references and audit references.

Sensitive applicant documents and underwriting deliberations must not be published on-chain.

## 4. Operating lifecycle

1. Application intake and identity/entity context.
2. Eligibility screen and jurisdiction checks.
3. GERAM asset/project and legal-basis resolution.
4. Evidence completeness review.
5. Technical, legal and financial due diligence.
6. Independent valuation or confirmation of valuation suitability.
7. Risk assessment and concentration/exposure calculation.
8. Capacity check under approved policy.
9. Underwriting recommendation with supporting rationale.
10. Approval by the authorized decision-maker or committee.
11. Contract drafting, execution and conditions-precedent completion.
12. Capacity reservation and guarantee record activation.
13. Fee processing through an authorized payment method.
14. Ongoing monitoring, covenant and expiry management.
15. Claim intake, verification, decision and payment if valid.
16. Recovery/subrogation and accounting.
17. Release, closure, renewal or expiry.

Each step has a named accountable role and recorded evidence. AI can assist review but cannot replace delegated institutional authority.

## 5. Capacity and exposure controls

Capacity management must distinguish approved program capacity, available capacity, reserved capacity for approved pending cases, issued outstanding commitments, contingent exposure, claims notified, paid claims, recovered amounts, expired/released capacity and concentration by applicant, beneficiary, project, sector, region and product.

The institution must define the applicable exposure calculation, aggregation rules, valuation haircuts, correlation assumptions, buffer and stress limits. The platform must not invent a generic guarantee-capacity formula.

A capacity reservation is not itself a guarantee. A guarantee exists only when all required legal and approval conditions are met and the authorized instrument is effective.

## 6. Separation of concepts

| Concept | Meaning |
|---|---|
| Guarantee | Contractual/institutional commitment by an authorized guarantor |
| Collateral | Asset/right pledged or encumbered to support an obligation |
| Reserve / capital | Financial resources allocated under institutional policy |
| Liquidity | Ability to make payments when due |
| Insurance | Separate risk-transfer product under its own legal regime |
| Token representation | Digital representation of explicitly defined rights |
| GERAM Certificate | Verifiable record/certificate; not automatically a guarantee |

These concepts must not be conflated in data models, interfaces or marketing claims.

## 7. AI and underwriting controls

AI may identify missing evidence, summarize files, flag inconsistencies, produce scenario analysis and recommend risk review. The underwriting record must identify AI-generated material, model/version, input references, limitations, human reviewer and final decision authority.

A human decision-maker must be able to reject or override an AI recommendation with a recorded reason. Automated decisions require formal policy, legal review, model validation, threshold limits, monitoring, appeal route and fail-safe behavior.

## 8. Claims and recovery

Claims require a dedicated process for notice, timeliness, obligation verification, evidence, exclusions, loss calculation, authority, payment decision, settlement, recovery, subrogation, dispute and closure. A claim status in GERAM is a reference to the guarantee domain's authoritative state.

## 9. Institutional governance

The organization should maintain a product committee, underwriting authority matrix, independent risk function, legal review, operations, finance/accounting, internal audit and complaint handling. Conflicts of interest, related-party transactions and delegated limits must be documented and enforced.

## 10. Operational acceptance gate

A product may move to pilot only after legal/authority approval, product policy approval, capacity source and limit definition, underwriting procedures, contract templates, claims/recovery procedures, data protection review, staff role design, system tests, accounting treatment and independent sign-off. Public launch requires further explicit authorization and verifiable operational readiness.
