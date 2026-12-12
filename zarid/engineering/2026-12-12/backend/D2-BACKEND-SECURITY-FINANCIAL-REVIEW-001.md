# ZARID Backend — Day 2 source, security and financial-path review 001

**Date:** 2026-12-12  
**Branch:** `zarid/complete-release-engineering-20261212`  
**Input archive:** `final-zarid-offline-working.zip`  
**Status:** STATIC REVIEW — P0 RELEASE BLOCKERS CONFIRMED IN ARCHIVE; NOT RUNTIME-VERIFIED  
**Execution mode:** Offline, read-only archive inspection. No application source was changed.

## 1. Archive identity and evidence boundary

- Exact file size: **93,469,205 bytes**.
- Independently recomputed SHA-256: `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d`.
- `unzip -t`: PASS.
- The archive's earlier safe-inventory report records 53,159 entries, 181,587,844 uncompressed bytes, and no duplicate names, traversal paths, symlinks, encrypted entries or nested-archive candidates. That inventory was reused; this report did not repeat the full archive-wide scan.
- Backend extraction for this review was performed into a separate read-only inspection directory. The original ZIP was not modified.
- This proves the identity and integrity of the local archive bytes inspected. It does **not** independently prove that the current Dropbox object is byte-for-byte identical, nor does it identify the live Production release.

## 2. Backend source-to-Dist provenance

Inspected root: `opt/zarid-deploy/backend/`.

| Evidence | Observed |
|---|---:|
| TypeScript files outside `dist/` | 215 |
| TypeScript files under `backend/src/` | 2 |
| Compiled JavaScript files under `backend/dist/` | 1,940 |
| Compiled API route JavaScript files under `dist/src/api/` | 1,617 |
| Compiled service JavaScript files under `dist/src/services/` | 39 |
| `node_modules/` in archive | Absent |
| Backend Git metadata | Absent |

The two TypeScript files under `backend/src/` are `src/index.ts` and `src/utils/redis.ts`. The current `tsconfig.json` includes `src/**/*.ts`, `types/**/*.ts`, `models/**/*.ts`, `utils/**/*.ts` and root `*.ts`; it does not provide TypeScript source corresponding to the 1,617 compiled API route files. The archive therefore does not establish a maintainable source tree capable of regenerating the complete compiled route tree.

The package scripts define `build: tsc -p tsconfig.json --noEmit false`; `bundle` runs `clean && build && minify`; and `clean` recursively removes `dist/`. **No clean, build, bundle, install, migration or runtime command was executed.** Until exact source-to-Dist provenance and recovery are proven, deleting or replacing `dist/` is prohibited.

No valid TypeScript/lint/Jest/build result is claimed. Dependencies are absent, and no backend test files matching `*.test.ts`, `*.spec.ts`, `*.test.js` or `*.spec.js` were found outside `dist/` in the targeted source-tree count.

**Status:** 1.5.3–1.5.10 / 20.2 — **BLOCKED**. The compiled artifacts are inspectable evidence, not a substitute for maintainable source or reproducible build provenance.

## 3. Confirmed static P0 findings

### BE-WS-001 — Unauthenticated WebSocket identity can be selected by the caller

**Priority:** P0  
**Affected paths:**
- `dist/src/handler/Websocket.js`, lines 95–124.
- `dist/src/api/user/index.ws.js`, lines 6–24.
- `dist/src/api/finance/deposit/spot/index.ws.js`, lines 26–46.
- `dist/src/api/exchange/order/index.ws.js`, lines 417–456.
- `dist/src/api/(ext)/ecosystem/deposit/index.ws.js`, lines 22–55.

**Evidence:** The dispatcher runs rate limiting, authentication and the role gate only inside `if (metadata.requiresAuth)`. In the other branch it upgrades the socket with `user.id = req.query.userId || makeUuid()` and assigns role `user` whenever a query `userId` exists. The `/api/user` route has empty metadata (`metadata = {}`) and queries notifications using `user.id`, then sends those notifications to the socket registered under that same ID. The SPOT deposit, exchange order and ECO deposit sockets also omit explicit `requiresAuth: true` metadata and consume the resulting `user.id`; the exchange-order handler's comparison of `user.id` and payload `userId` does not restore authentication because both can be caller-selected.

