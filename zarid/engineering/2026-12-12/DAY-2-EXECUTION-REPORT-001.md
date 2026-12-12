# Day 2 Execution Report — 001

**Date:** 2026-12-12  
**Branch:** `zarid/complete-release-engineering-20261212`  
**Scope:** Backend provenance, security, webhook integrity, financial mutation paths, remediation design and regression acceptance.  
**Execution mode:** Offline repository/evidence review only. No source-level backend patch or live-system test was performed.

## Executive status

**Day 2: PARTIAL / BLOCKED BY MAINTAINABLE BACKEND SOURCE PROVENANCE AND RUNTIME VERIFICATION.** The local owner-designated Web archive bytes are now independently verified; the current Dropbox revision itself was not re-downloaded/rehashed.

The Day 2 work was advanced as far as the available evidence safely permits. The user-provided Dropbox link was inspected and resolves to `/ZARID/TEMP-TRANSFER-20261212/final-zarid-offline-working.zip`, size **93,469,205 bytes**, matching the recorded expected byte count. Dropbox reports a content hash of `441c585d0a4930670982545c58c868a8788c423ce1d458a46f145fc9453f88d6`; this is Dropbox's content_hash, **not** the owner-provided SHA-256 and must not be compared as if it were SHA-256. The available Dropbox text-fetch route rejects the 93 MB archive because its maximum supported file size is 5 MiB. The execution environment could not establish direct network access to retrieve the binary. Therefore the owner-provided SHA-256 `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d` remains **UNVERIFIED** and the archive was not extracted or inspected in this turn.

The GitHub organization search found three repositories: `geram-icp/geram`, `geram-icp/ZAR`, and `geram-icp/HamiFund`. The current `geram` repository is the engineering/documentation workspace. No exact maintainable Backend source revision matching the archived compiled runtime was established from the available repository evidence. No alternate source repository was assumed.

## Work-package status

| ID | Work package | Status | Evidence / reason |
|---|---|---|---|
| D2.1 | Recover exact maintainable Backend source revision | **BLOCKED** | No matching source revision/repository or source-to-runtime provenance established. |
| D2.2 | Reproducible build in disposable environment | **BLOCKED** | D2.1 prerequisite absent; historical build script reportedly deletes `dist`; destructive build was not run. |
| D2.3 | WebSocket route authorization review | **CONFIRMED STATIC P0; REMEDIATION BLOCKED** | Current owner-designated archive confirms caller-controlled query identity reaches private user-scoped handlers. |
| D2.4 | Gateway webhook signature/replay review | **CONFIRMED STATIC P0; REMEDIATION BLOCKED** | Current owner-designated archive confirms fail-open signature paths, PayFast ITN fail-open and 2Checkout self-credit/wallet mutation findings. |
| D2.5 | P0/P1 remediation and regression tests | **DESIGN ONLY** | Test and repair acceptance matrix prepared; no Backend patch without matching maintainable source. |
| D2.6 | Deposit/withdrawal/transfer/refund/fee trace | **PARTIAL — STATIC TRACE COMPLETE FOR KEY PATHS** | Current archive Spot deposit, withdrawal, order and gateway paths inspected; full runtime/ledger trace remains open. |
| D2.7 | Vendor/provider/legal/geographic constraints | **PARTIAL** | Existing architecture decisions retained; no new provider behavior or legal eligibility is inferred. |

## D2.3 — WebSocket authorization: required remediation contract

Every private route and event must derive identity exclusively from a validated server-side session or authenticated credential. A caller-supplied `userId`, account ID, wallet ID, order owner ID or query/body identity must never establish authorization.

Required controls:
1. Authentication is mandatory before a private socket is accepted; missing, expired, malformed or revoked credentials fail closed.
2. Authorization is checked for every subscription and every sensitive event, not only at connection time.
3. Resource ownership is resolved server-side; client-supplied resource identifiers are selectors, never proof of ownership.
4. Session revocation/expiry terminates or invalidates active private socket access.
5. Origin policy, CSRF/session binding where cookie-authenticated, rate limits, payload validation and bounded reconnect are enforced.
6. Private events disclose only the minimum fields required by the authorized subscriber.
7. Unauthorized, cross-user, expired-session and revoked-session cases produce deterministic denial without leaking resource existence.

