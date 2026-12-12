# HamiFund financial-core readiness and ZARID backend boundary review 001

**Date:** 2026-12-12  
**Reviewed repository:** `geram-icp/HamiFund`  
**Reviewed ref:** `master` at commit `160a5f6a977d6367729342268e8b06f5fd492649`  
**Recorded in:** `geram-icp/geram`, branch `zarid/complete-release-engineering-20261212`  
**Status:** ARCHITECTURE BOUNDARY CONFIRMED; FINANCIAL CORE IMPLEMENTATION NOT PRODUCTION READY

## 1. Why this review was performed

The ZARID target architecture defines a server-authoritative financial core, a double-entry ledger, durable operation idempotency, and versioned API/adapter boundaries. The GitHub organization exposes a separate HamiFund repository. This review determines whether its current code is the missing maintainable source for the archived ZARID Node/uWebSockets backend and whether its financial modules are ready to act as the authoritative financial core.

## 2. Repository and runtime boundary

- HamiFund `dfx.json` declares a Motoko canister with entrypoint `backend/src/main.mo`.
- Its current `main.mo` exposes query methods `health()` and `ledgerVerification()`. The latter runs a source-level test runner and returns a test summary.
- The reviewed ZARID Web archive/backend is a Node/TypeScript compiled runtime. The HamiFund Motoko repository is therefore **not** the matching source revision for that Node runtime and cannot resolve ZARID backend source-to-`dist` provenance.
- HamiFund remains a separate system boundary. Integration must use the approved versioned API/adapter/data contracts; do not import HamiFund Motoko modules into the ZARID Node runtime or treat the two repositories as one codebase.

## 3. What is implemented in HamiFund

At the reviewed commit:
- Domain types exist for Identity, Account, FinancialEvent and LedgerEntry.
- Ledger posting validation checks non-empty event ID, non-empty entries, positive entry amounts, non-empty currency, one currency per posting and equal debit/credit totals.
- Posting boundary builds a FinancialEvent and Pending LedgerEntry intents.
- An in-memory store checks duplicate event and entry IDs and validates balanced postings.
- Projection code derives a simple posted-entry balance view.
- A source-level TestRunner references 31 test functions across test vectors, projections, accounting semantics, account mappings, store behavior, posting boundary and command handling. This is a declared test suite; this review did not execute it or invoke a deployed canister.

These are useful prototype primitives and design evidence, not proof of durable ledger operation.

## 4. Pre-production financial and security blockers

### HF-P0-01 — Authorization is not bound to the authenticated caller

`backend/src/Accounting/PostingAuthorization.mo` returns Allow whenever `actor_id` is non-empty. `PostingCommandHandler.handle` passes `command.actor_id` from the command object into that function. The authorization function does not bind that string to the actual Internet Computer caller principal, nor evaluate role, permission, resource, action, policy or approval context.

**Classification:** pre-production critical blocker in the internal command module. The current `main.mo` does not expose this posting handler as a public update method, so this report does not claim an externally reachable exploit in the deployed canister.

**Required:** derive actor identity from the authenticated caller context, reject caller-supplied actor identity as proof, and evaluate policy/resource/action authorization with tests for forged principals and unauthorized operations.

### HF-P0-02 — Idempotency is validation-only

`backend/src/Ledger/Idempotency.mo` only checks that a key is non-empty. It does not claim or persist a key, bind it to actor/command/request hash, return a previous result, reject a changed payload, or prevent concurrent duplicate execution.

**Required:** durable unique operation records with actor, command type, request hash, lifecycle state, result reference and concurrency-safe atomic claim/post semantics.

### HF-P0-03 — Ledger store is in-memory and not connected to the command handler

`backend/src/Ledger/InMemoryStore.mo` operates on immutable arrays and returns a new in-memory Store value. It is not stable/persistent ledger storage. `PostingCommandHandler.handle` returns a PostingIntent; it does not append the intent to the store or commit an authoritative event/journal. `PostingBoundary.build` creates Pending entries only.

**Required:** durable stable storage and an atomic/recoverable command → event → journal posting boundary, with persistence/upgrade/recovery tests. The test-only in-memory store must not be presented as production financial persistence.

### HF-P1-04 — Posting consistency checks need strengthening

The current posting validator checks aggregate debit/credit equality and currency consistency, but the reviewed implementation does not verify every entry's `event_id` equals the parent event ID, nor does the in-memory store prove that the event and entries are committed atomically to durable storage.

**Required:** enforce event/entry identity, account/asset/currency invariants, operation ownership, explicit pending-to-posted transitions, reversal linkage and durable atomic append.

### HF-P1-05 — Main canister is a test/health surface, not the completed financial API

