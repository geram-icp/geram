# Domain Boundaries and Sources of Truth

**Architecture:** 3.0.0  
**Purpose:** Prevent duplicate ownership, shadow ledgers, conflicting status and unauthorized cross-domain mutation.

## 1. Authority model

A source of truth is the designated system that owns and validates a class of state. A user interface, indexer, analytics service or cached read model may display that state but does not become authoritative merely because it stores a copy.

| Information or operation | Authoritative domain | GERAM's permitted role |
|---|---|---|
| GERAM-ID and canonical asset record | GERAM Core | Own and maintain |
| Evidence references and verification records | GERAM Core; verifier owns its attestation | Store provenance, scope, outcome and references |
| Official legal title or registry entry | Competent registry / court / authority | Store reference and supporting evidence |
| Contractual commitment | Executed contract and responsible parties | Store contract reference, version, hash and status evidence |
| Valuation opinion | Appointed qualified valuer / methodology owner | Store dated result, method, responsible party and evidence |
| GERAM Certificate registry | GERAM Certificate domain | Own certificate reference and status; do not imply title or guaranteed value |
| Current RWA-NFT ownership | Applicable ICRC-7 ledger | Query/reference; do not maintain a competing owner registry |
| EconomicRight recorded by GERAM | GERAM Core | Own recorded entitlement state, without claiming it overrides law |
| Pledge/collateral | Authorized collateral/obligation domain and legal records | Reference status and constraints; enforce only authorized GERAM-side rules |
| Guarantee case and commitment | Authorized guarantee operator / ICPCooperative service | Link asset, evidence and case references |
| Guarantee contract and liability | Executed guarantee instrument and issuing institution | Store verifiable references and lifecycle evidence |
| Fund/product/position/loan/credit/exposure | HamiFund or designated financial institution | Provide asset references and consume status responses |
| ZAR balance and token transaction | ZAR's authoritative ICRC ledger | Query and reference ledger results |
| FLOW balance and FlowChain transaction | Applicable FLOW ledger / FlowChain | Use verified provider interface |
| User authentication and identity-provider account | NFID.ONE, if selected and contracted | Consume signed identity/authentication context |
| Gateway settings, navigation and presentation | ZARID | Present and orchestrate; do not assert domain authority |
| Bank account and bank payment status | Bank/payment provider | Store external references and reconciliation evidence |
| Clearing and settlement | FlowChain or designated settlement institution | Coordinate through explicit instructions and verified outcomes |
| Accounting books | Designated accounting system / HamiFund accounting domain | Reference, report and reconcile; do not silently duplicate |
| Search/index/analytics projections | Indexer or analytics service | Non-authoritative read model |

## 2. Domain contracts

Every domain must publish its owned entities and state, read and command interfaces, caller authorization, identity/signature assumptions, schema/interface version, error model, idempotency and replay rules, event semantics and ordering guarantees, data classifications, service owner, upgrade/deprecation policy and evidence required to claim integration or production status.

## 3. Required separations

### Identity, account, wallet, signer and legal authority
Authentication does not automatically establish KYC status, beneficial ownership, authority to bind a company, ownership of an asset or permission to approve a guarantee. Authorization must be evaluated for each domain action.

### Asset, right, certificate and NFT
The asset is the underlying economic subject. The GERAM record describes it. A legal or contractual instrument establishes relevant rights. A certificate attests to a defined record or issuance. An ICRC-7 token has ledger-defined ownership. These relationships must be explicitly linked and must not be inferred from a shared identifier alone.

### Collateral, guarantee and liquidity
Collateral is an asset or right encumbered to support an obligation. A guarantee is a separate commitment by an authorized guarantor. Liquidity is the ability to meet a payment or convert a position. None implies the others.

### Financial value, position and accounting
GERAM valuation references are not HamiFund position balances. A position is not a bank balance. A token balance is not a book entry unless accounting policy and ledger integration explicitly establish that relationship. Accounting belongs to the designated books and must be reconciled against source transactions.

## 4. Known transitional overlaps in the current repository

The inspected GERAM backend contains identity/account/wallet models and HamiFund-related types alongside the GERAM asset domain. Existing repository baselines separately assign identity/wallet authority to NFID and financial positions/exposures to HamiFund.

This is a migration and boundary-governance issue—not permission to delete existing code. Until an impact analysis and migration plan are approved:
1. preserve existing APIs and persistent state;
2. classify overlapping records as legacy, local operational, adapter or authoritative;
3. identify all callers and deployed interfaces;
4. determine whether each field is required for backward compatibility;
5. define a read-through/reference model or controlled migration;
6. test upgrade and recovery behavior;
7. retire duplicate write paths only after a versioned deprecation plan.

The same review applies to GERAM-side HamiFund registry/types documented in F19 baselines. Do not create a second authoritative financial ledger.

## 5. Domain authority decision checklist

Before adding a field or method, answer:
1. Which domain owns this fact?
2. Is the fact original, a reference, or a cached projection?
3. Who is authorized to change it?
4. What external evidence proves the state?
5. How is the change authenticated and authorized?
6. Can the operation be replayed?
7. What if a remote call succeeds but the response is lost?
8. What happens if a domain upgrades independently?
9. How is stale or contradictory data displayed?
10. What evidence proves the integration is operational?

## 6. Frozen principles retained

This document preserves the repository's recorded F19-T10 and F19-T12 direction:
- GERAM Core is not the profit, yield, rewards, credit, lending, finance, market-price, marketplace, settlement or accounting engine.
- Marketplace owns listing, trading, liquidity and price discovery.
- FlowChain owns its defined exchange, clearing, settlement and liquidity-routing responsibilities.
- ICPCooperative / the authorized cooperative guarantee service owns guarantee and protection mechanisms.
- NFID owns identity, account, wallet, authorization and control services.
- HamiFund owns financial utilization and financial positions.
- A global lifecycle-transition engine is not introduced without a concrete requirement proving domain-specific controls insufficient.

Any modification requires a formal ADR and impact analysis.