Required regression cases:
- no credential; invalid credential; expired credential; revoked session;
- valid session attempting another user's user/profile/wallet/order/deposit/notification/support resource;
- forged `userId` in query, path, body and subscription payload;
- session revoked after connection, then event/subscription attempt;
- repeated reconnect and subscription flooding;
- malformed and oversized event payload;
- valid owner access remains functional.

**Release rule:** client-side socket removal or token transport changes are containment only; they do not close a server-side authorization defect.

## D2.4 — Gateway webhook integrity: required remediation contract

Every financially mutating callback must fail closed if signature configuration, signature header, raw body, timestamp or provider event identity is missing or invalid. No "optional verification" branch may authorize a balance or transaction mutation.

Required controls:
1. Verify provider signature using the provider's documented algorithm and exact raw request bytes before parsing/mutation.
2. Reject missing/invalid signature, wrong merchant/account, wrong amount/currency, invalid transaction reference, stale timestamp and unsupported event state.
3. Verify payment/settlement status server-to-server where the provider contract requires it; never trust callback status alone.
4. Persist provider event ID and a unique operation idempotency key under a database uniqueness constraint before any financial posting.
5. Make duplicate and concurrent callback delivery safe; same event cannot post twice.
6. Use one atomic transaction/state transition for transaction status and ledger journal posting, or a durable outbox/saga with explicit recoverable states. Never mark completed while the customer credit is absent.
7. Keep refunds, chargebacks, reversals and fees as separately traceable, idempotent journal operations.
8. Unknown provider outcome is UNKNOWN/PENDING_RECONCILIATION, not automatic success, failure, refund or reserve release.
9. Reconcile provider settlement records against transaction state, ledger entries, customer liabilities and safeguarded/provider assets.
10. Logs contain correlation IDs and sanitized status only; never signature secrets, raw credentials, payment tokens or unnecessary PII.

Required regression cases:
- missing signature header; missing secret/config; invalid signature; modified raw body;
- wrong merchant, currency, amount or transaction reference;
- stale/replayed event; duplicate delivery; concurrent duplicate delivery;
- callback before local transaction commit; database failure during journal posting;
- provider says paid but local credit fails; local transaction says complete without journal;
- refund/chargeback/reversal repeated or delivered out of order;
- provider timeout/unknown result followed by later settlement;
- reconciliation detects asset/liability or provider/local mismatch.

**Release rule:** no financially mutating gateway handler is accepted until every applicable test passes against the actual provider contract and a non-production environment.

## D2.5 — P0/P1 remediation and test priority

| Priority | Domain | Required outcome | Blocking evidence |
|---|---|---|---|
| P0 | Backend source provenance | Exact source commit, runtime artifact mapping, build inputs and reproducible build | Matching maintainable source and release identity |
| P0 | Private WebSockets | Deny-by-default server auth and per-resource authorization | Current canonical source and route/event inventory |
| P0 | Webhook signatures | Mandatory signature verification and fail-closed behavior | Current canonical gateway handlers and provider contracts |
| P0 | Ledger/credit atomicity | Transaction completion and balanced journal cannot diverge silently | Handler/service/model/ledger source and test DB |
| P0 | Idempotency | Unique operation/event keys, atomic claims and concurrency-safe posting | Schema/index and transaction code |
| P0 | Withdrawal unknown outcome | No unsupported refund/release on ambiguous provider outcome | Provider lifecycle and durable state machine |
| P1 | Refund/chargeback/fees | Reversible, traceable, idempotent journal entries | Source trace and accounting rules |
| P1 | Reconciliation | Customer liabilities match safeguarded/provider/on-chain assets with exception workflow | Data sources and reconciliation jobs |
| P1 | Observability | Sanitized correlation IDs, alerting, queue age and exception metrics | Logging and operations source |

No code was changed. The table is a remediation contract, not evidence that a defect has been fixed.

## D2.6 — Financial mutation trace: required record per operation

For each deposit, withdrawal, transfer, refund, reversal, fee, reward, SPOT trade and provider settlement, the source-level trace must capture:

- Client method/path/event and request fields.
- Authentication, customer identity derivation, role and step-up authorization.
- Handler and validation path.
- Idempotency key source, uniqueness constraint and concurrency behavior.
- Service/model/database rows read and written.
- Transaction boundary, row locks and commit/rollback behavior.
- Ledger journal entries, debit/credit accounts, amount precision and currency.
- External provider request, correlation ID and possible timeout/unknown states.
- State transitions and recovery/reconciliation worker.
- Audit event, sanitized logs, alert and test evidence.

