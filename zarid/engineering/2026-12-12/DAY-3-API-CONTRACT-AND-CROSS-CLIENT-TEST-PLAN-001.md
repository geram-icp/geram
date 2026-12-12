# Day 3 API Contract and Cross-Client Test Plan — 001

**Date:** 2026-12-12  
**Branch:** `zarid/complete-release-engineering-20261212`  
**Status:** CONTRACT / TEST PLAN ONLY — IMPLEMENTATION BLOCKED BY CANONICAL SOURCE ACCESS  
**Scope:** ZARID Web, Android, iOS, shared Backend API, session/authentication and financial operation boundaries.

## 1. Purpose and evidence boundary

This plan turns the approved target architecture, Cross-Client Readiness Matrix 001 and P0 Security and Financial Remediation Specification v1.0 into a repeatable API inventory and contract-verification work package.

It does not claim that current client callsites have been re-enumerated against the latest Dropbox revisions, that a backend implementation exists, or that any test has run. The current Dropbox revisions have matching filenames and byte sizes, but exact byte equivalence to previously inspected archives has not been recomputed in this session. Backend source/runtime provenance remains unresolved.

No source patch, build, database access, provider transaction, production action or Mainnet operation is authorized by this plan.

## 2. Contract authority and boundaries

1. Backend is authoritative for identity, authorization, operation creation, operation state, balances, pricing, fees, order status and entitlements.
2. Web, Android and iOS use one versioned API contract. Platform-specific transport details must not change financial semantics.
3. A client request, accepted command, pending intent, provider response or wallet display is not proof of a posted financial fact.
4. Financial success is reported only after the authoritative operation and balanced journal reach the documented posted state.
5. The ledger is the financial source of truth; wallet balances are rebuildable projections.
6. Unsupported or unverified financial actions remain disabled in all clients and are rejected by the server.
7. HamiFund Motoko/ICP remains a separate system boundary. Integration, if later approved, must use a versioned adapter contract; HamiFund is not a substitute for ZARID's missing Node/TypeScript source.

## 3. API inventory record schema

Create one record for every HTTP endpoint, WebSocket route/event, background poll, upload, callback-facing client endpoint and financial mutation callsite.

| Field | Required evidence |
|---|---|
| inventory_id | Stable identifier, e.g. API-WEB-0001 / API-ANDROID-0001 / API-IOS-0001 |
| client | Web / Android / iOS / shared |
| source_location | Exact source path and line range in the verified archive |
| transport | HTTP method/path, WebSocket route/event, or other transport |
| contract_version | Explicit API version or documented legacy status |
| authentication | Cookie/session/bearer/CSRF requirements; never infer from UI |
| identity_source | Server-validated principal; client IDs are selectors only |
| authorization | Role, permission, resource ownership and step-up requirements |
| request_schema | Required/optional fields, types, bounds, canonicalization |
| response_schema | Stable operation/resource IDs, state, timestamps and data |
| error_contract | Canonical code, retryability, safe message and correlation ID |
| idempotency | Scope, key source, request fingerprint and duplicate semantics |
| financial_effect | None / read-only / reserve / post / reverse / release / unknown |
| retry_policy | Safe methods, retry conditions, backoff and unknown-outcome behavior |
| parity_status | MATCH / CLIENT_DRIFT / BACKEND_UNKNOWN / UNSUPPORTED |
| evidence | Test ID, fixture, result, artifact/build identity |
| owner_status | OPEN / BLOCKED / VERIFIED / REJECTED |

No endpoint may be marked MATCH until all three client contracts and the backend implementation are checked against the same schema and behavior.

## 4. Canonical request and response rules

### 4.1 Common request metadata

For operations that may mutate state, require:
- `request_id` or equivalent unique request identifier.
- `correlation_id` propagated through handler, service, provider adapter, outbox/inbox and audit trail.
- `idempotency_key` scoped to authenticated principal, operation family and account/asset.
- Explicit API version and content type.
- Authenticated identity from server-validated session/credential; never accept caller-supplied identity as authority.

The server stores a canonical request fingerprint. Same key + same fingerprint resolves to the original operation. Same key + different fingerprint returns a conflict.

### 4.2 Common operation response

Every asynchronous or financially meaningful operation should return:
- immutable `operation_id`;
- `operation_type`;
- explicit `status`;
- `created_at` and `updated_at`;
- `correlation_id`;
- safe error/failure code where applicable;
- reconciliation indicator where applicable;
- resource reference only when authorized for the caller.

Do not return a fabricated order ID, timestamp-derived ID, client-generated transaction ID or optimistic POSTED/COMPLETED status.

### 4.3 State semantics

The shared state vocabulary is:
`CREATED`, `VALIDATED`, `RESERVED`, `SUBMITTED`, `PROCESSING`, `CONFIRMED`, `POSTED`, `FAILED`, `REJECTED`, `UNKNOWN`, `RECONCILIATION_REQUIRED`, `REVERSED`, `CANCELLED`.

Only states supported by the actual workflow should be exposed. State transitions are server-owned and validated. UNKNOWN is not equivalent to FAILED and must not trigger automatic refund, reserve release or duplicate submission.

## 5. Cross-client acceptance matrix

