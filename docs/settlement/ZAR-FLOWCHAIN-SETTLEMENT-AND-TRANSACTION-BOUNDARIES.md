# ZAR and FlowChain — Ledger, Transaction and Settlement Boundaries

**Architecture:** 3.0.0  
**Token domain:** ZAR  
**Connectivity/settlement domain:** FlowChain and approved providers

## 1. Purpose

The ecosystem must coordinate payments and settlement without creating shadow balances or confusing a submitted transaction with a completed payment. ZAR and FLOW remain separate ledger/asset domains. FlowChain and any external payment or clearing institution own settlement state within their remit.

## 2. ZAR ledger authority

ZAR is intended to operate as an ICP-native digital-token ledger using the project's selected ICRC interfaces. The authoritative ledger owns ZAR balances, transfers, fees and supported transaction history. GERAM, HamiFund and ZARID may query the ledger and store external transaction references for their own workflows; they must not maintain a competing balance database.

Potential interface scope, subject to the actual deployed ledger:
- ICRC-1 transfers and balances;
- ICRC-2 allowances only when a justified use case and approval-risk review exist;
- ICRC-3 block and transaction-history interoperability where supported;
- wallet interoperability through verified standard interfaces.

A client library or code stub is not evidence that the deployed ledger implements a standard. Query supported standards and verify the exact Candid interface and behavior.

## 3. ZAR claims and disclosure

The private [GERAM-ICP/ZAR repository](https://github.com/geram-icp/ZAR) records a target token specification and a controlled rebuild/verification status. Its documented baseline distinguishes a legacy ledger from a planned replacement and states that no new Mainnet ledger was created as part of the rebuild recorded there. Re-check the latest ZAR release and evidence register before making any deployment claim.

The ticker **ZAR** is also the ISO currency code commonly used for the South African rand. The project must prevent users from confusing a token ticker with legal tender, a bank deposit or a guaranteed one-to-one rand claim. Do not claim a peg, redemption, reserves, backing, exchange acceptance, liquidity or regulatory approval without enforceable terms and independently verifiable evidence.

Token parameters recorded in the ZAR repository are design inputs until confirmed by the released ledger and authorized initialization evidence. Do not treat intended supply, decimals, fee or governance preference as live configuration.

## 4. FlowChain boundary

FlowChain is the designated ecosystem domain for FLOW infrastructure and its approved exchange, clearing, settlement and liquidity-routing capabilities. The exact FlowChain repository, deployed network identifiers, Candid/API specification, confirmation model and finality semantics must be obtained before implementation is marked integrated.

FlowChain must not become the GERAM asset registry or HamiFund financial-position ledger. GERAM provides typed asset/rights/restriction references; HamiFund provides an authorized financial instruction; FlowChain or the applicable ledger owns execution/settlement state.

## 5. Transaction intent pattern

1. Create an immutable transaction intent in the responsible business domain.
2. Bind intent to user, signer, destination, amount, asset/network, fee policy, expiry and correlation ID.
3. Validate business authorization and source-of-truth state.
4. Obtain user/authorized signer approval.
5. Submit to authoritative ledger/FlowChain/payment provider.
6. Record provider transaction/reference ID.
7. Query provider for authoritative status.
8. Handle pending, confirmed, rejected, expired and unknown outcomes.
9. Reconcile the business obligation and accounting record.
10. Emit an immutable audit/status event.

A successful wallet prompt is not settlement. A transaction hash is not necessarily finality. A timeout is an unknown outcome until the authoritative provider is queried.

## 6. Suggested transaction states

DRAFT → AUTHORIZED → SUBMITTED → PENDING_CONFIRMATION → CONFIRMED, with terminal or exception paths such as REJECTED, EXPIRED, CANCELLED, FAILED, UNKNOWN_REQUIRES_RECONCILIATION and REVERSED.

The authoritative ledger's transaction state remains separate from the business obligation/settlement state. Do not use one universal global lifecycle.

## 7. Reconciliation

A reconciliation record should include business intent ID, ledger/FlowChain transaction ID, amount, asset, sender/receiver references, fee, timestamp, provider status, confirmation/finality evidence, accounting reference, mismatch reason and reviewer.

The process must detect duplicate submissions, amount/asset/network mismatch, fee mismatch, stale or non-final confirmations, partial fulfillment, returned/reversed payment, lost response after provider success, incorrect beneficiary and provider outage.

## 8. Cross-ledger and bridge caution

Do not assume atomicity across ICP ledgers, FlowChain, EVM/zkEVM or bank systems. Any bridge, wrapped asset, chain fusion or cross-chain signing flow requires its own trust model, custody/key model, security review, rate/limit controls, failure/compensation design and legal review. It is not implicitly enabled by describing the ecosystem as ICP-first.

## 9. ISO 20022 and institutional messages

Where a bank or financial institution requires ISO 20022 messages, map business concepts to relevant message definitions through a controlled adapter. The participating bank/payment system remains authoritative for acceptance and settlement. ISO 20022 is a messaging standard, not proof of network connectivity or payment finality.

## 10. Acceptance criteria

The integration is accepted only after sandbox and adversarial tests, authoritative ledger verification, duplicate/timeout recovery, reconciliation, user disclosure, legal review and production deployment evidence are recorded.
