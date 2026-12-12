# ZARID Web — Day 1 archive verification and focused remediation report

**Date:** 2026-12-12  
**Branch:** `zarid/complete-release-engineering-20261212`  
**Status:** STATIC REMEDIATION PARTIAL — NOT RELEASE READY

## Canonical archive identity

- File: `final-zarid-offline-working.zip`
- Exact size: **93,469,205 bytes**
- Independently recomputed SHA-256: `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d`
- ZIP integrity: PASS
- Inventory: **53,159 entries**, 181,587,844 uncompressed bytes
- Duplicate names: 0; unsafe/traversal paths: 0; symlinks: 0; encrypted entries: 0; nested-archive candidates: 0
- Original archive preserved unchanged; all edits were made in a separate extracted working copy.

## Changes in isolated working copy

Seven files were changed:

1. `i18n/config.ts` — constrain configured locales to the only bundled catalogs (`en`, `fa`) and use deterministic fallback.
2. `i18n/loader.ts` — remove 88 static imports that referenced absent locale files; retain the two present catalogs.
3. `middlewares/auth.ts` — unknown admin routes inherit the global `/admin` permission instead of becoming implicitly accessible; dynamic route literals are regex-escaped; successful session refresh continues through the normal authorization flow and applies the refreshed cookie to the resulting response.
4. `next.config.js` — add baseline security response headers: `nosniff`, same-origin framing, strict-origin referrer policy, and production-only HSTS.
5. `app/[locale]/(dashboard)/admin/crm/user/page.tsx` — remove browser localStorage bearer-token retrieval from CSV export and use cookie credentials.
6. `lib/websocket-manager.ts` — normalize relative WebSocket URLs and remove token-like query parameters.
7. `utils/ws.ts` — apply equivalent WebSocket URL normalization and token-query stripping.

The original archive was not modified. The patch is a reviewable candidate only; it has not been applied to a production deployment.

## Focused validation

- `unzip -t`: PASS.
- `node --check next.config.js`: PASS.
- JSON parsing for `messages/en.json`, `messages/fa.json`, and `middlewares/permissions.json`: PASS.
- Locale loader references exactly the two existing catalogs: PASS.
- Permission map: 162 route entries.
- Static assertions for admin fallback, continued authorization after token refresh, and cookie application: PASS.
- CRM export no longer reads `localStorage.getItem("token")`: PASS.
- WebSocket token-query stripping assertions: PASS.
- Repository-wide Web TS/TSX scan for `localStorage.getItem("token")`: no matches.

## Unresolved blockers

- Full TypeScript, ESLint, Vitest and Next.js production build were not verified: `node_modules` is absent and pnpm is unavailable. A global TypeScript invocation without project dependencies produced dependency/JSX type errors and is not accepted as a valid build result.
- Static local-import audit found 30 unresolved references across the workset, including runtime-relevant missing modules: `lib/token/access-token`, forgot/reset password forms, ICO token-release store/list/step components, and gateway `ApiKeyForm`. No stubs were fabricated; authoritative source recovery is required.
- The backend source/runtime provenance, private WebSocket server authorization, payment callback integrity, ledger atomicity and financial state-machine correctness are not proven by this client-only review.
- SPOT and ECO deposit actions remain fail-closed in the Web UI pending backend verification.
- No standalone Mobile project is included in this Web archive.

## Artifact identity

- Review patch ZIP SHA-256: `00d7435bc29461460e955e7ba1fc1d487c2b8cb7e866146b798556dfa9ff2791`
- Local review artifacts: `ZARID-WEB-DAY1-PATCH.zip` and `ZARID-WEB-DAY1-REPORT.md` (the latter is this report's companion copy).
- The GitHub engineering workspace stores this evidence; it is not asserted to be the product's source-code repository.

## Safety and release decision

No Production server, database, deployment, restart, customer wallet, payment, provider transaction, Mainnet operation or app-store submission was touched. No release-readiness claim is made. Web static remediation is **PARTIAL**; full build/test and backend/financial/security gates remain open.
