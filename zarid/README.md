# ZARID Architecture & Infrastructure Workspace

This directory is the dedicated documentation and decision-record workspace for the ZARID infrastructure program within `geram-icp/geram`.

## Purpose

Record architecture, technical assessments, approved decisions, open questions, implementation plans, verification evidence, and an auditable activity history for `zarid.ir`.

## Working principles

1. **ICP-first:** Internet Computer is the primary blockchain infrastructure target. Other networks are integrated only through controlled adapters and explicit risk review.
2. **Ledger integrity:** Maintain a clearly defined authoritative financial ledger. Database projections, caches, exchange balances, and on-chain balances must not be conflated.
3. **Identity and signing separation:** Assess NFID and Internet Identity integration while separating authentication from transaction authorization and signing.
4. **Preserve the existing platform:** Treat Bicrypto Core as the baseline to preserve, with a dedicated ZARID extension layer. Do not assume a platform upgrade or replacement is approved.
5. **Incremental and reversible:** Architecture review and documentation do not authorize code changes, deployments, production operations, or irreversible actions.
6. **Explicit decisions:** A feature is not approved merely because it has been discussed. Record each decision with its status and conditions.
7. **Security and compliance by design:** Review custody, key management, auditability, privacy, AML/KYC, sanctions, licensing, consumer protection, and country-specific requirements.
8. **Evidence-based integration:** Evaluate DFINITY and GERAM-ICP repositories by exact repository, revision, maintenance state, license, dependencies, security posture, and compatibility before adoption.
9. **ZAR accounting vs settlement:** ZAR denomination/accounting is distinct from the currency, network, liquidity, and legal mechanism used for settlement.
10. **No unsupported capability claims:** Banking APIs, card issuing, payment-network access, exchange connectivity, and regulatory permissions remain feasibility targets until independently verified.

## Workspace map

- `architecture-baseline.md` — target architecture and current boundaries.
- `decision-log.md` — approved decisions, conditional approvals, and pending decisions.
- `module-reviews/` — module-by-module Bicrypto and infrastructure assessments.
- `integrations/` — DFINITY, GERAM-ICP, NFID, exchange, banking, and payment integration assessments.
- `roadmap/` — phased delivery plans and dependencies.
- `operations/` — operational controls, runbooks, and verification records.
- `activity-log.md` — append-only summary of documentation and architecture actions.

## Current status

Documentation workspace initialized. No application source code, deployment configuration, production service, wallet, ledger, or customer data has been changed by this initialization.

## Approval workflow

Each module review must distinguish:
- **Verified existing capability**
- **Proposed target capability**
- **Gap / dependency**
- **Risk and compliance conditions**
- **Decision:** pending, approved with conditions, rejected, or deferred

Only explicit user approval moves a pending feature into the approved target architecture. Implementation requires a separate scoped authorization.
