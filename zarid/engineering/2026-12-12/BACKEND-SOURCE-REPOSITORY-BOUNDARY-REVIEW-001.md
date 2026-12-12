# Backend Source Repository Boundary Review — 001

**Date:** 2026-12-12  
**Engineering branch:** `zarid/complete-release-engineering-20261212`  
**Status:** READ-ONLY REPOSITORY DISCOVERY — BACKEND SOURCE PROVENANCE STILL BLOCKED

## 1. Question

Determine whether the other known GERAM-ICP repositories, particularly `geram-icp/ZAR` and `geram-icp/HamiFund`, contain the maintainable Node/TypeScript source revision corresponding to ZARID's archived compiled backend runtime.

## 2. Repositories inspected

### 2.1 `geram-icp/ZAR`

- Repository metadata: private repository, default branch `main`, repository size reported as 135 KB, last push observed 2026-11-21.
- Recursive tree is complete (GitHub reports `truncated=false`).
- Tracked tree contains only root `.gitignore`, `LICENSE`, `README.md`, and documentation files under `docs/`.
- The README describes the canonical ZAR token engineering record, ICP ledger rebuild, ICRC-1/ICRC-2 target, legacy ledger preservation and Mainnet authorization boundaries.
- No Node/TypeScript application backend, compiled ZARID runtime, API route tree, package manifest or backend build inputs are present in the inspected tree.

**Finding:** `geram-icp/ZAR` is a ZAR token documentation/engineering repository, not the missing maintainable Node/TypeScript source repository for the ZARID web/mobile backend.

### 2.2 `geram-icp/HamiFund`

- Previously reviewed at `master` commit `160a5f6a977d6367729342268e8b06f5fd492649`.
- `dfx.json` identifies a Motoko ICP canister with entrypoint `backend/src/main.mo`.
- Current main canister exposes query-oriented health and ledger-verification methods; the financial modules are prototype-level and have caller-binding, durable idempotency, persistent ledger and API exposure blockers documented in [HamiFund financial-core readiness review 001](hamifund-financial-core-readiness-review-001.md).

**Finding:** HamiFund is a separate Motoko/ICP financial-core prototype. It is not the matching Node/TypeScript source revision for the archived ZARID runtime and must not be used as a substitute.

### 2.3 `geram-icp/geram`

- The current repository and branch `zarid/complete-release-engineering-20261212` are the ZARID engineering evidence/documentation workspace.
- The reviewed branch contains architecture, audits, remediation contracts, execution logs and reports.
- No evidence in the reviewed records establishes it as the maintainable application source repository corresponding to the archived compiled runtime.

**Finding:** Keep this repository as the evidence/control plane unless and until a source repository is independently identified.

## 3. Source-provenance conclusion

The known repositories inspected in this review do not establish the exact maintainable Node/TypeScript source revision for ZARID's archived compiled runtime. The backend source-to-`dist` mapping remains **BLOCKED**.

Do not:
- infer that HamiFund or ZAR token source is the ZARID Node backend;
- copy unrelated modules into the archived runtime;
- patch generated `dist` artifacts as a substitute for maintainable source;
- run a destructive clean/build command that can remove the only available compiled runtime;
- claim reproducibility without an exact source commit, dependency lock, toolchain and artifact mapping.

## 4. Required next evidence

The source-provenance gate can move only when all of the following are available:
1. Exact repository URL and immutable commit/tag for the maintainable Node/TypeScript backend.
2. Evidence that its source corresponds to the compiled runtime included in the canonical Web archive.
3. Package manifests, lockfiles, runtime/toolchain versions and build scripts for that exact revision.
4. Mapping from source modules to generated runtime artifacts, including any generated code not represented in source.
5. A preserved, disposable copy and reproducible build result whose output can be compared to the archived runtime.
6. License and vendor entitlement evidence for the exact Core revision.

## 5. Safety and status

This was a read-only GitHub repository inspection. No repository source was changed, no binary archive was downloaded or extracted, and no build, deployment, server, database, provider, customer-fund, ICP Mainnet or app-store operation was performed.

**Gate decision:** G1 Backend source provenance remains BLOCKED. No release gate is promoted. Web, Android, iOS and unified ZARID remain NOT RELEASE READY.
