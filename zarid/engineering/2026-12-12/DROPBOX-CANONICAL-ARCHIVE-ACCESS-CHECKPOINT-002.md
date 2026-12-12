# Dropbox Canonical Archive Access Checkpoint 002

Date: 2026-12-12
Repository: geram-icp/geram
Branch: zarid/complete-release-engineering-20261212
Issue: #3
Status: METADATA VERIFIED; RAW BYTE ACQUISITION / WEB SHA-256 STILL OPEN

## 1. Exact Dropbox link identity and metadata

Both owner-provided shared links were resolved through the connected Dropbox account. The links resolve to files (not folders), are view-only, public-audience shared links, and allow download.

| Platform | File | Dropbox path | Bytes | Dropbox revision | Server modified |
|---|---|---|---:|---|---|
| Mobile | zarid-mobile-offline-working.zip | /ZARID/TEMP-TRANSFER-20261212/zarid-mobile-offline-working.zip | 11,254,798 | 6626b0139111e1b68346a | 2026-12-12T07:46:21Z |
| Web | final-zarid-offline-working.zip | /ZARID/TEMP-TRANSFER-20261212/final-zarid-offline-working.zip | 93,469,205 | 6626b012560fa1b68346a | 2026-12-12T07:46:20Z |

Dropbox reports MIME type application/zip and downloadable=true for both files. The shared-link audience is public and access level is view. No sharing settings were changed.

## 2. Integrity status

### Mobile
The existing GitHub evidence suite records a prior byte-level verification of a canonical archive with the same filename and byte count:
- Expected bytes: 11,254,798
- Recorded SHA-256: 7c1cce17ebec467a8d5db136d3b174f43c37c4bd0c9646282e082bb2819db726
- Prior ZIP integrity: PASS
- Prior safe inventory: 3,642 entries; no traversal paths, symlinks, duplicate paths, nested archives or case collisions.
- Prior remediated working ZIP SHA-256: 821f93e393d90365c0bbbcdb1d4bfcc65ffc8dab27a24d7353b43c10d51aae8c.

This checkpoint confirms the current Dropbox link resolves to the same filename and byte count. It does NOT prove that the current Dropbox revision has identical bytes to the previously verified attachment. Recompute SHA-256 against the bytes fetched from this exact Dropbox revision before treating it as the active verified input.

### Web
- Expected bytes: 93,469,205
- Owner-provided SHA-256: a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d
- Current Dropbox metadata confirms filename and byte count only.
- No independent SHA-256 or ZIP inventory is claimed in this checkpoint.

Important: Dropbox content_hash is a Dropbox-specific content hash and is not interchangeable with SHA-256. It is intentionally not recorded as a SHA-256 value.

## 3. Execution limitation in this session

The Dropbox connector successfully resolved shared links, returned file IDs, metadata and temporary download links. The current execution runtime did not accept the temporary binary URLs for local container download, and the web reader could not open the ZIP binary. Therefore, no claim is made that the Web archive bytes were downloaded, hashed, extracted or inspected in this execution session.

The source ZIPs remain unmodified in Dropbox. No archive has been uploaded to GitHub.

## 4. Work performed

- Resolved both shared links to exact Dropbox file records.
- Verified file names, ZIP MIME type, byte counts, downloadable status, paths, revisions and modification timestamps.
- Confirmed view-only link settings and that download is allowed.
- Cross-checked the Mobile record against the pre-existing GitHub Mobile report suite.
- Re-read the active architecture, Day 1 execution playbook, seven-day roadmap and Issue #3 to avoid duplicate work and preserve the existing gate model.
- Preserved the existing NOT RELEASE READY decision.

## 5. Current gate updates

| Gate / task | Status | Evidence / reason |
|---|---|---|
| Dropbox link identity | DONE | Both exact links resolve to intended ZIP files |
| Web byte acquisition | BLOCKED | Runtime did not accept temporary binary URL |
| Web SHA-256 / ZIP safety / inventory | BLOCKED | Requires exact raw bytes |
| Mobile prior archive verification | DONE (prior evidence) | Existing D1-R01..D1-R15 suite |
| Current Mobile Dropbox revision equivalence | UNKNOWN | Same name/size only; revision-specific bytes not recomputed |
| Backend source provenance | OPEN / BLOCKER | Existing Issue #3 evidence |
| Web/Mobile API parity | OPEN | Requires source inspection and contract map |
| Financial P0/P1 remediation | OPEN | Requires maintainable backend source provenance |
| Full platform builds and tests | OPEN | Toolchain and dependency requirements remain |
| Production deployment | NOT AUTHORIZED | Separate explicit approval required |

## 6. Next safe actions

1. Obtain exact raw bytes from the verified Dropbox file IDs using a supported binary-transfer route.
2. Independently calculate SHA-256 for both current Dropbox revisions and compare with owner-provided digests.
3. Preserve originals and run ZIP safety checks before extraction.
4. Continue Web and Mobile source review against these exact verified revisions.
5. Update each completed work package with source paths, test logs, artifact hashes and evidence links.

## 7. Safety statement

No server commands, production changes, uploads, restarts, migrations, database mutations, real payments, provider transactions, customer balance changes, outbound communications, ICP Mainnet/canister/controller/mint/burn/treasury actions or app-store submissions were performed.
