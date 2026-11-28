# GERAM Implementation Roadmap, Release Gates and Acceptance

**Baseline date:** 2026-11-28  
**Architecture target:** 3.0.0  
**Change scope of this baseline:** documentation only; no source code or deployment changes

## 1. Delivery strategy

Implement the ecosystem through controlled increments while preserving the final integrated architecture. Each increment must create testable capability, retain domain ownership and pass an acceptance gate. Do not start by rewriting the backend or deleting historical files.

## 2. Workstreams and sequence

### Phase 0 — Repository and production-state audit
- map active GERAM backend and frontend entry points;
- classify current source, generated code, snapshots, backups and malformed artifacts;
- inspect Candid and generated bindings for compatibility;
- map deployed canisters, controllers, Wasm hashes and state;
- run reproducible build/test without production mutation;
- inventory HamiFund, ZAR, NFID.ONE, ZARID and FlowChain interfaces;
- produce a verified implementation/evidence register.

**Gate:** source-of-truth map, reproducible build baseline, deployment inventory and risk report approved.

### Phase 1 — Architecture and domain-boundary freeze
- approve GERAM Core boundaries;
- approve source-of-truth matrix;
- resolve legacy GERAM-side identity/account/wallet and HamiFund overlaps;
- approve versioned integration contracts;
- approve data classification and key/control model.

**Gate:** ADRs and migration-impact decisions signed by domain owners.

### Phase 2 — GERAM Core integrity
- stabilize GERAM-ID and uniqueness;
- verify asset/project/contract references;
- preserve evidence and valuation versioning;
- verify EconomicRight, Assignment, Acceptance and Collateral boundaries;
- preserve ICRC-7 ownership as ledger authority;
- add invariants and regression tests.

**Gate:** domain invariants, authorization and upgrade tests pass.

### Phase 3 — Evidence, verification, certificate and issuance
- formalize evidence metadata and protected document storage;
- define verifier authority and scope;
- implement/verify certificate integrity and status;
- validate pre-mint issuance and post-mint recovery;
- validate GERAM-to-certificate-to-NFT mapping.

**Gate:** positive/negative issuance tests, duplicate/replay tests and upgrade tests pass.

### Phase 4 — Cooperative guarantee service
- confirm institutional mandate and product catalogue;
- approve underwriting and capacity policy;
- define case/commitment/claims/recovery contracts;
- implement adapter and institutional portal;
- test authority separation and exposure limits.

**Gate:** legal, institutional, operational and technical acceptance. No guarantee is issued by a software test.

### Phase 5 — HamiFund finance integration
- confirm HamiFund authority and release state;
- approve product, accounting and risk contracts;
- connect GERAM asset/valuation/collateral/guarantee references;
- validate fund, position, disbursement and repayment flow;
- reconcile external ledger/provider records.

**Gate:** accounting, risk, product and end-to-end settlement tests pass.

### Phase 6 — NFID.ONE and ZARID
- obtain NFID.ONE provider contract and supported login/signing flow;
- define ZARID repository, frontend architecture and API contracts;
- implement session validation, wallet linking, scoped authorization and role-specific UX;
- test revocation, expiry, recovery and stale external data.

**Gate:** identity security review, privacy review and cross-domain authorization tests pass.

### Phase 7 — ZAR and FlowChain
- verify ZAR source, selected ledger release, Candid, network and deployment state;
- specify FlowChain repository/interface and network/settlement semantics;
- implement transaction intent, authoritative confirmation and reconciliation;
- test duplicate, timeout, unknown outcome, rejection and recovery.

**Gate:** ledger/provider verification, legal/product review and reconciliation tests pass.

### Phase 8 — MRV, AI, marketplace and institutional network
- approve MRV methodologies and verifier standards;
- validate data-source integrity and uncertainty;
- perform model-risk review for AI functions;
- implement marketplace restrictions and disclosures;
- onboard institutions through scoped contracts.

**Gate:** independent verification, model validation, privacy/security and product approvals.

### Phase 9 — Production hardening and controlled launch
- complete penetration/security review;
- complete performance, load, resilience and disaster-recovery tests;
- verify cycles and resource budgets;
- run upgrade rehearsals from actual production state;
- record release hashes and approvals;
- launch only approved functions to allowed jurisdictions/users.

**Gate:** signed release checklist and explicit operational authorization.

## 3. Acceptance gate template

Every feature/release should provide requirement and owner, scope and non-goals, design/ADR reference, source commit and branch, affected Candid/API versions, data migration and upgrade impact, test command and output, negative/adversarial tests, security/privacy review, external dependencies and status, operational monitoring and alerts, rollback/forward-recovery plan, deployment IDs and Wasm hashes if deployed, and release approver/date.

## 4. Release status labels

- **DRAFT:** work not reviewed.
- **DESIGNED:** interface and behavior specified.
- **IMPLEMENTED:** source code exists.
- **TESTED:** repeatable tests pass.
- **INTEGRATED:** cross-domain tests pass.
- **DEPLOYED:** release is installed in a named environment.
- **VERIFIED:** deployment and operational evidence is checked.
- **PRODUCTION-ACCEPTED:** legal, security, domain and operational owners approve use.

Avoid compressing these into a single green badge.

## 5. Repository hygiene backlog

The inspected tree contains extensive historical snapshots/backups and several root-level files with malformed or shell-like names. Do not delete them in the documentation release. Conduct a separate provenance review to determine whether each item is active source, required historical backup, generated artifact, failed command/output artifact or duplicate/obsolete dependency.

After classification, move or archive only with an approved plan, preserving hashes, commit history and a recoverable path.

The current backend README reads like a generic ICP recipe example and should eventually be replaced with an accurate description of the actual GERAM backend build and release procedure after the toolchain is verified.

## 6. Explicit non-goals of this documentation release

This change does not modify Motoko or TypeScript source, Candid interfaces, schemas or persistent state; mint or burn NFT/token assets; change ZAR supply, fees, metadata or ledger controllers; create or upgrade canisters; move funds or alter financial positions; issue or modify guarantees; change production access, keys or configuration; certify legal, regulatory, ISO or security compliance; or assert NFID.ONE, ZARID or FlowChain integrations are live.

## 7. Final completion criteria

The ecosystem is production-accepted only when each service has an accountable owner, approved legal/product basis, authoritative source of truth, versioned interface, complete security model, privacy controls, reproducible tests, operational monitoring, recovery plan and verified deployment evidence.
