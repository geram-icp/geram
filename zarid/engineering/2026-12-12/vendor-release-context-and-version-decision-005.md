# ZARID Stage 0 — Upstream Vendor Release Context and Version Decision 005

Date: 2026-12-12
Status: DECISION RECORDED — EXACT ARCHIVE VERSION STILL UNPROVEN

## Canonical archive facts
The canonical web archive contains a Node.js/uWebSockets.js/Sequelize backend with compiled JavaScript runtime artifacts and an incomplete maintainable TypeScript source tree. Its workset README explicitly states that backend compiled dist files are retained because the original snapshot contains only a partial backend src tree and that the archive does not claim to be a complete source rebuild.

Both frontend and backend package.json files omit `version`, `packageManager` and `engines`. The archive does not currently establish an exact vendor release tag or source commit. The Flutter archive's `pubspec.yaml` declares app version `5.2.0+1`, but this alone does not establish the corresponding Bicrypto Core release.

## Current official vendor documentation checked 2026-12-12
Official MashDiv vendor release documentation:
- https://www.mashdiv.com/patch-notes/bicrypto/7.0.0
- https://mashdiv.com/docs/bicrypto

The vendor page identifies Bicrypto v7.0.0 as released 5 December 2026 and lists v7.0.2 as available (8 December 2026). It states that v7 is the default Store bundle while v6 remains active on the vendor update service.

The official v7.0.0 release notes describe a major backend replacement: Node.js/uWebSockets.js/Sequelize/BullMQ/CCXT Pro and ScyllaDB are replaced by a Rust 2024 multi-process backend, including dedicated edge/API/ledger/notification/markets/trading/custody services. The release notes also describe a new WebSocket broker, a new financial ledger design, and provider webhook hardening. The vendor overview describes a Rust backend rather than the Node backend present in this archive.

These are vendor-published release claims and are not an independent security audit or proof that a v7 package is licensed/available to this project.

## Architecture decision
**Do not silently migrate the canonical v5/v6-style archive to v7.** The current task is to complete the exact `final.zip` and `zarid-mobile.zip` inputs. A v7 migration is a distinct major-version migration with different runtime, source tree, build, deployment, database, WebSocket, custody and mobile compatibility assumptions. It must not be attempted by copying individual Rust or client files into the current Node/Sequelize runtime.

Continue current-archive engineering while retaining an explicit architecture decision gate:
- Path A: recover the exact licensed vendor source/release revision corresponding to the canonical Node runtime, then remediate and reproducibly build that release.
- Path B: if the owner elects a full v7 migration and obtains the matching licensed v7 Core + mobile + addon packages, create a separate migration plan, inventory all ZARID customizations, reconcile data/schema/ledger and custody changes, and validate in a disposable environment. Do not mix Path B into Path A.

## Immediate provenance actions
1. Request/recover from the authorized vendor distribution/update channel the exact full source bundle and version metadata matching the current runtime.
2. Obtain vendor version/build identifier, source commit/tag, dependency toolchain versions, complete generated route source, source maps/build manifest where available, and official upgrade notes.
3. Compare source-to-dist file mappings and hashes in a disposable workspace before any backend build.
4. Keep current `dist` intact until a reproducible build from the matching source has been demonstrated.
5. Record any custom ZARID changes separately from vendor baseline so future upgrades cannot overwrite them.

## Status
Exact Core version remains UNKNOWN. Backend source provenance remains a hard blocker. No v7 files were adopted, no version migration was performed, no vendor account was accessed, and no server or canonical archive was changed.
