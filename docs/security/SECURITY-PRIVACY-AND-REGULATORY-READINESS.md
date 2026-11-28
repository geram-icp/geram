# GERAM Security, Privacy and Regulatory Readiness

**Scope:** All GERAM and ecosystem domains  
**Status:** Control framework; not a legal opinion or security certification

## 1. Security objectives

Protect user and institutional identities, private keys, assets, financial instructions, sensitive evidence, personal data, system availability and integrity of authoritative records.

## 2. Threat model

Assess at minimum compromised user/device/session, malicious or over-privileged operator, stolen signer or treasury key, fake issuer/valuer/verifier/project, forged or altered evidence, duplicate or conflicting collateral, replayed or duplicated transaction, stale state between check and execution, malicious frontend or dependency, canister upgrade compromise, inter-canister call rejection or timeout, cycles exhaustion and storage abuse, oracle/feed manipulation, AI prompt injection and poisoned input, data leakage and improper public disclosure, supply-chain compromise, insider fraud and conflicts of interest.

## 3. Identity and access controls

Use least privilege, scoped roles, separation of duties, time-bounded delegation, strong authentication, server/canister-side authorization, approval limits and regular access reviews. A UI role is not an authorization boundary.

Separate deployment controllers, ledger controllers, minting authority, treasury custody, financial approval, guarantee approval, audit and monitoring identities. Document recovery and emergency procedures.

## 4. Key and secret management

Never commit seed phrases, private keys, identity JSON, passwords, API tokens, signing secrets or sensitive environment files. Use secure key management and approved hardware/threshold mechanisms where appropriate. Define owner, rotation, backup, recovery, revocation and incident procedures. Do not claim that a specific custody model is active without evidence.

## 5. Data protection

Classify public, internal, confidential, personal and secret data. Minimize personal data on public chain. Protect documents with access control and encryption, keep only necessary hashes/references on-chain, define retention and legal holds, record sensitive access, and disclose the immutability limits of public-chain data.

## 6. Smart-contract and canister security

- input and authorization validation on every update;
- bounded storage and rate limits;
- stable-state migration tests;
- explicit upgrade-controller review;
- secure dependency pinning and lockfiles;
- Candid/API compatibility checks;
- idempotency and replay protection;
- await/TOCTOU review;
- safe handling of external calls and partial failures;
- audit of mint, burn, transfer, collateral and financial operations;
- cycle/memory/latency monitoring;
- reproducible builds and Wasm hash verification;
- incident and recovery playbooks.

## 7. Financial and guarantee controls

Products involving investment, lending, credit, custody, exchange, payment, tokenized rights or guarantees require jurisdiction-specific legal/regulatory classification and authorized providers. The software architecture does not create a license or legal permission.

Controls should include KYC/KYB where applicable, beneficial ownership, sanctions/PEP screening where required, transaction monitoring, suitability/eligibility, disclosures, complaints, AML escalation, audit and record retention. Data handling must follow applicable privacy law.

## 8. External systems and oracles

Authenticate providers, verify payload signatures, apply timestamp/freshness controls, validate schemas, monitor availability and define fallback behavior. Do not trust client-supplied balances, prices, asset facts or settlement callbacks.

## 9. Security assurance

Require threat models, code review, unit tests, property/invariant tests, integration tests, adversarial tests, dependency scanning, secrets scanning, deployment review, incident tabletop exercises and independent assessment for high-risk components.

Security badges or standards claims may be used only when an independent audit/certification and its scope/date are documented.

## 10. Incident response

Define severity, triage owner, containment, key rotation/revocation, canister pause/upgrade authority where supported, ledger/provider coordination, data breach assessment, user/institution notifications, evidence preservation, restoration and post-incident review.

## 11. Regulatory and standards map

Maintain a jurisdiction/product matrix. Evaluate legal personality and authority of issuer/guarantor; securities/investment and collective-investment rules; payment/e-money/virtual-asset rules; lending, credit and consumer-protection requirements; custody and safeguarding; AML/CFT and sanctions; data protection and cross-border transfers; tax, accounting and audit; energy/environmental claims and MRV methodology; electronic signatures and enforceability; financial messaging and interoperability.

ISO 20022 is a financial messaging standard; it is not a regulatory license or settlement guarantee. Any ISO conformity/certification claim requires evidence identifying the exact standard, scope, assessor and status.

## 12. Release gate

No production release of a high-risk financial or guarantee feature without legal sign-off, threat model, independent code/security review, reproducible tests, access/control review, monitoring, incident response, user disclosures, operational owner and explicit release authorization.
