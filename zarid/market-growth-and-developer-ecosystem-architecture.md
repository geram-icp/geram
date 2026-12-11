# ZARID Market Growth, Commercial Operations and Developer Ecosystem Architecture

**Date:** 2026-12-12  
**Status:** Target-domain architecture — design baseline only  
**Parent documents:** [architecture-final.md](architecture-final.md) · [target-system-architecture.md](target-system-architecture.md)  
**Canonical application baseline:** final.zip (SHA-256: 2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf)

> This document defines business and ecosystem capabilities required by the ZARID target architecture. It does not assert that these capabilities exist in the current archive or live deployment, and it does not authorize implementation, recruitment, commissions, financial promotions, partner activation, token operations or production release.

## 1. Architecture objective

ZARID must be designed not only as a financial technology platform but also as an operating platform for the responsible growth of ZAR usage and utility. Market development, marketing, sales, distribution, agency/partner operations, customer success and the developer ecosystem are first-class business domains with explicit interfaces to identity, compliance, accounts, payments, ledger, analytics and support.

The objective is a measurable, compliant path from awareness to verified onboarding, first useful ZAR transaction, repeated usage, retention, partner distribution and independently built ZAR-enabled products.

## 2. Logical capability map

The target architecture adds these domains:

1. **Market Intelligence & Strategy** — segments, geographies, use cases, competitor/alternative analysis, demand signals, market sizing assumptions and prioritization.
2. **Brand, Content & Communications** — brand assets, product positioning, content calendar, educational material, campaign approvals, localization and channel attribution.
3. **Campaign & Growth Operations** — campaign planning, landing pages, referrals, lead capture, consent, attribution, experimentation and budget controls.
4. **CRM & Lead Management** — lead/account records, qualification, ownership, pipeline stages, tasks, contact history and consent/preferences.
5. **Sales & Deal Management** — opportunities, proposals, pricing approvals, contracts, negotiation records, onboarding handoff and revenue attribution.
6. **Channel, Agency & Partner Management** — agent/agency hierarchy, partner due diligence, territories, scopes, contracts, credentials, training, performance, suspension and offboarding.
7. **Referral & MLM Plan Administration** — referral codes, verified referral attribution, eligibility, transparent compensation rules, commission calculation, caps, reversals, disputes and audit. MLM is conditional, not automatically enabled.
8. **Customer Onboarding & Success** — KYC/KYB handoff, activation milestones, education, support escalation, adoption, retention, churn reasons and renewal/expansion.
9. **Developer Relations & Ecosystem** — developer registration, organization/project workspaces, documentation, SDKs, APIs, sandbox, test assets, webhooks, sample applications, technical support, certification and ecosystem directory.
10. **Product & Integration Marketplace** — discovery and review of wallets, payment tools, merchant systems, apps, APIs and services built around ZAR; listing criteria, version/support status, security review, commercial terms and delisting.
11. **Ecosystem Grants & Incentives** — transparent applications, eligibility, milestones, conflicts, approvals, disbursements, evidence, outcome evaluation and clawback rules where contractually valid.
12. **Growth Analytics & Attribution** — funnel, cohort, campaign, channel, partner, developer and product usage metrics, with privacy-aware attribution and anti-manipulation controls.

These are logical domain boundaries. They may initially be implemented within the modular monolith; separate microservices are not implied.

## 3. End-to-end market and commercial workflows

### 3.1 Market discovery to approved proposition
Research demand and constraints → define segment and jurisdiction → identify a ZAR-specific utility → validate user problem and economic model → legal/compliance/product review → approve proposition and claims → create measurable launch plan. No campaign may claim guaranteed returns, guaranteed redemption, bank-deposit status, insurance, legal tender, reserve backing or universal acceptance without evidence and approval.

### 3.2 Campaign to activated customer
Campaign brief and budget approval → audience and jurisdiction eligibility → content/claims approval → channel and tracking setup → lead capture with consent → deduplication and risk screening → CRM qualification → KYC/KYB and account opening → product education → first successful, reconciled ZAR utility event → retention and customer-success follow-up. A click, registration or wallet creation is not successful activation by itself.

### 3.3 Lead to closed commercial sale
Lead intake → qualification → opportunity and use-case record → solution design → pricing/discount approval → legal/compliance review → proposal and contract → implementation/onboarding handoff → first value/settlement verification → account ownership and renewal/expansion. Sales staff cannot promise technical capability, liquidity, coverage or partner approval that has not been certified.

### 3.4 Agency and partner lifecycle
Application/referral → identity and beneficial-owner checks → sanctions/jurisdiction and reputation screening → capability and conflict review → contract and territory/scope approval → training and certification → controlled access provisioning → referral/sales attribution → performance and conduct monitoring → commission approval/payment → renewal, restriction, suspension or offboarding. Agents receive no custody, signing, treasury, ledger-adjustment or customer-fund authority merely by virtue of their commercial role.

### 3.5 Referral and conditional MLM lifecycle
Plan design and jurisdiction-specific legal review → publish plain-language compensation plan → register participant and accept terms → assign attributable referral links/codes → verify genuine eligible customer activity → calculate only approved commissions under published rules → fraud/duplicate/self-referral and circular-transaction checks → cooling-off/dispute window where required → maker-checker approval → ledger-backed payable and settlement → statements, tax/reporting support and clawback/dispute handling.

