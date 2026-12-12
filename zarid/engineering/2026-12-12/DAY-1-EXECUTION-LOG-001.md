# ZARID Day 1 Execution Log — 001
**Date:** 2026-12-12  
**Roadmap:** [Seven-Day Execution Roadmap](ZARID-7-DAY-EXECUTION-ROADMAP-v1.0.md)  
**Status:** IN PROGRESS

## Work package D1.1 — Obtain canonical archives
**Status:** BLOCKED — awaiting actual archive bytes in this conversation or an authorized raw-byte path.

Canonical inputs recorded:
| Target | Filename | Expected bytes | Owner-provided SHA-256 |
|---|---|---:|---|
| Web | `final-zarid-offline-working.zip` | 93,469,205 | `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d` |
| Mobile | `zarid-mobile-offline-working.zip` | 11,254,798 | `7c1cce17ebec467a8d5db136d3b174f43c37c4bd0c9646282e082bb2819db726` |

Prior Library listing confirmed filenames and byte sizes. The Files service denied raw-byte materialization with: `This Project file does not have an authorized raw-byte materialization path.` Therefore no independent hash computation or archive inspection has occurred. Owner-provided hashes are identifiers only until recomputed.

**Required owner action:** attach both exact ZIPs to the current conversation. Do not rename, recompress, or upload an intermediate archive.

## Work package D1.2 — Independent integrity verification
**Status:** NOT STARTED — depends on D1.1.
Acceptance:
- calculate SHA-256 from the exact attached bytes;
- compare byte size and digest to the table above;
- record command/tool, output and timestamp;
- stop on any mismatch pending owner clarification.

## Work package D1.3 — Preserve and isolate
**Status:** NOT STARTED — depends on D1.2.
Acceptance:
- preserve original attachments unchanged;
- create working copies only after hash match;
- record exact working paths and hashes;
- never extract untrusted paths without traversal/symlink checks.

## Work package D1.4 — Archive inventory
**Status:** NOT STARTED — depends on D1.2/D1.3.
Acceptance:
- list all entries and file types;
- identify nested archives, symlinks, executable files, generated assets and large files;
- capture top-level tree and package/build manifests;
- do not modify source archives.

## Work package D1.5 — Repository and runtime map
**Status:** PARTIALLY PREPARED from prior evidence; revalidation pending archive access.
Known prior evidence to re-check:
- backend source tree reportedly contains only partial TypeScript source while compiled runtime is substantially larger;
- exact source-to-dist provenance is unknown;
- backend `bundle` script reportedly deletes `dist` before build; do not run before provenance proof;
- current runtime family appears Node/uWebSockets/Sequelize; exact licensed Core version is unknown.
Acceptance: map source directories, compiled outputs, entrypoints, package manifests, lockfiles, CI and build scripts with exact paths and evidence.

## Work package D1.6 — API parity matrix
**Status:** NOT STARTED — archive access required.
Fields: client, feature, method, route, auth/session, request schema, response schema, error schema, retry semantics, operation/idempotency key, financial side effect, backend handler/service/model, test coverage.

## Work package D1.7 — Identity and financial mutation trace
**Status:** NOT STARTED — archive access required.
Trace each sensitive operation end-to-end from UI/client through API/socket, middleware, handler, service, model/database, provider and ledger/balance mutation.

## Work package D1.8 — WebSocket and gateway inventory
**Status:** PARTIALLY PREPARED from earlier static review; must revalidate exact canonical archive.
Previously reported concerns:
- sensitive WebSocket routes may lack explicit auth metadata;
- multiple gateway handlers may conditionally skip signature validation;
- some handlers may mutate wallet balance outside an atomic ledger workflow.
No finding is considered closed until reproduced against verified canonical inputs.

## Work package D1.9 — Toolchain and test capability
**Status:** NOT STARTED — archive access required.
Record Node, package manager, Flutter/Dart, Gradle/JDK, Xcode/macOS availability, lockfile versions, CI workflows, test commands and environment constraints. Never expose or commit secrets.

## Day 1 evidence checklist
- [ ] Both ZIPs attached and readable
- [ ] Independent SHA-256 and byte-size match
- [ ] Safe archive inventory complete
- [ ] Web/Mobile/backend source map complete
- [ ] Build and toolchain matrix complete
- [ ] API parity matrix complete
- [ ] Identity/session trace complete
- [ ] Financial mutation trace complete
- [ ] WebSocket/gateway inventory revalidated
- [ ] Day 1 report reviewed and GitHub issue updated

## Decisions and constraints
- The two named ZIPs are the only active client baselines.
- Former `final.zip` and `zarid-mobile.zip` are superseded.
- No server commands, production changes, upload, restart, migration, provider transaction, Mainnet action or store submission.
- No destructive clean/build command until backend source provenance is established.
- No release-ready claim until applicable gates pass.

## Change log
- 2026-12-12: Created Day 1 execution log; recorded existing Library metadata and raw-byte access blocker; began D1.1.


## Detailed execution reference
Use [DAY-1-DETAILED-EXECUTION-PLAYBOOK-v1.0.md](DAY-1-DETAILED-EXECUTION-PLAYBOOK-v1.0.md) as the complete task-level procedure and acceptance standard for D1.1–D1.17. This log remains the live status record; update it after each work package with evidence and exact outcomes.
