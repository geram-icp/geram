# NFID.ONE and ZARID — Identity, Wallet and Experience Architecture

**Identity provider target:** NFID.ONE  
**Experience gateway:** ZARID  
**Domain boundaries:** Identity ≠ account ≠ wallet ≠ signer ≠ legal authority

## 1. Purpose

NFID.ONE is the target identity/authentication and wallet-access layer for the ecosystem, subject to its supported interface and approved provider terms. ZARID is the unified gateway through which users and institutions access GERAM, HamiFund, ZAR and other approved services.

The integration should deliver a coherent user experience without centralizing all domain records inside NFID or ZARID.

## 2. Responsibilities

### NFID.ONE
- authentication and supported identity/session flows;
- identity-provider account context;
- wallet and signer integration where supported;
- user-controlled authorization/signing interaction;
- session security, recovery and provider-specific controls;
- identity reference and claims returned through a documented interface.

### ZARID
- application navigation and unified dashboard;
- GERAM Hub and asset/project workflows;
- HamiFund financial views;
- ZAR wallet/ledger presentation through authoritative queries;
- notifications and workflow status;
- institution-specific workspaces;
- presentation of cross-domain references and provenance;
- localized and accessible user experience.

GERAM, HamiFund, ZAR and FlowChain each validate their own permissions and state. ZARID must not bypass domain authorization or rely on a UI-only role check.

## 3. Authentication and authorization

Authentication is not KYC/KYB completion, beneficial ownership verification, legal capacity or delegated authority, permission to sign for a company, ownership of an asset or eligibility for a financial product.

Every sensitive operation must obtain relevant domain authorization independently. A provider-issued identity assertion must be validated for issuer, audience, subject, expiry, nonce, signature and intended purpose as supported by the provider contract.

## 4. Wallet and signing model

Keep these concepts separate:
- **Identity:** who authenticated.
- **Account:** application/domain account context.
- **Wallet:** address or account used to hold digital assets.
- **Signer:** mechanism that authorizes a cryptographic operation.
- **Custody:** who controls the keys.
- **Ownership:** state defined by the relevant ledger or legal instrument.
- **Authorization:** permission for this actor to perform this action.

ZARID must not request or store seed phrases or private keys. A user signs through the supported wallet/provider. The relevant domain verifies the signature and business authorization before execution.

## 5. User journeys

### Asset owner / project sponsor
1. Authenticate through the supported identity flow.
2. Select an organization or personal context.
3. Register an asset/project in GERAM.
4. Upload evidence through the approved protected-storage path.
5. Track verification and valuation.
6. Submit a guarantee or finance application where available.
7. Review certificate/NFT status where issued.
8. Monitor obligations and lifecycle events.

### Investor / fund participant
1. Authenticate and complete required onboarding.
2. View eligible financial products and risk disclosures.
3. Review authoritative HamiFund position data.
4. Authorize a specific action through a supported signer.
5. View ledger and settlement references from the authoritative system.
6. Access statements, notices and support.

### Institutional reviewer
1. Authenticate with institution-approved credentials.
2. Select a permitted institutional role.
3. Access only assigned cases.
4. Record review, evidence requests and decisions in the responsible domain.
5. Use segregated approval and audit controls.

## 6. Unified portfolio design

The ZARID dashboard may aggregate GERAM asset/certificate references, HamiFund products and positions, ZAR ledger balances and transactions, NFT ownership queried from ICRC-7, FlowChain settlement references and guarantee-case status from the authorized guarantee operator.

Every tile must show source domain, last-updated time, pending/confirmed status and limitations. A stale or unavailable external domain must be displayed as stale/unavailable—not as zero, completed or failed.

## 7. Security and privacy

- no secrets in browser storage, source code or logs;
- short-lived sessions and scoped authorization;
- phishing-resistant authentication where supported;
- clear transaction intent and human-readable signing context;
- origin/domain validation;
- secure recovery and device/session management;
- data minimization and consent;
- least-privilege institutional access;
- audit sensitive reads and all state-changing operations;
- no public-chain storage of personal identity documents.

## 8. Provider contract checklist

Before production integration, obtain NFID.ONE integration documentation, supported identity standards, login/session validation method, wallet/signing methods, recovery process, allowed redirect/origin configuration, rate limits, provider error semantics, security advisories, data-processing terms and support/escalation route.

The ZARID repository, deployment environments, API contracts and current integration status must also be identified. A UI mockup or provider logo is not proof of an operational SSO integration.

## 9. Acceptance criteria

- authentication succeeds and session claims are validated;
- expired, replayed or wrong-audience assertions are rejected;
- user signing remains under user/provider control;
- domain authorization is enforced server-side/canister-side;
- asset, financial and ledger state is read from the correct authority;
- error and stale-data conditions are visible;
- recovery, session revocation and incident handling are tested;
- privacy review and user disclosures are approved.