**Hard safeguards:** no compensation solely for recruitment; no mandatory inventory or pay-to-join scheme; no misleading income claims; no hidden fees or opaque downline rules; no commission on fictitious volume, self-dealing, wash transactions or unverified balances. Any multi-level compensation structure remains disabled until qualified legal review confirms permissibility in every target jurisdiction and the user separately approves activation. A single-level referral program must remain technically distinguishable from MLM.

### 3.6 Developer journey
Discover ZAR use cases → register developer/person or organization → accept API/developer terms → verify organization and jurisdiction as needed → create project and scoped credentials → access sandbox and test assets → build with versioned SDK/API/docs → test webhooks, idempotency, security and reconciliation → submit integration for review → certification/security/legal review appropriate to risk → publish in directory/marketplace → monitor versions, incidents and support → deprecate or delist safely.

Developers must never receive production secrets, unrestricted customer data, custody keys or ledger write access. API credentials are project-scoped, revocable, rate-limited and auditable. Sandbox balances and test tokens are explicitly non-redeemable and cannot be confused with production assets.

## 4. Developer platform and technical enablement

The developer ecosystem should expose a governed developer portal containing:
- API catalog with OpenAPI/schema versioning and changelogs.
- SDKs and maintained examples for supported languages/platforms.
- Sandbox environment, test identities, test assets and deterministic test scenarios.
- Webhook simulator, delivery logs, retry/replay controls and signature verification guidance.
- OAuth/client credentials or equivalent scoped authorization, key rotation and revocation.
- API usage, quotas, rate limits, error diagnostics and service-status notices.
- Integration checklist, certification tests, security disclosure process and support tickets.
- Product/app directory with ownership, supported versions, status and user-facing disclosures.
- Clear separation of sandbox, staging and production credentials and endpoints.

API products should be grouped by capability: identity linking; ZAR account and balance inquiry; payment intents; merchant checkout and settlement status; transfers; approved FX quotes; transaction observation; developer webhooks; and (only where approved) investment/certificate interfaces. No public API should expose direct ledger posting, treasury movement, raw provider credentials, private keys or unrestricted account mutation.

## 5. Commercial roles and authorization boundaries

| Role | Permitted scope (subject to policy) | Explicitly excluded |
|---|---|---|
| Marketing operator | Campaign/content workflow and aggregate analytics | Financial approvals, customer-fund access |
| Sales representative | CRM, opportunities, approved proposals and handoff | Unapproved pricing/claims, ledger operations |
| Agent / referrer | Assigned referrals, approved customer education and status | KYC override, custody, withdrawal approval |
| Agency manager | Approved team administration and aggregate performance | Editing financial records or self-approving commissions |
| Partner administrator | Own organization profile, scoped integrations and reports | Cross-tenant access or platform-wide privileges |
| Developer | Own projects, sandbox, scoped API credentials and logs | Customer data outside consent, ledger writes, custody |
| Developer reviewer | Technical/security certification workflow | Self-certification of own high-risk integration |
| Commission approver | Review evidence and approve eligible payable batches | Creating and approving same batch |
| Compliance / risk | Independent review, restrictions and escalation | Undocumented commercial overrides |
| Platform administrator | Technical configuration under privileged audit | Unilateral financial journal alteration |

Enforce tenant isolation, least privilege, separation of duties, step-up authentication for sensitive actions and immutable audit records.

## 6. Commission, incentives and financial integration

Commercial compensation is a payable obligation, not an informal spreadsheet balance. The commission engine must be separate from the ledger and submit approved posting commands to the financial core.

Minimum commission record: plan/version, jurisdiction, participant, referral/agency attribution, qualifying event, eligible net basis, rate/formula, caps, currency/asset, calculation timestamp, hold/reversal state, evidence, approval identities and payout reference.

Rules:
- Calculate only on explicitly defined, verified and non-reversed qualifying events; never on mere signups, deposits that remain pending, token price appreciation or recruitment alone.
- Exclude fees, refunds, chargebacks, failed/duplicate transactions and prohibited/self-referred activity according to published terms.
- Apply caps, eligibility windows, cooling periods, tax/reporting requirements and dispute handling where required.
- Separate accrued, pending, approved, payable, paid, reversed and disputed amounts.
- Pay only through approved payout rails after sanctions, tax, KYC/KYB and jurisdiction checks.
- Every payable and payout reconciles to the ledger; no direct balance mutation by CRM or commission modules.

## 7. Data domains and key entities