**Impact:** A caller able to connect to the private `/api/user` socket may select another user's ID and receive notifications belonging to that identity. Other affected sockets expose user-scoped transaction/order/deposit monitoring or trigger user-scoped processing. This is a server-side authentication-boundary failure, not a client URL-format issue.

**Acceptance:** Private sockets must fail closed unless identity comes from a validated server-side session/credential. Public market-data sockets must be explicitly allowlisted. Reject caller-supplied identity for authorization; authorize each subscription and event against the authenticated principal; test forged IDs, cross-user access, expired/revoked sessions and reconnects.

**Validation limit:** Static source evidence only. No live socket, customer data or external endpoint was accessed.

### BE-SPOT-DEP-001 — SPOT deposit is marked COMPLETED before a wallet credit that deterministically rejects the call

**Priority:** P0  
**Affected paths:**
- `dist/src/api/finance/deposit/spot/index.ws.js`, lines 360–368.
- `dist/src/api/finance/utils.js`, lines 303–312.
- `dist/src/utils/spot.js`, lines 10–22.

**Evidence:** The verifier first calls `updateTransaction(... status: "COMPLETED" ...)`. That helper performs a standalone `transaction.update` without sharing a transaction boundary with the subsequent wallet credit. The verifier then calls `updateSpotWalletBalance(userId, currency, amount, fee, "DEPOSIT")` without an idempotency key. The helper explicitly throws `idempotencyKey is required for updateSpotWalletBalance` when that argument is absent. Thus the archived call path marks the deposit completed and then fails before `walletService.credit` can run.

**Impact:** The transaction can be left in a completed state without the corresponding wallet credit. A subsequent verification sees the completed status and exits early, so this is not safely self-healing.

**Acceptance:** Persist the verified provider event, operation state and wallet/ledger posting atomically (or through a durable recoverable operation/saga); pass a deterministic provider-scoped idempotency key; never mark POSTED/COMPLETED before the financial posting commits; test crash/failure between each transition, duplicate event and reconciliation recovery.

**Validation limit:** The static call mismatch is directly visible. No exchange/provider request or financial operation was performed.

### BE-SPOT-WD-001 — Withdrawal approval state does not match the transaction state

**Priority:** P0  
**Affected paths:**
- `dist/src/api/finance/withdraw/spot/index.post.js`, lines 187–245 and 253–255, 483–492.
- `dist/src/services/wallet/WalletService.js`, lines 240–275.
- `dist/src/api/admin/finance/wallet/[id]/withdraw/approve.post.js`, lines 58–67.
- `dist/src/api/admin/finance/wallet/[id]/withdraw/reject.post.js`, lines 71–80.

**Evidence:** The withdrawal handler debits the wallet inside a database transaction before evaluating the approval setting. `walletService.debit` writes the wallet balance and creates a transaction with status `COMPLETED`. When `withdrawApprovalEnabled` is false, the handler returns the message “Withdrawal request submitted and pending approval” but does not change the stored status to `PENDING`. Both Admin approve and reject handlers require status exactly `PENDING` and otherwise reject the operation.

**Impact:** In this configuration the customer-facing response says approval is pending, while the stored transaction is already completed and the balance already debited; the normal Admin approve/reject endpoints cannot process it as pending. The debit can therefore become operationally stranded or unreviewable through the intended workflow.

**Acceptance:** Model withdrawal intent, reservation, approval and provider submission as explicit states. Create a PENDING operation with funds reserved (not posted as a completed withdrawal) until approval; approve/reject transitions must be atomic, idempotent and audited; rejection must release the reservation through a linked operation. Add tests for both setting values and verify admin queue visibility.

### BE-SPOT-ORD-001 — External Spot order is submitted before funds are reserved or debited

**Priority:** P0  
**Affected path:** `dist/src/api/exchange/order/index.post.js`, lines 180–219 and subsequent debit/posting block.

**Evidence:** The handler reads wallet balances and checks sufficiency, then calls `exchange.createOrder` and fetches the provider order. Only after the external order exists does it open a database transaction and call `walletService.debit`. No local reserve/hold or locked-balance check precedes provider submission.

**Impact:** Concurrent requests can pass the same preflight balance check before either debit commits. A provider order can also be created while the subsequent local database transaction/debit fails, leaving an external order without a corresponding local reservation/operation record. Provider timeouts and DB failures can create UNKNOWN/orphan outcomes.

