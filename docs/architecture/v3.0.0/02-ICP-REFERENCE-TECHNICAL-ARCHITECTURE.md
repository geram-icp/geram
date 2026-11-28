# ICP Reference Technical Architecture

**Architecture:** 3.0.0  
**Platform direction:** Internet Computer (ICP)  
**Implementation language currently observed:** Motoko  
**Status:** Reference target; not a deployment specification

## 1. Technical objectives

Provide canonical GERAM state with stable identifiers, typed/versioned Candid interfaces, explicit authorization, safe persistence and upgrade behavior, scalable evidence references, verifiable certificate/token references, idempotent cross-canister workflows, auditable transitions, bounded resource consumption and reproducible release evidence.

## 2. Logical component model

| Component | Responsibility | Deployment guidance |
|---|---|---|
| GERAM Core | GERAM-ID, asset/project/contract records, canonical references and lifecycle facts | Keep canonical model small and stable |
| Evidence service | Evidence metadata, hashes, versions, access references and provenance | Separate large payload storage from metadata |
| Verification service | Verification requests, attestations, scope and authority records | Keep verifier authority explicit |
| Valuation service | Versioned valuation facts and methodology references | Retain historical versions |
| Certificate/issuance service | Controlled certificate issue and mapping to RWA-NFT | Preserve issuance invariants |
| MRV service | Energy/operational measurement and verification records | Distinguish raw telemetry from attested results |
| Guarantee adapter | Case references and approved status exchange | Do not turn GERAM into the guarantor |
| Finance adapter | Typed references and contracts for HamiFund | Do not mirror mutable positions |
| Identity adapter | NFID.ONE authentication context and authorization claims | Provider-neutral, versioned adapters |
| Wallet/ledger adapters | ZAR, ICRC-7 and other approved ledgers | Ledger remains ownership/balance authority |
| Flow/settlement adapter | FlowChain and approved settlement providers | Intent/confirmation/reconciliation pattern |
| API/read model | Frontend queries, indexing and dashboards | Label freshness and non-authoritative copies |
| Audit/observability | Security events, metrics and audit references | Redact secrets and sensitive content |

These are logical responsibilities, not a requirement to deploy one canister per row. Canister boundaries must be selected after profiling, threat modeling, ownership analysis and toolchain validation.

## 3. Canister design principles

- Split canisters by trust boundary, independent upgrade cadence, resource profile and domain ownership—not arbitrary class count.
- Keep GERAM Core authoritative only for GERAM-owned records.
- Use typed Candid interfaces and generated declarations from the actual build output.
- Keep initialization configuration, controllers, upgrade authority and cycle funding documented and access-controlled.
- Avoid shadow ledgers or parallel ownership registries.
- Use explicit error variants rather than ambiguous text-only errors for stable public interfaces.
- Design for partial failure whenever an operation crosses a canister or external system.
- Use bounded pagination and filtering for list/query APIs.
- Validate input sizes, cardinality, authorization and per-user/resource quotas.
- Version schema changes and publish compatibility rules.

## 4. Persistence and upgrade safety

Important state must survive code upgrades. Choose the persistence model that matches the pinned Motoko/toolchain version and current ICP guidance. For new Motoko designs, evaluate persistent actors and stable-friendly data structures. Existing stable variables and historical canister layouts must not be refactored mechanically.

Required controls:
1. enumerate every persistent field and data volume;
2. define schema version and migration path;
3. test upgrade from the actual previous Wasm/state shape;
4. test failed migration and recovery;
5. test large-state behavior and instruction limits;
6. preserve allocator, uniqueness and ownership invariants;
7. produce before/after state evidence;
8. never treat a successful build as proof of a safe upgrade.

