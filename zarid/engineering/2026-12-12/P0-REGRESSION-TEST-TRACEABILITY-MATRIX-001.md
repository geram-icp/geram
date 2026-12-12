# ZARID P0 Regression Test Traceability Matrix — 001

Date: 2026-12-12  
Branch: `zarid/complete-release-engineering-20261212`  
Status: TEST DESIGN / TRACEABILITY ONLY — NOT EXECUTED  
Scope: Backend security, payment callbacks, ledger posting, SPOT lifecycle, session and cross-client parity.

## 1. Purpose and evidence boundary

This matrix converts the P0 remediation specification into testable acceptance criteria. It is not evidence that the controls exist, that tests have passed, or that a release is safe. Every test must be implemented and executed against the exact recovered maintainable Backend revision in a disposable non-production environment. Provider-specific tests require documented sandbox contracts and credentials stored outside the repository.

## 2. Preconditions for execution

- [ ] Canonical Web and Mobile archive bytes independently hashed; exact owner-designated revisions matched.
- [ ] Backend source commit and source-to-runtime mapping proven.
- [ ] Build inputs, lockfiles, runtime versions and build command pinned.
- [ ] Reproducible build completed in a disposable isolated workspace; original archives preserved.
- [ ] Test database, queue, Redis and object storage are isolated and contain synthetic data only.
- [ ] Provider sandboxes/mocks cannot route to live endpoints.
- [ ] Test identities, wallets, payment intents and ledger accounts are synthetic.
- [ ] Network egress allowlist blocks Production, Mainnet and live provider endpoints.

## 3. Test matrix

| ID | Domain | Test / attack simulation | Expected result | Severity |
|---|---|---|---|---|
| AUTH-01 | HTTP/session | Missing, malformed, expired or revoked session | Deny; no state mutation; sanitized response | P0 |
| AUTH-02 | HTTP/session | Authenticated user requests another user's wallet/order/deposit | Deny; no existence leakage; audit correlation | P0 |
| WS-01 | WebSocket | Private route with no credential | Handshake/subscription denied | P0 |
| WS-02 | WebSocket | Forged userId in query/path/body/subscription | Identity ignored or request rejected; principal remains session-derived | P0 |
| WS-03 | WebSocket | Valid user subscribes to another user's resource | Deny per subscription; no private event emitted | P0 |
| WS-04 | WebSocket | Session revoked after connection | Active private access invalidated; subsequent event/subscription denied | P0 |
| WS-05 | WebSocket | Public market-data route | Only explicitly allowlisted public fields available | P1 |
| WH-01 | Webhook | Missing signature header or signing configuration | Fail closed; no transaction/ledger/wallet mutation | P0 |
| WH-02 | Webhook | Invalid signature or altered raw request bytes | Reject before business processing | P0 |
| WH-03 | Webhook | Wrong merchant, payment reference, amount or currency | Reject/quarantine; no customer credit | P0 |
| WH-04 | Webhook | Duplicate or concurrent duplicate event | Exactly one durable event claim and one posting | P0 |
| WH-05 | Webhook | Delayed/out-of-order authorization, capture, refund or dispute event | Monotonic state machine; no invalid state regression | P0 |
| WH-06 | Webhook | Provider says paid but journal posting fails | Durable recoverable state; never report completed credit | P0 |
| WH-07 | Webhook | Provider outcome timeout/unknown | UNKNOWN / reconciliation-required; no speculative refund or release | P0 |
| LED-01 | Ledger | Same idempotency key and same canonical request repeated | Original result replayed; one journal only | P0 |
| LED-02 | Ledger | Same idempotency key with different request fingerprint | Conflict; no second mutation | P0 |
| LED-03 | Ledger | Concurrent identical operation requests | Unique constraint/locking yields one posting | P0 |
| LED-04 | Ledger | Journal has unbalanced debit/credit or mixed currency | Reject atomically | P0 |
| LED-05 | Ledger | Posted journal correction requested | Append reversal/adjustment; original posted journal immutable | P0 |
| LED-06 | Ledger | Precision boundary and large amount cases | Exact integer minor units/Decimal; no float rounding | P0 |
| SPOT-01 | Deposit | Credit and transaction completion under injected DB failure | Atomic rollback or durable recoverable workflow; no completed-without-credit | P0 |
| SPOT-02 | Deposit | Duplicate provider deposit event | One idempotent credit | P0 |
| SPOT-03 | Order | Concurrent orders exceed available funds | Reserve-before-submit prevents overspend | P0 |
| SPOT-04 | Order | Provider timeout after order submission | UNKNOWN state; reconcile by provider/client order identity; do not blindly retry | P0 |
| SPOT-05 | Order | Partial fill then cancel | Filled quantity/fees posted; unfilled reserve released exactly once | P0 |
| SPOT-06 | Order | Cancel races with fill or expiry | Single valid terminal transition; ledger reconciles to provider fills | P0 |
| WD-01 | Withdrawal | Provider timeout after submit | UNKNOWN / reconciliation-required; no automatic refund or reserve release | P0 |
| WD-02 | Withdrawal | Duplicate withdrawal command | One operation and one external submission | P0 |
| PAR-01 | API parity | Web and Mobile submit same versioned command | Same validation, status model, error code and idempotency semantics | P0 |
| PAR-02 | API parity | Client receives PENDING/PROCESSING/UNKNOWN | Neither client presents funds as posted/settled | P0 |
| OBS-01 | Observability | Auth/payment failure and retry | Correlation IDs and sanitized state only; no secrets/tokens/PII | P1 |
| REC-01 | Reconciliation | Provider settlement vs customer liabilities and journals | Mismatch raises exception; no silent balancing write | P0 |

## 4. Required test evidence record

For each test, record:
- Test ID and exact source commit.
- Source paths and line ranges for the implementation under test.
- Test framework/version and deterministic fixture identifier.
- Request/event fixture hash (secrets and personal data excluded).
- Expected result and observed result.
- Database assertions before/after, including journal and operation counts.
- Queue/outbox/inbox state and provider mock interaction count.
- Logs/trace correlation IDs with secrets redacted.
- Pass/fail, defect reference, reviewer and timestamp.

## 5. Global invariants

1. A client command, accepted request, Pending or Processing state is not posted money.
2. Every posted financial operation maps to immutable balanced journal entries.
3. No gateway handler directly mutates customer wallet balance.
4. No duplicate event, command or retry can create duplicate financial effect.
5. UNKNOWN is a first-class durable state and cannot be silently converted to failure/success.
6. Customer liabilities, safeguarded assets, treasury, provider positions and on-chain assets remain separate and reconcilable.
7. A failure at any step leaves either no effect or an explicitly recoverable durable state.
8. No test may contact Production, live providers, customer accounts or Mainnet.

## 6. Exit criteria

P0 verification is complete only when all P0 cases pass on the recovered source revision, concurrency/fault-injection tests pass repeatedly, no unexplained reconciliation difference remains, and an independent reviewer signs the evidence. Any skipped or blocked P0 test keeps the release gate OPEN.

## 7. Current execution status

No tests in this matrix have been executed by creating this document. Current status: **NOT RUN — SOURCE PROVENANCE AND CANONICAL ARCHIVE ACCESS BLOCKERS REMAIN**.
