# ZARID P0 Security and Financial Remediation Specification v1.0

Date: 2026-12-12
Branch: zarid/complete-release-engineering-20261212
Status: IMPLEMENTATION CONTRACT — NOT A CLAIM THAT SOURCE PATCHES HAVE BEEN APPLIED
Applies to: Backend, Web, Android, iOS, payment adapters, Spot providers, ledger and operations.

## 0. Purpose and binding rule

This specification defines the minimum safe behavior for the highest-risk financial and authorization paths. It is intentionally implementation-oriented, but it does not pretend that unavailable source files have been inspected or patched. Implementation must be applied to the exact maintainable backend source revision after provenance is established. Do not patch generated artifacts as the sole source of truth. Do not deploy.

## 1. Required operation model

Every financially meaningful request must create or resolve one durable operation record before external side effects.

Minimum operation identity:
- operation_id: server-generated immutable identifier.
- idempotency_scope: authenticated principal + operation family + asset/account scope.
- idempotency_key: client-supplied opaque key accepted only after validation; unique within scope.
- request_fingerprint: canonical hash of semantically relevant request fields.
- operation_type, actor_id, account_id, asset_id, amount_minor, fee_minor, status.
- correlation_id, provider_id, provider_reference, external_event_id.
- created_at, updated_at, expires_at, terminal_at.
- failure_code, failure_detail_safe, reconciliation_status.

Database constraints:
1. UNIQUE(idempotency_scope, idempotency_key).
2. A repeated key with identical request_fingerprint returns the existing operation state/result.
3. A repeated key with a different fingerprint returns a conflict; never silently reuses the earlier operation.
4. Provider event IDs are unique per provider/account/event family where provider semantics permit.
5. The uniqueness check and operation creation are one database transaction; no pre-lock read-then-insert race.
6. Retention must cover the maximum provider replay and customer dispute windows; never delete active or unresolved operations.

Recommended states:
CREATED, VALIDATED, RESERVED, SUBMITTED, PROCESSING, CONFIRMED, POSTED, FAILED, REJECTED, UNKNOWN, RECONCILIATION_REQUIRED, REVERSED, CANCELLED.

State transitions must be explicit, validated server-side and append-only in an operation event history. UNKNOWN is non-terminal until reconciled.

## 2. Ledger and account invariants

### 2.1 Ledger posting
- Each posted journal balances debits and credits per asset/currency.
- Amounts use integer minor units or exact decimal arithmetic. Binary float/double is prohibited for money, fees, rates and quantities that determine settlement.
- Journal entries are immutable after posting.
- Corrections use linked reversal/adjustment journals.
- Each journal carries operation_id, correlation_id, source module, actor/system identity, effective timestamp, asset, amount, fee and external reference evidence.
- A unique journal constraint prevents a single operation from posting twice.
- A posting transaction must atomically persist the journal, ledger entries, operation transition and outbox event.
- If the datastore cannot atomically commit all required writes, use an explicit recoverable saga and reconciliation state; never report success early.

### 2.2 Account segregation
Separate ledger accounts and reconciliation for:
- customer available liabilities;
- customer reserved liabilities;
- customer frozen/restricted liabilities;
- safeguarded/customer assets;
- operating treasury;
- bank cash;
- gateway/provider receivables and balances;
- Spot provider balances and open-order exposure;
- on-chain assets;
- pending/unknown receipts and withdrawals;
- investment/client-money liabilities.

Wallet tables and caches are projections. They may not independently authorize spending. Projection rebuild and ledger reconciliation must be possible.

### 2.3 Invariants tested on every financial mutation
1. No negative available balance unless a specifically authorized credit facility exists.
2. Available + reserved + frozen + pending buckets reconcile to ledger-defined balances.
3. Every debit has a corresponding credit in the same journal.
4. A single operation cannot post more than once.
5. A reversal references the original journal and cannot reverse more than the remaining reversible amount.
6. Customer funds cannot be used to settle operating expenses or treasury obligations without a separately approved and legally valid transfer.
7. Fee calculation is deterministic, versioned and recorded with the applied fee schedule.
8. No financial operation is marked POSTED before its journal is committed.