Logical entities (not a physical database schema):
- MarketSegment, MarketResearch, UseCase, JurisdictionAssessment
- Campaign, CampaignAsset, ConsentRecord, AttributionTouch, Experiment
- Lead, Contact, Organization, Opportunity, Proposal, Contract, SalesActivity
- Partner, Agency, Agent, Territory, PartnerCapability, PartnerCredentialRef, PartnerReview
- ReferralCode, ReferralRelationship, CompensationPlan, PlanVersion, CommissionAccrual, CommissionBatch, CommissionDispute
- CustomerJourney, ActivationMilestone, CustomerSuccessCase, RetentionCohort
- Developer, DeveloperOrganization, DeveloperProject, ApiApplication, ApiCredentialMetadata, SandboxWorkspace
- WebhookEndpoint, WebhookDelivery, SdkRelease, ApiVersion, IntegrationSubmission, CertificationResult
- EcosystemProduct, MarketplaceListing, GrantApplication, GrantMilestone, GrantDisbursement
- GrowthMetric, AttributionModelVersion, ExperimentResult

Sensitive identity, KYC documents and production secrets remain in designated secure domains; analytics consumes minimized/pseudonymized events.

## 8. Required dashboards and KPIs

Measure outcomes, not vanity metrics. Every metric needs a definition, owner, source, time window, cohort and anti-manipulation rule.

- **Market:** qualified demand by segment/jurisdiction, validated use cases, partner coverage and product-market evidence.
- **Marketing:** consented reach, qualified lead rate, cost per qualified lead, attributable activation and campaign incrementality.
- **Sales:** pipeline by stage, win/loss reasons, sales cycle, approved net revenue, onboarding completion and time-to-first-value.
- **Channel/agency:** active certified partners, verified referrals, activation/retention by partner, conduct incidents and concentration risk.
- **Referral/MLM:** eligible event volume, commission-to-net-revenue ratio, reversal/fraud rate, complaints, payout aging and participant concentration; never use recruitment depth or headline earnings as proof of product adoption.
- **Customer success:** first successful ZAR utility, repeat-use rate, cohort retention, support resolution and churn reasons.
- **Developer ecosystem:** active developers/projects, sandbox-to-production conversion, certified integrations, API reliability, integration lead time, active third-party products, incident rate and deprecation compliance.
- **ZAR utility:** reconciled transaction volume by real use case, active merchants, repeat counterparties, corridor settlement success and customer outcomes. Separate notional token transfers from economic activity and settled value.

## 9. Risk, legal and trust controls

- Jurisdiction-by-jurisdiction review for marketing, financial promotions, payments, FX, securities/investment distribution, referral and multi-level compensation, privacy, consumer protection, tax and agency licensing.
- Maintain approved-claims library and evidence expiry dates; prohibit unapproved earnings, backing, insurance, redemption and acceptance claims.
- Consent, privacy notice, data minimization, retention/deletion policy and cross-border transfer assessment.
- Partner/developer due diligence, beneficial ownership checks, sanctions screening and ongoing monitoring where applicable.
- Anti-fraud controls for fake identities, referral rings, bot traffic, wash volume, collusion, account farms and commission manipulation.
- Complaint, whistleblowing, incident, dispute, suspension and appeal workflows.
- Independent approval for compensation plans, grants, high-risk marketplace listings and public production API scopes.
- No feature is considered legally available merely because it is technically implementable.

## 10. Architecture integration and delivery gates

These domains integrate with the existing target architecture:
- Identity & Access: authentication, role and project-scoped authorization.
- Customer/Business Profile and KYC/KYB: verified customer and partner lifecycle.
- Compliance/Risk: jurisdiction, screening, promotions and fraud controls.
- Accounts/Payments/Ledger: verified activation, merchant settlement and commission payables.
- Partner Management: commercial partner and agency lifecycle, distinct from financial provider adapters.
- Notifications/Support: consent-aware communications and customer/developer support.
- Data & Analytics: privacy-aware funnel, cohort and ecosystem reporting.
- API/Integration layer: developer portal, sandbox and controlled production access.

Recommended design work packages:
- **MG-001:** Market, campaign and CRM domain map.
- **MG-002:** Sales pipeline, proposal/contract and onboarding handoff.
- **MG-003:** Partner/agency lifecycle, territories and authorization matrix.
- **MG-004:** Referral and commission rules engine (single-level first; MLM remains gated).
- **MG-005:** Developer portal, project identity, credentials and sandbox.
- **MG-006:** API catalog, SDK, webhook and certification architecture.
- **MG-007:** Product directory/marketplace and ecosystem grants.
- **MG-008:** Growth attribution, dashboards, KPI definitions and anti-fraud.
- **MG-009:** Legal, privacy, marketing-claims and jurisdiction control matrix.

Before implementation, each package must map to exact archive paths (if any), identify gaps, define contracts, data ownership, security/privacy/legal impacts, acceptance tests, rollout and rollback. Existing Bicrypto CRM, referral, affiliate, admin or API features must be inspected before designing replacements; their presence in the archive is not proof of safe or operational readiness.

## 11. Non-goals and explicit gates

- No assumption that MLM is lawful or approved in any jurisdiction.
- No commission based solely on recruitment or speculative token appreciation.
- No promise of income, return, liquidity, redemption, insurance or universal merchant acceptance.
- No agent/developer custody or ledger authority.
- No unrestricted public production API or production credentials in sandbox.
- No assumption that marketing registrations equal real ZAR adoption.
- No production launch, paid campaign, agent recruitment, commission payment, grant disbursement, marketplace publication or API credential issuance without relevant approvals.
