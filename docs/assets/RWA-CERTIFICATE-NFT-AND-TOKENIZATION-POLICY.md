# RWA, Certificate, NFT and Tokenization Policy

**Domain owner:** GERAM for the canonical asset and certificate registry  
**Ledger owner:** Applicable ICRC ledger  
**Policy:** Tokenization is optional and rights-specific

## 1. Fundamental distinction

The following are separate objects: real-world asset or economic resource; legal title and contractual rights; GERAM digital asset record; GERAM Certificate; EconomicRight recorded by GERAM; RWA-NFT or other digital representation; fungible token representing explicitly defined units/rights; financial product or instrument; collateral/encumbrance; guarantee; and financial position/settlement record.

The existence of one does not automatically create the others.

## 2. GERAM-ID and canonical record

Every accepted GERAM asset record receives a persistent GERAM-ID. The ID must be stable and opaque; jurisdiction, classification, ownership and mutable attributes should be separate fields rather than encoded in a way that forces the ID to change.

The GERAM record should reference the underlying subject, project, legal basis, evidence, verification, valuation, issuer/authority, restrictions and lifecycle facts.

## 3. Certificate model

A GERAM Certificate may reference certificate ID and GERAM-ID, project and asset references, issuer and authority, initial holder where applicable, legal-basis/contract reference, issue date, expiry/maturity and status, evidence and valuation references, rights description and restrictions, token standard/collection/token ID where applicable, QR or verification endpoint, version and revocation/supersession record.

A certificate is an attestation/representation of a defined record. It is not automatically a legal title, guarantee, security, deposit, fund unit, yield promise or claim redeemable for cash.

## 4. RWA-NFT model

Where an NFT is appropriate, the target mapping is:

**GERAM issuance / asset record ↔ certificate registry record ↔ ICRC-7 token**

Current NFT ownership must be queried from the ICRC-7 ledger. GERAM must not maintain a parallel current-owner registry.

The repository's T14-03 baseline records direct mint to the authorized initial holder after required validation, and T14-04 records a one-to-one mapping among GERAM, certificate and RWA-NFT. These are historical repository baselines; their tests and deployed state must be revalidated before relying on them in a new release.

ICRC-7 defines the NFT collection/ownership interface. ICRC-37 extends NFT functionality with approval semantics. Use approval functionality only when a clear use case and custody/authorization review justify it.

## 5. EconomicRight

EconomicRight represents a defined entitlement recorded by GERAM. It is not the NFT ownership record and does not automatically replace legal title. Assignment should preserve the project's separation between proposal, acceptance and completion. A completed economic-right assignment does not imply an NFT transfer unless a separately authorized ledger operation is executed.

## 6. Tokenization eligibility gate

Tokenization is permitted only after all applicable questions are resolved:
- What exact asset, right or claim is represented?
- Who is legally entitled to issue it?
- What enforceable instrument defines holder rights?
- Are rights transferable, divisible and redeemable?
- What happens on default, insolvency, maturity or dispute?
- Are there encumbrances or competing claims?
- Are valuation and disclosure adequate?
- Are issuer, holder and jurisdiction eligible?
- Are securities, investment, payment, consumer, data and AML rules addressed?
- Is the chosen token standard technically suitable?
- Is the ledger and key-control model reviewed?
- Is the lifecycle (freeze, revoke, transfer, redemption, burn if applicable) defined?
- Has the authorized decision-maker approved issuance?

If any critical condition is unresolved, keep the record at the non-tokenized certificate/registry level or reject issuance.

## 7. Issuance safety

All validations that can produce a business rejection must occur before an irreversible mint. Use uniqueness reservations, idempotency and an issuance intent. After successful mint, finalize canonical GERAM and certificate records using a tested recovery/reconciliation design. Do not assume state changes in different canisters roll back together.

## 8. Metadata and privacy

On-chain metadata should contain only necessary public facts and stable references. Do not publish personal identity documents, confidential contracts, protected valuation details or commercially sensitive files in public token metadata. Use hashes and access-controlled storage references.

## 9. Transfer, restriction and lifecycle

The issuer must define which states allow transfer, whether transfer requires pre-approval, whether transfer changes only NFT ownership or also a specified economic right, what events trigger restriction/suspension/revocation and what process resolves disputes.

A transfer restriction must be enforced by the responsible ledger/contract where legally and technically appropriate; a user-interface warning alone is not enforcement.

## 10. No automatic financial claims

A token's face value, base value, estimated return or displayed market value is not a guaranteed redemption amount or market price. A token is not automatically accepted as collateral or by an exchange. Financial use requires independent product approval and legal basis.