Official references:
- [ICP canisters and memory model](https://docs.internetcomputer.org/concepts/canisters/)
- [ICP data persistence](https://docs.internetcomputer.org/guides/backends/data-persistence/)
- [Motoko stable memory and regions](https://docs.internetcomputer.org/languages/motoko/icp-features/stable-memory/)

## 5. Cross-canister calls and distributed operations

Inter-canister calls are asynchronous. A caller may yield while a remote canister processes a request; local state and remote state can change before the caller resumes. Revalidate critical assumptions after awaits and design for time-of-check/time-of-use risks.

For cross-domain operations use immutable request ID, idempotency key scoped to caller and operation, correlation ID, explicit intent state, request payload hash, authenticated caller/context, remote operation reference, response verification, timeout/retry policy, duplicate/replay rejection, reconciliation status and compensating action where business-appropriate.

Do not assume a distributed multi-canister workflow is one atomic transaction. Use a saga or durable intent/confirmation/reconciliation model where necessary.

Official reference: [ICP inter-canister calls](https://docs.internetcomputer.org/guides/canister-calls/inter-canister-calls/).

## 6. Issuance and irreversible boundaries

The repository's T14-03 baseline documents a validation-before-ICRC-7-mint issuance design. Preserve its core lesson: complete every validation capable of rejecting issuance before the irreversible mint boundary. After successful mint, remaining steps must be designed so the canonical GERAM record and certificate can be safely finalized or reconciled. Do not assume state changes in different canisters roll back together.

The T14-04 baseline records a one-to-one GERAM/certificate/NFT mapping and treats ICRC-7 as the source of truth for current NFT ownership. Any change requires dedicated impact analysis and tests.

## 7. Storage architecture

| Data | Recommended location |
|---|---|
| GERAM identifiers and canonical metadata | GERAM Core persistent state |
| Evidence metadata, hashes and version references | Evidence domain |
| Large PDFs, images, video and telemetry files | Approved ICP-compatible or external object/content storage |
| Sensitive personal and commercial documents | Encrypted restricted storage; only minimum references/hashes on public chain |
| Current NFT owner | ICRC-7 ledger query |
| ZAR balances and transactions | ZAR ledger |
| Fund positions and accounting | HamiFund/financial domain |
| Bank payment status | Bank/payment provider |
| Search and analytics projections | Indexer/read model, explicitly non-authoritative |
| Audit references | Append-only or tamper-evident audit design with controlled access |

Do not place private personal data, unredacted identity documents, bank credentials, private keys or commercially confidential content in public canister state.

## 8. ICRC and token-standard policy

Use standard interfaces where they fit the required behavior:
- **ICRC-1:** fungible-token ledger interface.
- **ICRC-2:** allowance/transfer-from functionality where an explicit use case justifies the approval model.
- **ICRC-3:** block and transaction-history interoperability where supported by the relevant ledger.
- **ICRC-7:** NFT collection and ownership interface.
- **ICRC-37:** NFT approval functionality as an extension to ICRC-7 where needed.

Do not assume a ledger supports a standard merely because a client library contains a method. Query and record supported standards, validate the exact deployed interface and test its semantics.

Official specifications: [DFINITY ICRC standards repository](https://github.com/dfinity/ICRC) and [ICRC-7 specification](https://github.com/dfinity/ICRC/blob/main/ICRCs/ICRC-7/ICRC-7.md).

## 9. Certified data and trustworthy reads

Use certified data only for intentionally selected public facts that clients need to authenticate. Define the certified tree, labels, witness verification, update behavior and client verification tests. A query response that is not certified or otherwise verified must not be presented as cryptographically authenticated.

Reference: [ICP data integrity and authenticity](https://docs.internetcomputer.org/guides/security/data-integrity-and-authenticity/).

## 10. Cycles and operations

Each canister needs a named operational owner and a budget/alert policy for cycles, memory, compute, message volume, queue depth, storage growth, error rates and upgrade readiness. Monitor freezing thresholds, cycle top-ups, controller changes, release hashes, rejected calls and failed jobs.

Reference: [ICP cycles](https://docs.internetcomputer.org/concepts/cycles/).

## 11. Security architecture

Use least-privilege controllers and application roles; separate deployment, governance, treasury, minting and operational authority; review key management and recovery; authorize every update path; validate signatures and domain separation; enforce nonce, expiry and replay controls; validate external data; apply rate limits and storage quotas; protect upgrades and migrations; test authorization/state transitions; and maintain incident/recovery procedures.

## 12. Build and release evidence

Every release must record repository commit, branch/tag, toolchain versions, dependency lockfiles, build command, Wasm hash, Candid diff, unit/integration/security test summaries, canister IDs, controller review, deployment network, upgrade compatibility evidence, cycles balance and approval.

A documentation commit does not produce or certify a Wasm release. Mainnet deployment requires a separate authorized release process.