## 3. Payment gateway webhook processing

### 3.1 Ingress pipeline
1. Capture exact raw request bytes before body transformation.
2. Resolve gateway configuration by trusted merchant/account route, not a caller-selected account ID.
3. Verify provider signature using the provider's documented algorithm, canonicalization, timestamp and secret rotation rules.
4. If signature configuration is missing, signature invalid, or raw bytes unavailable where required: reject/fail closed. Never silently skip verification.
5. Enforce timestamp tolerance and replay protection where supported.
6. Validate provider event ID, transaction ID, merchant/account identity, amount, currency, fee, status and expected local operation.
7. Persist the verified raw event (or protected immutable evidence reference) and an inbox record with a unique provider/event key.
8. Acknowledge only after durable acceptance; perform financial processing asynchronously from the inbox.
9. Repeated event delivery returns a stable acknowledgement and does not post twice.
10. Out-of-order events are checked against allowed state transitions; a stale event cannot regress a terminal state.

### 3.2 Provider status verification
Do not trust a status field in the webhook alone when provider APIs or signed event semantics require independent lookup. Compare transaction amount/currency/account and local operation identity. Treat mismatches as RECONCILIATION_REQUIRED and alert operations.

### 3.3 Refunds and chargebacks
Refund and chargeback are separate operation types with their own idempotency keys, provider references, ledger journals and state transitions. Never rewrite the original deposit journal. Prevent total refunds from exceeding the settled refundable amount. Reconcile asynchronous refund status and fees.

### 3.4 Gateway acceptance tests
- Missing signature header.
- Invalid signature.
- Wrong raw-body canonicalization.
- Unknown merchant/account.
- Amount or currency mismatch.
- Duplicate event delivered concurrently.
- Event replay after terminal state.
- Out-of-order success/failure/refund events.
- Provider timeout after remote success.
- Local database failure after provider event acceptance.
- Secret rotation overlap and retired key rejection.
- Unknown event type and malformed payload.
All tests use provider sandbox or deterministic fixtures; no real payment.

## 4. SPOT deposit: atomic credit and completion

### 4.1 Required sequence
1. Create a durable deposit operation and idempotency record.
2. Accept provider evidence only after required authentication/signature and transaction identity checks.
3. Verify network/asset, destination/account ownership, transaction reference, amount, confirmations/finality and provider status.
4. Move operation to CONFIRMED only when provider evidence satisfies policy.
5. In one database transaction:
   - lock the operation/account rows in a deterministic order;
   - verify operation has not already posted;
   - create balanced deposit journal entries;
   - update wallet projection/outbox;
   - transition operation to POSTED;
   - persist audit/event records.
6. If any transaction step fails, roll back all writes. The operation remains retryable/reconcilable and must not be reported completed.
7. Duplicate provider notifications resolve to the same operation and cannot credit twice.

### 4.2 Mandatory regression cases
- Missing idempotency key.
- Duplicate callback sequential and concurrent.
- Callback arrives before local transaction record.
- DB failure before journal.
- DB failure after journal write but before commit.
- Retry after process crash.
- Provider says complete but account/destination mismatch.
- Completed provider transaction with no ledger credit.
- Ledger credit with operation not marked posted (should be impossible after atomic commit).
- Rebuild wallet projection from ledger.

### 4.3 Release condition
Keep SPOT deposit initiation disabled in Web and Mobile until the backend source fix, schema uniqueness, integration tests and reconciliation report all pass.

## 5. SPOT order lifecycle: reserve before provider submission

