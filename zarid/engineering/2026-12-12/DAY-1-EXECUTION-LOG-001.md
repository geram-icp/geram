# ZARID Day 1 Execution Log — 001
**Date:** 2026-12-12  
**Roadmap:** [Seven-Day Execution Roadmap](ZARID-7-DAY-EXECUTION-ROADMAP-v1.0.md)  
**Status:** IN PROGRESS

## Work package D1.1 — Obtain canonical archives
**Status:** PARTIAL — exact Mobile archive bytes received and independently verified; canonical Web ZIP raw bytes remain inaccessible. Overall D1.1 remains BLOCKED until both canonical archives are accessible.

Canonical inputs recorded:
| Target | Filename | Expected bytes | Owner-provided SHA-256 |
|---|---|---:|---|
| Web | `final-zarid-offline-working.zip` | 93,469,205 | `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d` |
| Mobile | `zarid-mobile-offline-working.zip` | 11,254,798 | `7c1cce17ebec467a8d5db136d3b174f43c37c4bd0c9646282e082bb2819db726` |

Mobile exact bytes were attached to the current conversation. The Mobile SHA-256 and byte size were independently recomputed and match exactly. The preserved original copy is unchanged. The Web Library archive still has no authorized raw-byte materialization path; its hash remains owner-provided only. No user action is requested in this status update.

## Work package D1.2 — Independent integrity verification
**Status:** PARTIAL — Mobile exact bytes independently verified; Web remains BLOCKED.
Acceptance:
- calculate SHA-256 from the exact attached bytes;
- compare byte size and digest to the table above;
- record command/tool, output and timestamp;
- stop on any mismatch pending owner clarification.

## Work package D1.3 — Preserve and isolate
**Status:** PARTIAL — Mobile original preserved and isolated; Web pending.
Acceptance:
- preserve original attachments unchanged;
- create working copies only after hash match;
- record exact working paths and hashes;
- never extract untrusted paths without traversal/symlink checks.

## Work package D1.4 — Archive inventory
**Status:** PARTIAL — Mobile safe inventory and per-entry manifest complete; historical Mobile ZIP bytes unavailable for legacy delta; Web pending.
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


## Mobile canonical archive execution update — 2026-12-12

- Canonical Mobile input: 11,254,798 bytes; SHA-256 `7c1cce17ebec467a8d5db136d3b174f43c37c4bd0c9646282e082bb2819db726`; exact match; ZIP integrity PASS.
- Inventory: 3,642 ZIP entries, 2,539 regular files, 1,196 Dart files under `lib/`, 1,379 Dart files total, 3 root test files.
- Safe extraction checks: no traversal/absolute paths, symlinks, duplicate paths, nested archives or case-fold collisions.
- Remediated working archive: 11,101,453 bytes; SHA-256 `821f93e393d90365c0bbbcdb1d4bfcc65ffc8dab27a24d7353b43c10d51aae8c`; ZIP integrity PASS. Original canonical archive remains unchanged.
- Mobile source-level remediation and verification are recorded in [D1-R01–D1-R15](../mobile/README.md).
- Historical `zarid-mobile.zip` bytes were not available, so legacy file delta is still incomplete.
- Flutter/Dart/JDK/system Gradle/Xcode/CocoaPods unavailable: analyzer, tests, APK/AAB and IPA builds NOT RUN.
- D1.13 Mobile readiness: PARTIAL; D1.14 toolchain/test baseline: BLOCKED BY TOOLCHAIN; D1.15 secret/dependency review: PARTIAL; D1.17 Day 1 closeout: BLOCKED pending Web archive, Backend provenance and cross-client maps.
- No server/Production/database/customer/provider/Mainnet/store action was performed.

- GitHub evidence commit: [2b7e4fba92b848c2b91df5acd6159538c6849c2f](https://github.com/geram-icp/geram/commit/2b7e4fba92b848c2b91df5acd6159538c6849c2f); report-index correction commit: [fa4e5e7e7d41c8eef3c95211040835f57721ca9f](https://github.com/geram-icp/geram/commit/fa4e5e7e7d41c8eef3c95211040835f57721ca9f).


## Web archive Dropbox access recheck — 2026-12-12

- The owner supplied a Dropbox shared link for the exact canonical Web filename.
- Dropbox link metadata resolves to `/ZARID/TEMP-TRANSFER-20261212/final-zarid-offline-working.zip`, size 93,469,205 bytes, matching the expected byte count.
- Dropbox reports content_hash `441c585d0a4930670982545c58c868a8788c423ce1d458a46f145fc9453f88d6`; this is Dropbox's content hash, not the owner-provided SHA-256.
- Dropbox text extraction rejected the 93 MB ZIP because the supported extraction limit is 5 MiB. Binary retrieval into the inspection environment was unsuccessful.
- Owner-provided SHA-256 `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d` remains UNVERIFIED. The archive was not extracted or inspected.
- D1.1/D1.2 remain PARTIAL/BLOCKED for the Web archive. No mismatch is asserted; independent integrity verification is simply incomplete.


## Web canonical archive verification and focused remediation — 2026-12-12

- Canonical Web ZIP independently rechecked from exact local bytes: 93,469,205 bytes; SHA-256 `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d`; ZIP integrity PASS.
- Safe inventory: 53,159 entries; 181,587,844 uncompressed bytes; no duplicate names, traversal/unsafe paths, symlinks or encrypted entries.
- Isolated Web working copy received seven focused source changes covering locale catalog consistency, admin permission fallback/route matching, session-refresh authorization continuity, CRM export cookie auth, WebSocket URL/token-query handling and baseline response headers.
- Focused validation passed: Node syntax, JSON parsing, locale catalog references, 162 permission routes, auth-flow static assertions, CRM localStorage token scan and WebSocket token-query assertions.
- Full TypeScript/lint/test/Next production build NOT VERIFIED because dependencies/toolchain are unavailable. 30 unresolved local import references remain, including runtime-relevant missing source modules. No fabricated stubs were added.
- Backend source/runtime provenance, server-side WebSocket authorization, gateway integrity and financial ledger correctness remain separate blockers. SPOT/ECO deposit UI guards remain fail-closed.
- Report: [Web Day 1 verification and remediation](web/D1-WEB-REMEDIATION-REPORT-001.md).
- Review patch ZIP SHA-256: `b3ac45277d7976d0163c539e3110018272dd35d3b88a4866dfbc6991d2f77229`.
- Web archive original preserved unchanged. No Production/server/database/customer/provider/Mainnet/store action performed.
- Web work package status: **PARTIAL**; no release-ready claim.


## Web patch bundle checksum correction

The companion local review bundle was regenerated to synchronize its embedded report with the GitHub publication status. Current bundle SHA-256: `00d7435bc29461460e955e7ba1fc1d487c2b8cb7e866146b798556dfa9ff2791`. The earlier bundle checksum recorded above refers to the previous bundle revision and is superseded. GitHub report updated accordingly.
