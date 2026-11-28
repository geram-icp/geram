# Cross-Ecosystem Integration Contracts

**Architecture:** 3.0.0  
**Pattern:** Independent domains, explicit adapters, typed references and verifiable outcomes

## 1. Integration principle

Projects remain independently deployable and independently authoritative. No project imports another project's database, copies its mutable ledger state or assumes that a user-interface response proves a remote operation completed.

Preferred mechanisms are versioned Candid interfaces, authenticated APIs, signed messages, durable events, ledger standards and verified external references.

## 2. Contract envelope

Every state-changing integration should define an envelope equivalent to:

| Field | Purpose |
|---|---|
| contract_id / contract_version | Identifies the approved interface contract |
| request_id | Immutable identity of one request |
| correlation_id | Connects a multi-service business workflow |
| idempotency_key | Prevents duplicate execution on retries |
| source_domain / destination_domain | Defines system boundary |
| actor_principal / organization_reference | Identifies requesting actor/context |
| authorization_reference | Evidence of permission or institutional approval |
| issued_at / expires_at | Limits request lifetime |
| nonce | Replay protection where required |
| payload_schema_version | Version of request payload |
| typed_domain_references | GERAM-ID, Guarantee ID, Finance ID, ledger/settlement reference, as applicable |
| payload_hash | Integrity reference for submitted payload |
| result_code / remote_reference | Stable outcome and authoritative remote operation ID |
| audit_reference | Links operation to domain audit record |

Contracts must specify authentication, authorization, error variants, pagination, data classifications, time semantics, retry behavior, event ordering, deprecation and compatibility.

## 3. Domain integration matrix

| Integration | GERAM sends/provides | Receiving domain owns |
|---|---|---|
| GERAM → Guarantee operator | GERAM-ID, legal-basis reference, evidence, valuation, rights/encumbrance references, risk inputs | Underwriting, authority, capacity, approval, guarantee contract, claims and recovery |
| Guarantee operator → GERAM | Guarantee case/commitment references, authorized status, restrictions, dates and approved updates | The guarantee institution remains responsible for its commitment |
| GERAM ↔ HamiFund | Typed asset, certificate, valuation, collateral and eligibility references | Funds, products, positions, credit, exposure, financial risk and accounting |
| GERAM ↔ NFID.ONE | Authentication context, identity reference, scoped authorization request | Identity provider, authentication and provider-controlled account state |
| ZARID ↔ GERAM/HamiFund/ZAR | User-interface requests and read models, with source/freshness labels | Each service remains authoritative for its own state |
| ZARID ↔ NFID.ONE | Supported login, account linking and signer invocation | NFID.ONE identity/session and user-controlled signing |
| HamiFund ↔ ZAR | Authorized transaction intent, ledger reference and reconciliation request | ZAR ledger owns ZAR balance and token transaction |
| HamiFund ↔ FlowChain | Approved asset/financial references and transaction intent | FlowChain/settlement provider owns execution and settlement response |
| GERAM ↔ FlowChain | Asset reference, transferability constraints and relevant rights/contract references | FlowChain owns its chain, exchange, clearing and settlement state |
| GERAM ↔ MRV/data providers | Measurement scope, source identifiers, signed data and attestation references | Data provider remains accountable for its measurement system and attestation |
| GERAM ↔ official registries | Query/reference and evidence | Official registry remains the legal source of truth |

## 4. Required integration flow

1. GERAM resolves and validates canonical asset and legal-basis references.
2. The authorized guarantee operator independently evaluates the request if guarantee is sought.
3. HamiFund evaluates the financial product, risk, available resources and required approvals.
4. The user authenticates through NFID.ONE and authorizes the specific action using a supported signer.
5. ZARID presents the request and status but does not hold keys or assert completion from a client-side callback.
6. The responsible financial service creates a durable transaction intent.
7. The designated ledger/FlowChain/payment provider executes the authorized operation.
8. The caller verifies the authoritative response using the transaction/reference ID.
9. The domains reconcile their records and emit status events.
10. GERAM updates only GERAM-owned lifecycle or reference fields justified by verified outcomes.

## 5. Reliability and failure semantics

Every integration must address duplicate submission, response timeout after remote success, caller restart, remote service unavailability, stale valuation or eligibility, authorization expiry, changed source state during an await, partial success, failed event delivery, remote schema upgrade, ledger confirmation delay and reconciliation mismatch.

Use idempotent commands and durable intents. A timeout is an unknown outcome, not proof of failure. Query the authoritative remote reference before retrying a potentially irreversible action.

## 6. Event model

Events should be immutable facts, not commands disguised as facts. Each event should include event ID, domain, schema version, aggregate/reference ID, sequence or ordering marker where available, occurred-at time, recorded-at time, correlation ID, payload hash and producer identity.

Consumers must tolerate duplicate delivery and out-of-order observations. Do not assume global ordering across independent canisters, ledgers or institutions.

## 7. Status vocabulary for integrations

**Specified**, **Contracted**, **Sandbox tested**, **Integrated, test-evidenced**, **Production enabled**, **Deployed, verified** and **Suspended / retired** are distinct states.

A repository mention, link, UI button or adapter stub is not evidence of an operational integration.

## 8. External systems and standards

ISO 20022 may be used to map financial messages between participating institutions where relevant. It does not itself authorize payment, make a service regulated, establish settlement finality or replace a bank/payment provider's system of record.

Optional EVM/zkEVM or other chain connectivity must be implemented through an independently reviewed adapter. It is not part of the ICP canonical asset registry and must not introduce a competing GERAM or ZAR ledger.

## 9. Provider-specific pending inputs

Before declaring integrations live, obtain and approve:
- ZAR repository release/API/Candid and deployed ledger evidence;
- NFID.ONE provider documentation, supported authentication/signature flows and contractual terms;
- ZARID repository, release and identity/session integration specification;
- FlowChain repository or official interface specification, network/ledger identifiers and settlement semantics;
- guarantee operator legal mandate, product policies, capacity policy and executed-contract model;
- HamiFund release/API/Candid, financial product rules and accounting/ledger authority.

Until then, the integration remains a documented target.