**Acceptance:** Persist a durable local order intent and atomically reserve funds before external submission. Persist provider submission state and reference; on timeout, retain UNKNOWN and reconcile with the provider before retry, release or refund. Test concurrency, crash after reserve, timeout after provider acceptance, DB failure after submission, partial fill, cancel race and recovery.

### BE-FIN-001 — Money-bearing models use binary floating-point DOUBLE

**Priority:** P0  
**Affected paths:**
- `models/finance/wallet.ts`, lines 60–73.
- `models/finance/transaction.ts`, lines 210–222.
- Related currency, walletData, deposit/withdraw method and admin-profit models also declare DOUBLE fields.

**Evidence:** Wallet `balance` and `inOrder`, Transaction `amount` and `fee` are declared as `DataTypes.DOUBLE`. Financial calculations in the inspected runtime also use JavaScript `Number`, `parseFloat`, multiplication and `toFixed`.

**Impact:** Binary floating-point storage/arithmetic is unsuitable as the authoritative representation for money and can introduce precision/rounding discrepancies across postings, fees, balances and reconciliation.

**Acceptance:** Use integer minor units or exact decimal storage/arithmetic with explicit per-asset precision and rounding rules. Define migration/backfill and reconciliation controls before any schema change; do not mutate a live database in this phase.

### BE-IDEM-001 — Idempotency relies on a JSON-text LIKE lookup and a pre-lock read

**Priority:** P0/P1  
**Affected path:** `dist/src/services/wallet/WalletService.js`, lines 89–107 and 240–253.

**Evidence:** `checkIdempotency` searches transaction metadata using `Op.like` against a JSON text pattern. The debit flow performs this check before obtaining the wallet row lock. The transaction model stores the key inside a TEXT metadata field; the inspected model does not define a dedicated unique operation/idempotency constraint.

**Impact:** This does not satisfy durable scoped uniqueness or request-fingerprint semantics. Concurrent operations can both observe “not found” before either has committed unless a surrounding caller has already serialized them; LIKE matching is not a robust identity constraint. Some operation keys are also constructed from only user/currency/amount, which can collide with later legitimate operations.

**Acceptance:** Add a durable operation record with a database unique constraint on scope + idempotency key, canonical request fingerprint, stable replay result, changed-payload conflict and retention policy. The uniqueness claim and operation creation must be atomic before external side effects.

## 4. Financial model and API notes

- The Spot deposit POST creates a PENDING transaction with amount 0 and metadata containing currency, chain and caller-supplied transaction reference. Its duplicate lookup is a separate read before the create operation; no atomic operation claim is visible in that handler.
- Spot withdrawal constructs its idempotency key from user ID, currency and amount only; it omits address, chain, request ID and a unique operation identifier. This can collide with a later legitimate withdrawal of the same amount.
- The withdrawal provider error branch credits a refund after an external error. The provider outcome must be treated as UNKNOWN when a timeout/network error cannot prove non-execution; refunding an unknown external outcome is unsafe. This requires provider-specific reconciliation before any refund.
- This review does not certify gateway callbacks, complete ledger behavior, provider settlement, KYC/AML, or deployed authorization. Those remain open.

## 5. Work-package status against the Master Register

| Register | Status | Evidence / reason |
|---|---|---|
| 1.1 Web archive identity | VERIFIED for local archive bytes | Size + SHA-256 independently match; ZIP integrity PASS. |
| 1.1 Mobile current Dropbox object | PARTIAL | Dropbox metadata/size match existing record; current Dropbox bytes were not downloaded/rehashed in this session. |
| 1.5 Backend Source/Dist provenance | BLOCKED | Compiled route tree lacks matching TypeScript route sources; deployed version/commit remains unknown. |
| 4.5 WebSocket security | P0 CONFIRMED STATIC | Caller-controlled query identity reaches user-scoped handlers. |
| 5.1–5.4 Ledger/idempotency | P0 BLOCKERS | DOUBLE money fields, non-durable LIKE idempotency, non-atomic Spot deposit and withdrawal state mismatch. |
| 6.3 Deposit/withdrawal | P0 BLOCKERS | Spot deposit credit call fails after status completion; withdrawal approval state mismatch. |
| 7.3–7.4 Spot orders | P0 BLOCKER | Provider submission precedes local reserve/debit. |
| 20.2 Build/CI | BLOCKED | Exact source-to-Dist provenance and dependency/toolchain verification are absent; no build was run. |
| 21 Test evidence | NOT RUN / BLOCKED BY TOOLCHAIN | No valid backend build/test environment or provider sandbox was used. |

