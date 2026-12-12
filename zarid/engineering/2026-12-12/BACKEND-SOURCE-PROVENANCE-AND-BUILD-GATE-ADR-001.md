# ADR-001 — Backend Source Provenance and Reproducible Build Gate

Date: 2026-12-12  
Status: ACCEPTED AS RELEASE CONTROL  
Decision owners: ZARID project owner and engineering reviewers  
Scope: ZARID Node/TypeScript Backend and compiled runtime artifacts.

## Context

The archived deployment contains a substantial compiled Backend runtime, while the historical maintainable source inventory does not establish a complete, matching source tree. The package build lifecycle reportedly removes `dist` before compilation. Running that lifecycle without first proving source completeness and provenance could destroy the only available executable artifact while failing to reproduce it.

The HamiFund Motoko/ICP repository is a separate prototype and is not the maintainable source for the ZARID Node Backend. It must not be substituted to fill missing Node source files.

## Decision

**Do not run Backend clean/build/minify, dependency installation that triggers lifecycle scripts, deployment packaging, or runtime replacement until all provenance gates below pass.**

The project must recover the exact maintainable source revision corresponding to the archived runtime, or formally approve a separately scoped rebuild/migration path. No speculative reconstruction from compiled JavaScript is accepted as authoritative source.

## Mandatory provenance gates

### G0 — Artifact identity
- Exact owner-designated Web and Mobile archive bytes are available.
- SHA-256 is independently recomputed from those exact bytes.
- ZIP integrity and safe path/symlink/encryption/duplicate-entry inventory pass.
- Original archives are preserved read-only; work occurs in isolated copies.

### G1 — Source authority
- Repository URL, owner, branch/tag and immutable commit SHA are recorded.
- Source ownership/licensing and right to modify/distribute are evidenced.
- The complete source tree is available, including generated inputs, schemas, API definitions and build scripts.
- Missing or excluded source directories are explained; no unexplained runtime-only modules remain.

### G2 — Source-to-runtime mapping
- Every deployed runtime module is mapped to a source file or declared generated artifact.
- Compiler/transpiler/bundler versions and configuration are pinned.
- Build scripts, environment-variable names, feature flags and code-generation inputs are recorded.
- Runtime version/build ID and archive artifact hash are bound to the source commit.
- Any irreproducible or manually patched generated output is identified and resolved.

### G3 — Dependency and supply-chain integrity
- Lockfiles match package manifests and package-manager version.
- Direct/transitive dependencies, install scripts, native modules and licenses are inventoried.
- Vulnerability review and secret scan are recorded.
- Build environment is disposable and network egress is restricted to approved registries.
- No production credentials are present in the build environment.

### G4 — Reproducible build
- Build runs in a clean disposable environment, not on the production server.
- Original `dist` and source archive remain untouched.
- Build output is compared with the reference runtime using deterministic or explainable binary/module diffs.
- Any non-determinism is documented; functional equivalence is demonstrated with automated tests.
- A build manifest records source SHA, lockfile SHA, toolchain versions, command, environment profile and output hashes.

### G5 — Verification and approval
- Security, API parity, financial invariants and integration tests pass.
- P0 regression matrix is fully executed.
- Independent reviewer signs the evidence.
- Owner separately approves any release candidate, deployment, provider enablement or Mainnet action.

## Permitted paths

**Path A — Recover exact source.** Obtain the licensed source package/repository and exact commit that generated the deployed runtime; map and reproduce it. This is preferred.

**Path B — Approved migration.** If the exact source cannot be recovered, prepare a separate migration proposal with complete scope, compatibility plan, data migration, API parity, mobile compatibility, rollback strategy and total cost/risk. A major vendor architecture change (including a Node-to-Rust rewrite) must be treated as a new project, not mixed into the current runtime.

**Path C — Reconstruct.** Reverse-engineering compiled artifacts is not accepted as a production source recovery strategy. It may be used only for a bounded forensic understanding exercise with explicit scope, legal review and no deployment authority.

## Prohibited until gates pass

- Do not execute destructive `clean` scripts or commands that remove `dist`.
- Do not overwrite or replace runtime artifacts.
- Do not infer the source revision from package version labels alone.
- Do not copy HamiFund Motoko code into the Node Backend as a substitute.
- Do not merge vendor major-version files into a different runtime family.
- Do not install unpinned dependencies or run unreviewed install scripts.
- Do not deploy, restart services, migrate production databases, call live providers or access customer funds.

## Evidence required for any future build authorization

A provenance bundle must contain:
1. Owner-designated archive identity and independent SHA-256.
2. Source repository and immutable commit.
3. License/ownership evidence.
4. Runtime-to-source mapping manifest.
5. Build toolchain and dependency lockfile manifest.
6. Disposable build logs and output hashes.
7. Static security and secret-scan reports.
8. P0 test results and reconciliation evidence.
9. Independent review record.
10. Explicit owner authorization for the next operational stage.

## Current decision

**BUILD GATE: CLOSED. RELEASE GATE: NOT READY.**

The currently available records establish Dropbox metadata and prior archive verification, but do not establish that the latest Dropbox revisions are byte-identical to the earlier independently verified copies. The exact maintainable Backend source revision and source-to-runtime mapping are also unresolved. No Backend patch or reproducible build is claimed.