| Test family | Web | Android | iOS | Shared backend acceptance |
|---|---|---|---|---|
| Login/session | Required | Required | Required | Same principal/session contract, expiry, rotation, revocation and logout |
| Concurrent refresh | Required | Required | Required | Single effective rotation; no refresh-token replay race |
| CSRF/origin | Required | Platform policy | Platform policy | Cookie-authenticated mutation protected; origin policy enforced |
| Role/resource auth | Required | Required | Required | Server-side deny-by-default; cross-user resource access denied |
| Private WebSocket | Required if used | Required if used | Required if used | Authentication before accept; per-event authorization; revocation enforced |
| Read-only wallet | Required | Required | Required | Projection labelled as display data; no client balance authority |
| Deposit | Disabled until verified | Disabled until verified | Disabled until verified | Signature, event replay, amount/currency/account and atomic journal |
| Withdrawal | Disabled until verified | Disabled until verified | Disabled until verified | Reserve/approval/provider lifecycle; UNKNOWN reconciliation; no unsupported refund |
| Internal transfer | Disabled until verified | Disabled until verified | Disabled until verified | Atomic debit/credit, ownership and idempotency |
| Spot order | Disabled until verified | Disabled until verified | Disabled until verified | Reserve-before-submit, fills/fees/partial fills/cancel/UNKNOWN recovery |
| ECO/on-chain deposit | Disabled | Disabled | Disabled | Chain finality, ownership, idempotency and ledger credit; Mainnet authorization separate |
| Investment/RWA/MLM | Disabled until domain gates pass | Disabled until domain gates pass | Disabled until domain gates pass | Eligibility, legal/accounting controls and approved ledger posting |

## 6. Required automated and integration test groups

### CT-01 — Contract/schema compatibility
- Validate every client request against the versioned schema.
- Validate response schema, required fields, enum values and canonical errors.
- Detect undocumented fields, nullable/type drift and incompatible enum changes.
- Verify API version negotiation and deprecation behavior.

### CT-02 — Authentication/session
- Missing, malformed, expired and revoked credentials.
- Login, logout, refresh, concurrent refresh and replay.
- CSRF and origin checks for cookie-authenticated mutations.
- Role changes and session revocation while a client remains active.

### CT-03 — Authorization
- Forged user/account/wallet/order/ticket IDs in query, path, body and subscription payload.
- Cross-user and cross-account read and mutation attempts.
- Unknown admin routes and missing permission metadata.
- Valid owner access remains functional.

### CT-04 — Idempotency and concurrency
- Same key + same payload returns stable operation identity/result.
- Same key + different payload returns conflict.
- Concurrent identical requests produce one operation and at most one journal posting.
- Database uniqueness/transaction boundary prevents check-then-insert races.
- Retried client request after timeout resolves existing operation; it does not blindly submit a second provider action.

### CT-05 — Financial invariants
- Every posted journal balances by asset/currency.
- No negative available balance without an approved credit facility.
- Available/reserved/frozen/pending projections reconcile to ledger.
- Journal entries are immutable; corrections use linked reversals/adjustments.
- A single operation cannot post twice.
- Amounts and fees use integer minor units or exact decimal arithmetic.

### CT-06 — Provider/webhook lifecycle
- Missing/invalid signature and missing configuration fail closed.
- Raw-body mutation, wrong merchant/account, amount, currency or reference are rejected.
- Duplicate, concurrent, replayed and out-of-order events are safe.
- Provider timeout after remote success becomes UNKNOWN/reconciliation, not automatic refund or retry.
- Database failure between event acceptance and posting is recoverable.
- Refund, chargeback and reversal are distinct idempotent operations.

### CT-07 — Spot lifecycle
- Funds are durably reserved before provider submission.
- Provider timeout/unknown response does not create an untracked order or release funds.
- Partial fills, actual filled quantity, fees, cancel races and expiry are reconciled.
- Requested amount is never substituted for actual fill.
- Provider switch requires liability/order/fill/fee/settlement reconciliation and separate approval.

### CT-08 — Recovery and reconciliation
- Outbox/inbox retry, duplicate delivery, dead-letter and replay behavior.
- Worker restart at every durable state boundary.
- Provider/local transaction mismatch and asset/liability breaks create actionable exceptions.
- Rebuild wallet projections from ledger and compare results.
- Unknown operations remain visible until resolved.

## 7. Test execution evidence required

Each executed test record must include:
- test ID and exact scenario;
- source commit and archive SHA-256;
- backend/client build identity and toolchain versions;
- disposable environment identity (no customer or production data);
- fixture and sanitized request/response;
- expected versus actual result;
- database/ledger invariant assertions where applicable;
- logs with secrets and unnecessary PII removed;
- PASS / FAIL / BLOCKED, with reason;
- artifact hash and reviewer.

A test plan, test function name or static assertion is not a test execution result.

## 8. Work package status and exit criteria

| ID | Work package | Current status | Exit criteria |
|---|---|---|---|
| D3.1 | Recover exact canonical Web/Mobile bytes and recompute hashes | BLOCKED | Exact bytes, matching owner digest, safe ZIP inventory |
| D3.2 | Enumerate all client API callsites | BLOCKED | Complete source path/line inventory for Web/Android/iOS |
| D3.3 | Recover exact maintainable Backend source and build provenance | BLOCKED | Source revision maps to runtime; reproducible disposable build |
| D3.4 | Produce OpenAPI/event contract and parity diff | NOT STARTED | Contract generated from verified source and compared across clients |
| D3.5 | Implement and run contract/auth/idempotency tests | NOT STARTED | Test evidence from non-production isolated environment |
| D3.6 | Verify financial lifecycle and reconciliation | NOT STARTED | All P0 financial tests pass; no unresolved P0/P1 findings |
| D3.7 | Update release gates and independent review | OPEN | Evidence-backed gate decision and separate owner approval |

## 9. Current release decision

Web, Android, iOS and unified ZARID remain **NOT RELEASE READY**. This document is a contract/test plan, not an implementation or verification claim. SPOT/ECO deposit, withdrawal, investment/RWA and MLM financial actions remain disabled until their server-side controls and domain gates are proven.

No Production server, database, customer funds, payment provider, Spot provider, Mainnet/canister/controller/mint/burn/treasury or app-store operation was performed or authorized.