### 5.1 Required sequence
1. Authenticate and authorize the account and trading permissions server-side.
2. Validate market, side, order type, quantity, price bounds, precision, min/max notional, asset availability and risk limits using trusted market metadata.
3. Calculate a conservative reservation amount using server-side price/fee rules. Market orders must have a bounded spend/quantity policy.
4. Create local order + operation + unique idempotency record.
5. Atomically reserve funds in ledger and transition order to RESERVED before provider submission.
6. Persist outbox command to submit provider order. Worker submits using a stable client/provider correlation identifier where supported.
7. Record provider acknowledgement and external order ID. Do not return an order ID until server has a durable local order ID; if provider outcome is uncertain, return the local operation as UNKNOWN/PENDING_RECONCILIATION.
8. Consume provider fill events/polling with unique fill IDs. Each fill posts actual filled quantity and actual fees exactly once.
9. On partial fill, retain only the required remaining reservation and release excess according to a deterministic policy.
10. On cancellation, record cancel request, reconcile provider final status and release only the truly unfilled remainder.
11. On timeout or network failure after submit, mark UNKNOWN and query provider before retry or release. Never assume failure.
12. If local persistence fails after remote acceptance, recover by provider correlation ID and reconcile; do not create a second order.

### 5.2 Required order states
CREATED, VALIDATED, RESERVED, SUBMITTING, OPEN, PARTIALLY_FILLED, CANCEL_PENDING, FILLED, CANCELLED, REJECTED, EXPIRED, UNKNOWN, RECONCILIATION_REQUIRED.

Terminal state transitions require provider-confirmed facts or a documented deterministic local rejection before external submission.

### 5.3 Required tests
- Two concurrent orders spending the same available balance.
- Provider accepts but response times out.
- Provider rejects before acceptance.
- DB failure after provider acceptance.
- Duplicate and out-of-order fill events.
- Partial fill then cancel.
- Cancel request races with final fill.
- Fee differs from estimate.
- Market price moves beyond reservation bound.
- Provider returns malformed or missing order ID.
- Worker retries same outbox message.
- Wallet projection rebuild and provider-vs-ledger reconciliation.

## 6. Withdrawal and transfer unknown outcomes

- A provider timeout or generic error after submission is UNKNOWN, not FAILED.
- Do not refund/release reserved funds until non-execution is proven by authoritative provider evidence or a reconciled operational decision.
- Retry must reuse the same operation identity and provider idempotency key where supported.
- A confirmed provider execution posts settlement exactly once.
- A confirmed non-execution may transition to FAILED and release reservation via a linked ledger entry.
- Disputed/contradictory provider evidence remains RECONCILIATION_REQUIRED.
- Internal transfer is a single atomic ledger operation with paired debit/credit and one unique operation identity.

## 7. WebSocket and private realtime authorization

### 7.1 Server rules
- Deny by default. Every private route and event must require authenticated server-derived principal.
- Do not accept userId/accountId/role from query or message payload as identity proof.
- Authenticate handshake using the same session/cookie/token policy as protected HTTP routes.
- Verify origin policy, session expiry, revocation and CSRF/origin requirements as applicable.
- Authorize ownership at subscription and again before sensitive event delivery where ownership can change.
- Support ticket streams require ticket ownership or explicit staff permission.
- Order/wallet/deposit streams require account ownership and specific scopes.
- Rate-limit connections, subscriptions, messages and reconnect storms.
- Avoid tokens in URLs, access logs and telemetry.
- Background workers and event broadcasters must enforce tenant/account routing before fanout.

### 7.2 Route inventory acceptance
For every route record: path, auth metadata, middleware, identity source, role/scope, resource ownership check, event types, origin behavior, expiry/revocation, rate limit, tests and client callsites.

### 7.3 Required tests
Unauthenticated handshake, expired session, revoked session, spoofed user ID, cross-account subscription, cross-ticket subscription, staff access, origin mismatch, token leakage, reconnect after logout, permission revoked during active connection.

## 8. Identity and session contract