## 6. Required remediation order

1. Recover and authenticate the exact maintainable backend source revision corresponding to this compiled runtime; establish build provenance without deleting `dist/`.
2. Fix private WebSocket authentication at the dispatcher/route metadata boundary and add cross-user regression tests.
3. Rebuild Spot deposit as a durable idempotent atomic posting workflow.
4. Redesign withdrawal approval/reservation and UNKNOWN provider outcome handling.
5. Introduce durable operation-level idempotency and exact money representation.
6. Rework Spot order lifecycle to reserve locally before provider submission and reconcile all unknown outcomes.
7. Only then run disposable non-production integration/concurrency/recovery tests and independent review.

## 7. Governance cross-branch note

The active engineering branch and issue #3 identify `final-zarid-offline-working.zip` and `zarid-mobile-offline-working.zip` as the owner-designated working baselines, superseding the former ZIPs for this engineering scope. The default `main` branch decision log still contains an older archive-baseline statement. This review follows the later owner-designated transition recorded on the active engineering branch; the default-branch documentation discrepancy remains to be harmonized in a separately reviewed documentation change. No baseline is silently substituted.

## 8. Safety and release decision

- No source file, package manifest, schema, database, customer wallet, provider account, ICP canister or Production service was changed.
- No deployment, restart, migration, payment, withdrawal, transfer, exchange order, Mainnet operation or app-store submission was performed.
- No valid backend build or runtime test is claimed.
- **Decision: NOT RELEASE READY. All listed P0 findings remain OPEN.** Client-side containment cannot close these server-side defects.

## Addendum 1 — the archived WalletService is not a general double-entry ledger

### BE-LEDGER-001 — No general journal/accounting ledger is evidenced for customer financial postings

**Priority:** P0  
**Paths:**
- `models/finance/`: the archived finance model set contains `wallet.ts`, `transaction.ts`, `walletData.ts`, `walletPnl.ts`, `currency.ts`, `depositGateway.ts`, `depositMethod.ts`, `withdrawMethod.ts` and `adminProfit.ts`; no general `account`, `journal`, `journalEntry` or financial operation model is present in this scoped model directory.
- `dist/src/services/wallet/WalletService.js`, lines 186–238 and 240–300.
- `dist/src/services/wallet/LedgerService.js`, lines 18–49 and 108–114.
- `models/ext/ecosystem/ecosystemPrivateLedger.ts`.

**Evidence:** The WalletService credit/debit paths lock a wallet, update its single `balance` field, create one `transaction` row and write an audit log. They do not create a balanced debit/credit journal across owned ledger accounts. The only model named `ecosystemPrivateLedger` stores a single `offchainDifference` per wallet/index/currency/chain/network; the compiled `LedgerService` updates that difference and its `reconcileLedger` method only calculates/logs a discrepancy and returns `adjusted: false`. It is an ecosystem on/off-chain difference tracker, not a general double-entry financial ledger. Its `offchainDifference` field is also DOUBLE.

**Impact:** The archived financial core cannot demonstrate the Master Register's requirements for a Chart of Accounts, balanced journals, separate customer liabilities/safeguarded assets/treasury/provider balances, immutable postings, linked reversals, or journal-level reconciliation. Transaction history plus mutable wallet balance and an audit log are not equivalent to double-entry accounting.

**Acceptance:** Introduce a versioned general ledger domain with a Chart of Accounts, asset/currency-specific balanced journals, immutable entries, unique operation-to-journal posting, atomic operation/status/outbox commit, linked reversal/adjustment journals, exact money representation, and reconciliation across wallet/customer liability, safeguarded assets, treasury, banks, providers and on-chain assets. Wallet balances must become rebuildable projections, not the accounting authority. No live schema migration is authorized in this phase.

**Validation limit:** This is a static archive/model inventory finding. It does not assert what an external accounting system or live deployment may separately provide; no such integration is evidenced in this archive review.
