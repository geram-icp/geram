# Trust, Evidence and Data Governance

**Architecture:** 3.0.0  
**Purpose:** Establish provenance, verification scope, privacy, integrity and controlled use of data.

## 1. Trust chain

GERAM records are only as reliable as their sources, legal basis, authorized verification and ongoing controls. A blockchain entry can prove that a digital record was committed under canister rules; it does not independently prove that an external document is authentic or that a physical asset exists.

**Source → Evidence → Provenance → Verification → Attestation → GERAM reference → Decision → Monitoring → Audit**

## 2. Evidence record

An evidence record should support, as appropriate: evidence ID and schema version; subject type and identifier; issuing/source organization; submitting actor and authorized capacity; evidence category and jurisdiction; document/data reference; content hash and algorithm; version and supersedes/revokes relationship; created, received, effective and expiry timestamps; collection method and source system; confidentiality/access classification; verification status and verifier reference; limitations, exclusions and dispute status; retention policy reference; audit and correlation references.

A hash proves integrity relative to a captured byte sequence; it does not prove source authenticity, legal validity, completeness or truth.

## 3. Verification scope

Verification must identify exactly what was checked: identity, entity existence, legal title, contractual rights, equipment existence, technical condition, measurement integrity, valuation methodology or document signature.

Do not use a generic "verified" badge to imply that every dimension has been verified. Store independent verification results and scopes.

Suggested statuses: SUBMITTED, RECORDED, UNDER_REVIEW, VERIFIED, REJECTED, NEEDS_INFORMATION, EXPIRED, REVOKED, SUPERSEDED, DISPUTED and ARCHIVED. Status transitions belong to the relevant domain; this list does not create a global state machine.

## 4. Valuation evidence

A valuation record should include subject, amount, currency/unit, valuation date, method, assumptions, reference market, data inputs, valuer and qualification reference, review status, uncertainty range where meaningful, restrictions and supporting evidence. Revisions create new versions. Historical valuations remain discoverable and must not be silently rewritten.

A GERAM valuation reference is not automatically a market quote, liquidation value, collateral value, accounting carrying amount or guaranteed sale price.

## 5. Data classification

| Class | Examples | Handling |
|---|---|---|
| Public | Published project summary, public certificate facts | Publish only after disclosure approval |
| Internal | Operational status, review workflow | Role-scoped access |
| Confidential | Commercial contracts, investor files, non-public valuations | Restricted access and encryption |
| Personal / regulated | Identity documents, contact details, KYC evidence | Data minimization, protected storage and lawful retention |
| Secrets | Private keys, seed phrases, tokens, passwords | Never commit or expose |

Public ICP data may be replicated and permanently observable. Sensitive documents should generally remain in protected storage, with only minimum metadata, hashes and references recorded in public state.

## 6. Data minimization and retention

- Collect only what is necessary for a defined purpose.
- Define lawful basis and retention period.
- Separate operational metadata from document payloads.
- Restrict read access independently from write access.
- Encrypt confidential payloads in transit and at rest where supported.
- Rotate keys and document recovery procedures.
- Record access to sensitive evidence.
- Support access revocation and legal holds.
- Do not promise deletion of immutable public-chain data.
- Publish a privacy notice explaining on-chain/off-chain boundaries.

## 7. External data and oracles

Each external feed requires source identification, authentication, timestamping, freshness limits, schema validation, integrity checks, fallback policy and anomaly handling. Financial and operational decisions must not depend on an unverified client-supplied value.

## 8. Audit record

An audit record should answer: who acted, on whose behalf, what changed, when, under what policy/version, based on which evidence and authority, with what input/output references and result.

Audit logs should be tamper-evident, access-controlled and sufficiently complete for independent review while minimizing personal and confidential content.

## 9. Disputes and correction

Corrections should append a new version, revocation, dispute marker or superseding record. Do not erase history to hide a prior value. The public interface should show current status and relevant history without exposing confidential details.

## 10. Evidence quality controls

Define class-specific minimum evidence, source hierarchy, verification frequency, expiry, re-verification triggers and exception paths. A missing document, unverifiable source or expired attestation must block downstream decisions that depend on it; it must not be silently treated as a pass.