- Server is authoritative for session identity, expiry, rotation, revocation and role state.
- Clients store only the minimum session material in platform secure storage; never log tokens or persist long-lived refresh secrets in ordinary preferences.
- Session renewal must be single-flight per client session.
- Do not automatically replay non-idempotent requests after 401 unless the operation has a durable idempotency key and replay policy.
- CSRF protections must match cookie/session transport.
- Logout revokes server-side session and clears client secure state.
- Password reset, MFA changes and privilege changes revoke or rotate relevant sessions.
- All privileged and financial actions re-check authorization server-side at execution time.

## 9. Cross-client API contract

For each operation define:
- method/path/version;
- authentication/session/CSRF requirements;
- required role/scope and account ownership;
- request schema and canonical field types;
- server-side validation and limits;
- response schema and stable operation_id;
- lifecycle states and polling/realtime semantics;
- canonical error codes and retryability;
- idempotency key behavior;
- correlation ID behavior;
- financial side effect and ledger posting rule;
- timeout/unknown-outcome behavior;
- Web, Android and iOS callsites and contract tests.

Do not return ambiguous booleans such as `success: true` without operation state and authoritative resource identity. Never let a client infer a posted balance from an accepted request.

## 10. Error and observability contract

- Every request receives request_id and correlation_id.
- Logs use operation_id and redacted principal/account references; never secret tokens, full card data or private keys.
- Financial events include operation type, state transition, amount/asset where authorized, provider, journal ID and reconciliation status.
- Metrics: duplicate rate, unknown outcomes, webhook signature failures, ledger imbalance, reserved funds age, unmatched provider events, fill mismatch, failed reversals, reconciliation backlog and queue lag.
- Alert on any posted journal imbalance, credit without provider evidence, double-post attempt, stale UNKNOWN operation, webhook verification bypass, or unreconciled customer/provider liability difference.

## 11. Rollout and feature flags

- Default unsafe/incomplete features to disabled.
- Use server-side feature flags with audit history and per-environment values.
- Enable only after backend contract, migration, tests, reconciliation, monitoring and rollback are ready.
- Client UI hiding is not authorization. Backend must reject unsupported actions.
- Rollback must not delete financial facts or reverse settled operations automatically.

## 12. Implementation sequence and gates

1. Recover exact maintainable backend source and prove source-to-runtime provenance.
2. Add/verify operation and inbox/outbox schemas, unique constraints and safe migrations.
3. Implement ledger posting primitives and concurrency tests.
4. Fix gateway callback verification and replay controls.
5. Fix SPOT deposit atomicity and reconciliation.
6. Fix withdrawal UNKNOWN handling.
7. Fix SPOT reserve-before-submit and fill/cancel lifecycle.
8. Enforce WebSocket authorization and session policy.
9. Publish versioned API contracts and generated/client mappings.
10. Integrate Web and Mobile only against verified contracts.
11. Run full automated, concurrency, recovery, security and cross-client tests.
12. Produce reproducible release artifacts and independent review evidence.

No stage may be marked DONE without code diff, migration evidence if applicable, test command/output, reviewer evidence and updated release gate. All database migrations must first run in disposable non-production environments.

## 13. Explicit non-goals / safety boundaries

This specification does not authorize:
- production deployment, server upload/restart or database migration;
- real gateway/provider payments or orders;
- customer balance changes;
- Mainnet deployment, canister/controller change, mint/burn or treasury action;
- app-store submission;
- enabling crowdfunding, fund, GERAM/RWA or MLM financial products without legal/compliance, accounting and operational approval.

## 14. Definition of P0 remediation complete

P0 is complete only when:
- exact source revision and build provenance are established;
- all P0 paths are implemented in maintainable source;
- database constraints and migrations are tested;
- every listed concurrency, replay, unknown-outcome and recovery test passes with logs;
- Web/Android/iOS contracts agree;
- private routes deny unauthorized access server-side;
- financial ledgers and provider positions reconcile;
- independent review closes all P0 findings;
- release gates are updated with exact evidence.