The current `main.mo` has only query methods `health` and `ledgerVerification`. It does not expose the versioned command/query API, durable posting, account operations, reconciliation or financial workflow execution described in the HamiFund design documents.

**Required:** implement the documented API boundary and Core workflows only after authorization, idempotency, persistence and ledger invariants pass.

## 5. Design-document alignment

The HamiFund design documents explicitly define:
- API → Command/Query → Validation → Authorization → Core → Event/Ledger → Projection.
- No direct API ledger or balance mutation.
- Explicit API/command versions, correlation and idempotency data.
- Authentication separate from authorization; default deny.
- Financial event/ledger immutability, compensating corrections and reconciliation.

These principles align with the ZARID final target architecture. The current code is materially behind those documented controls in caller-bound authorization, durable idempotency, persistent ledger posting and API exposure.

## 6. Required integration boundary for ZARID

1. Keep ZARID's existing backend and HamiFund's Motoko canister independent.
2. Define a versioned external contract and adapter; exchange commands, queries, operation IDs, statuses and evidence, not internal Motoko/Node types.
3. ZARID clients must never treat an accepted command or Pending intent as posted funds or completed settlement.
4. HamiFund remains authoritative only for financial facts that its implemented, durable and authorized Core actually accepts and posts; ZARID's display layer must reflect explicit status and reconciliation state.
5. Keep ZARID customer liabilities, safeguarded assets, treasury, provider positions and ICP/on-chain balances separately reconciled.

## 7. Next work packages

- **HF-01:** implement caller-bound authorization and deny-by-default policy evaluation.
- **HF-02:** implement durable idempotency with same-key/same-request replay and same-key/different-request rejection.
- **HF-03:** implement persistent ledger/event storage and atomic or explicitly recoverable posting.
- **HF-04:** strengthen event-entry/account/asset/currency invariants and explicit reversal workflows.
- **HF-05:** expose versioned command/query methods through the documented API boundary.
- **HF-06:** run Motoko compiler, unit/invariant tests, upgrade/persistence tests and non-production integration tests with pinned toolchain evidence.
- **ZB-01:** recover the exact maintainable Node/TypeScript source revision corresponding to ZARID's compiled backend separately; HamiFund is not a substitute.

## 8. Evidence links

All paths below are pinned to HamiFund commit `160a5f6a977d6367729342268e8b06f5fd492649`:

- [dfx.json](https://github.com/geram-icp/HamiFund/blob/160a5f6a977d6367729342268e8b06f5fd492649/dfx.json)
- [main.mo](https://github.com/geram-icp/HamiFund/blob/160a5f6a977d6367729342268e8b06f5fd492649/backend/src/main.mo)
- [PostingAuthorization.mo](https://github.com/geram-icp/HamiFund/blob/160a5f6a977d6367729342268e8b06f5fd492649/backend/src/Accounting/PostingAuthorization.mo)
- [PostingCommandHandler.mo](https://github.com/geram-icp/HamiFund/blob/160a5f6a977d6367729342268e8b06f5fd492649/backend/src/Accounting/PostingCommandHandler.mo)
- [Idempotency.mo](https://github.com/geram-icp/HamiFund/blob/160a5f6a977d6367729342268e8b06f5fd492649/backend/src/Ledger/Idempotency.mo)
- [InMemoryStore.mo](https://github.com/geram-icp/HamiFund/blob/160a5f6a977d6367729342268e8b06f5fd492649/backend/src/Ledger/InMemoryStore.mo)
- [Posting.mo](https://github.com/geram-icp/HamiFund/blob/160a5f6a977d6367729342268e8b06f5fd492649/backend/src/Ledger/Posting.mo)
- [HamiFund API command/query contract](https://github.com/geram-icp/HamiFund/blob/160a5f6a977d6367729342268e8b06f5fd492649/docs/P0-API-COMMAND-QUERY.md)
- [HamiFund event/ledger contract](https://github.com/geram-icp/HamiFund/blob/160a5f6a977d6367729342268e8b06f5fd492649/docs/P0-EVENT-LEDGER-CONTRACT.md)

## 9. Safety and conclusion

This was a read-only GitHub source review. No HamiFund code was modified; no canister was deployed or called; no Mainnet, customer, wallet, ledger, provider, Production or database operation was performed.

**Conclusion:** HamiFund is a separate Motoko/ICP financial-core prototype with useful domain and ledger-validation primitives. It is not the source of the ZARID Node backend, and its current posting authorization, idempotency and persistence are not sufficient for production financial authority. Preserve the architecture boundary and keep financial release gates closed until the listed controls are implemented and tested.
