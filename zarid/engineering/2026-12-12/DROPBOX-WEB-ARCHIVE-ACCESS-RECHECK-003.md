# Dropbox Web Archive Access Recheck — 003

Date: 2026-12-12  
Target: owner-designated `final-zarid-offline-working.zip`  
Status: LINK/METADATA VERIFIED; RAW BYTE TRANSFER BLOCKED

## 1. Canonical file identity

- Dropbox path: `/ZARID/TEMP-TRANSFER-20261212/final-zarid-offline-working.zip`
- File ID: `id:kIZCvYI8sRkAAAAAAAAAFw`
- Revision: `6626b012560fa1b68346a`
- Size: 93,469,205 bytes (89.14 MB)
- MIME: `application/zip`
- Server modified: `2026-12-12T07:46:20Z`
- Dropbox content hash: `441c585d0a4930670982545c58c868a8788c423ce1d458a46f145fc9453f88d6`
- Shared link metadata: public audience, view access, download allowed, not password protected.
- Temporary single-use download URL generation: successful (900-second expiry). The URL is intentionally not recorded in this repository because it is a bearer credential.

## 2. Transfer attempt

The connector successfully resolved the shared link, confirmed the file ID/path/revision/size and generated a single-use download URL. The container download utility rejected the URL because it had not been opened through the web browsing surface. Opening that single-use bearer URL first would consume it, so it was not exposed to a preview/unfurl request. No bytes were written to the inspection workspace by this attempt.

Dropbox's `content_hash` is not SHA-256 and cannot be substituted for an independently computed archive SHA-256.

## 3. Verification boundary

- Shared link identity and permissions: VERIFIED.
- Dropbox revision and byte size: VERIFIED.
- Exact raw bytes in current inspection environment: NOT AVAILABLE.
- SHA-256 of this exact Dropbox revision: NOT VERIFIED in this attempt.
- ZIP integrity, entry inventory, path safety and source inspection of this exact revision: NOT RUN.
- Prior SHA-256/inventory reports for same filename and byte count do not prove this revision is byte-identical.

## 4. Next safe action

Use an authorized file attachment or a supported raw-byte transfer path that places the exact archive bytes in the inspection workspace. Then independently compute SHA-256, compare against the owner-designated hash, run ZIP integrity and safe-inventory checks, preserve the original, and inspect only an isolated working copy.

## 5. Safety

No Dropbox sharing settings were changed. No archive content was modified. No production/server/database/customer/provider/Mainnet/store action was performed. No source patch or release readiness is claimed.