A route or Swagger entry is not proof of a correct financial workflow. No customer balance, ledger or provider state was accessed or changed.

## D2.7 — Provider/vendor/legal boundary

- Binance, KuCoin and XT remain independent Spot liquidity providers; only one Spot provider may be active at a time under the existing architecture decision.
- XT remains conditional on customer-liability/asset reconciliation, independent operational verification, a complete settlement plan and legal/geographic eligibility.
- Provider adapters must not acquire authority over the ZAR treasury or ICP infrastructure.
- No provider switch, real order, deposit, withdrawal, payment, settlement or customer transaction was performed.
- Legal/geographic eligibility and vendor licensing remain UNKNOWN unless supported by jurisdiction- and counterparty-specific evidence.
- Do not infer the exact licensed Core version or merge a major Rust-based vendor architecture into the existing Node runtime without verified provenance and an approved migration plan.

## Next executable sequence

1. Obtain the exact Web ZIP bytes through an authorized binary-access route; independently compute SHA-256 and verify ZIP integrity before extraction.
2. Locate the exact maintainable Backend source revision and prove its relationship to the compiled runtime.
3. Map source paths and line ranges for WebSocket routes, gateway callbacks, ledger mutations and provider state machines.
4. Build a disposable pinned toolchain/database test environment only after source provenance and safe build behavior are proven.
5. Implement and test P0 fixes in a dedicated source branch; do not patch compiled `dist` as a substitute for source.
6. Update each finding to CONFIRMED, NOT REPRODUCED or UNKNOWN against the canonical archive, with test logs.

## Safety and closeout

- No Production/server/database/customer/provider transaction/Mainnet/store action was performed.
- No backend source or compiled runtime was modified.
- No destructive clean/build command was run.
- No secrets or customer data were added to GitHub.
- **Day 2 is not complete and no release-readiness claim is made.**

## Addendum — owner-designated working archive revalidated and backend paths inspected

This addendum supersedes the earlier statement in this report that the Web archive bytes were unavailable. The exact local `final-zarid-offline-working.zip` is now present in the inspection runtime: 93,469,205 bytes; independently recomputed SHA-256 `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d`; `unzip -t` PASS. The current Dropbox revision was not independently downloaded/rehashed in this step.

The backend under `opt/zarid-deploy/backend/` was extracted read-only. Inventory shows 215 TypeScript files outside `dist/`, only 2 under `backend/src/`, 1,940 compiled JavaScript files under `dist/`, including 1,617 compiled API route files and 39 compiled service files. The archive does not provide matching TypeScript route sources for the compiled route tree. `node_modules` is absent. No clean/build/test command was run.

Static review confirmed release-blocking findings: (1) private `/api/user` WebSocket identity can be selected through query `userId` when route metadata omits `requiresAuth`; notifications are then queried for that identity; (2) SPOT deposit sets status COMPLETED before calling a wallet-credit helper without its required idempotency key; (3) the non-auto-approved Spot withdrawal path has a COMPLETED debit but returns “pending approval”, while admin handlers accept only PENDING; (4) Spot orders are submitted to the external provider before local reserve/debit; (5) wallet/transaction money fields use DOUBLE; and (6) idempotency uses JSON-text LIKE lookup before wallet lock without a dedicated unique operation record.

Full evidence, paths, line ranges, impact and acceptance criteria are in [Backend Day 2 review 001](backend/D2-BACKEND-SECURITY-FINANCIAL-REVIEW-001.md). This remains static archive review, not runtime verification. D2.1/D2.2 remain BLOCKED by source provenance; D2.4 gateway callback review remains open; no source patch or test execution is claimed.

## Addendum — fiat gateway callback review

The gateway review is complete at the static inspection level. See [Gateway Webhook Review 001](backend/D2-GATEWAY-WEBHOOK-REVIEW-001.md). The archived backend contains 15 fiat gateway directories, 12 webhook handlers and 15 verify handlers. P0 findings include 2Checkout verify/webhook signature bypass and direct wallet mutation, optional signature acceptance in Adyen/Authorize.Net/Paysafe, PayFast proceeding after failed PayFast ITN validation, and Paytm direct wallet mutation without local expected amount/currency comparison. Adyen also updates transaction status before its separate wallet-credit transaction; Paystack reconstructs JSON rather than using preserved raw request bytes. This is static review only; provider sandbox tests were NOT RUN. D2.4 is confirmed P0/open; D2.1/D2.2 remain blocked by source provenance.
