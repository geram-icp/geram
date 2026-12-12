# ZARID Day 2 — Backend and Financial Integrity Audit

Date: 2026-12-12  
Source archive: `final-zarid-offline-working.zip`  
Archive SHA-256: `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d`  
Scope: read-only audit of the supplied backend archive; no production systems or financial records accessed.

## Executive result

**Status: BLOCKED — source restoration and financial-integrity remediation required before release.**

The archive contains 1,940 compiled backend JavaScript files, but only two TypeScript files under `backend/src/`. The backend runtime is therefore not available as a complete, maintainable source tree. The top-level `backend/src/index.ts` is itself obfuscated/minified. No safe, reproducible source-level repair can be made from this archive alone.

## Verification performed

- ZIP integrity and archive provenance were previously verified; the original archive remains untouched.
- Extracted the backend and Web trees into an isolated working directory.
- Ran `node --check` against all 1,940 backend compiled JavaScript files: **PASS (0 syntax failures)**.
- Parsed the backend OpenAPI 3.0 specification: 462 paths and 498 HTTP operations.
- OpenAPI declares no global security requirement; 340 operations declare operation-level security and 158 do not. Many of the latter are public catalogue/authentication routes or provider webhooks. This count is not, by itself, evidence of an authorization vulnerability; handler-level enforcement must be tested.
- Backend build, TypeScript, lint, Jest, integration and database-migration tests: **NOT RUN / NOT VERIFIED** because the archive does not include the full TypeScript source tree or installed dependencies.

## Confirmed source-level observations in compiled artifacts

### 1. Paystack webhook signature input

Artifact: `backend/dist/src/api/finance/deposit/fiat/paystack/webhook.post.js`

The handler computes `JSON.stringify(body)` and passes that reconstructed string to the HMAC-SHA512 signature validator. Provider webhook signatures must be checked against the exact raw request bytes, not a parsed-and-reserialized JSON object: whitespace, escaping and key ordering can change the bytes.

**Required repair:** capture the exact raw request body in the HTTP request layer; verify the signature over those bytes using a constant-time comparison; only then parse and validate the JSON. Add positive and negative tests using byte-for-byte provider fixtures. The original source/request middleware is absent, so this was not patched in the compiled artifact.

### 2. Wallet credit idempotency and concurrent webhook handling

Artifact: `backend/dist/src/services/wallet/WalletService.js`

The `credit()` path checks for an existing idempotency key by querying transaction ID or a JSON metadata `LIKE` expression, then acquires the wallet row lock and applies the credit. The check is therefore performed before the wallet lock. The supplied archive does not establish a database-level unique constraint for the idempotency key.

The Paystack webhook checks whether the deposit is already final before opening its database transaction, then updates the transaction and calls wallet credit inside that transaction. The wallet credit itself is transactionally grouped with the deposit update, which is positive; however, the pre-lock idempotency check and absence of proven unique enforcement leave a concurrent duplicate-delivery race to resolve and test.

**Required repair:** make idempotency enforcement database-atomic (a dedicated unique idempotency table/index with conflict-safe insert, bound to operation/user/wallet/amount/currency/request hash); lock/claim the provider transaction before state transition; enforce an allowed state machine; and make concurrent webhook deliveries return the same durable result without a second balance mutation. Add parallel replay tests and changed-payload rejection tests. No migration or source code was changed.

### 3. Payment and ledger evidence

The Paystack webhook artifact includes amount and currency comparisons, a database transaction, and a stable-looking wallet idempotency key. Those are useful controls, but they do not prove all providers share equivalent protections, that database uniqueness exists, or that all payment state transitions are race-safe. No provider is certified for production from this archive inspection.

### 4. API authorization contract

The OpenAPI document has no global security declaration and relies on operation-level declarations. Several gateway v1 operations are documented without `ApiKeyAuth`, while the compiled create/cancel handlers visibly call gateway API-key authentication. Documentation and runtime policy should be reconciled, with explicit public/customer checkout token semantics distinguished from merchant API-key semantics. Handler-by-handler authorization tests remain required.

## Work completed versus not completed

- Completed: isolated backend extraction; 1,940 JavaScript syntax checks; OpenAPI inventory; targeted Paystack and wallet-credit code-path review; findings recorded.
- Not completed: source-level backend fixes, database migrations, test additions, build reproduction, provider certification, mobile build/signing, deployment or release approval.
- No compiled production artifact was edited. No database, Redis, payment provider, wallet, canister, service or production configuration was touched.

## Required inputs to finish the repairs

1. Complete authoritative ZARID backend source repository (matching this archive's compiled build), including request-body middleware, models, migrations, tests and lockfiles.
2. Build provenance linking that source commit to the supplied `dist/` artifacts.
3. The exact mobile archive bytes in an accessible file attachment or repository so they can be independently hashed, extracted and built.
4. A non-production database/provider test environment for replay, concurrency, settlement and reconciliation tests.

Until these are supplied and all gates pass, keep financial deposits, withdrawals and payment-provider activation gated. Do not treat syntax checks or a compiled archive as production readiness.
