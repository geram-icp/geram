# ZARID Unified Web and Mobile Product Architecture

**Date:** 2026-12-12  
**Status:** Proposed binding architecture baseline; documentation/design only  
**Related artifacts:** `architecture-final.md`, `target-system-architecture.md`, `mobile-application-assessment.md`, `implementation-backlog.md`

## 1. Product objective

ZARID is one product delivered through three coordinated clients:
- Web application at `zarid.ir`.
- Android application.
- iOS application.

The clients must provide consistent identity, account state, financial semantics, product capabilities, permissions, notifications, terminology, localization and support journeys. Their presentation may be adapted to platform conventions, but their business meaning and server-side outcomes must be identical.

This is not a requirement to make mobile pages look pixel-identical to the website. It is a requirement for one coherent product and one authoritative system of record.

## 2. Binding architecture principles

1. **One backend authority:** the existing ZARID modular monolith remains the authoritative application/domain backend unless evidence and a separately approved architecture decision justify a change. No premature microservices.
2. **One domain model:** account, customer, KYC, wallet, asset, transaction, deposit, withdrawal, transfer, order, investment, commission and entitlement semantics are defined server-side once.
3. **One financial authority:** balances and financial state transitions come from the authoritative backend domain services and double-entry ledger. Neither web nor mobile computes authoritative balances or posts ledger entries.
4. **Contract-first integration:** web and mobile consume versioned, documented API contracts. Generated clients and shared schema artifacts are preferred over manually duplicated endpoint strings and DTOs.
5. **No client-specific business rules:** eligibility, limits, fees, pricing, exchange-provider selection, KYC policy, withdrawal authorization and commission rules are server-owned.
6. **Consistent identity, isolated sessions:** one user identity across clients; independently revocable device/browser sessions with server-side authorization and risk policy.
7. **Capability parity by policy:** availability is derived from server-published capability/feature policy and user eligibility, not independently hardcoded in each client.
8. **Platform-appropriate security:** Android Keystore and iOS Keychain-backed secure storage; no credentials or refresh tokens in ordinary preferences, logs, analytics or crash payloads.
9. **One release governance model:** API compatibility, app versions, web releases, mobile releases, migrations and feature flags are coordinated.
10. **Evidence before claims:** source artifacts, builds, tests and deployed behavior are separately verified; archive presence is not runtime proof.

## 3. Target topology

```mermaid
flowchart TB
  W[ZARID Web Client] --> C[Versioned API Contracts]
  A[Android Client] --> C
  I[iOS Client] --> C
  C --> G[API / Authentication / Policy Boundary]
  G --> D[ZARID Modular Monolith Domain Modules]
  D --> L[Authoritative Double-Entry Ledger]
  D --> R[(Operational Data Stores)]
  D --> X[Controlled External Adapters]
  X --> P[Payment / Spot / ICP-ICRC / Notification Providers]
  D --> E[Authorized Events / WebSocket Gateway]
  E --> W
  E --> A
  E --> I
```

This is a logical target topology, not a claim that every box or boundary already exists in the deployed system. The current backend route inventory and deployed runtime must be mapped before physical implementation.

## 4. Shared product domains

The following domains must have one authoritative server-side definition and consistent client representation:

| Domain | Server authority | Web and mobile requirement |
|---|---|---|
| Identity and sessions | Auth, identity linking, session and risk policy | Same account; per-device sessions; consistent MFA and recovery |
| Customer profile and KYC | Customer and compliance domain | Same verified status, requirements and review state |
| Wallet and assets | Wallet/account domain plus ledger and custody registry | Same asset identifiers, available/held/pending balances and timestamps |
| Deposit and withdrawal | Financial workflow/state machines | Same lifecycle, fee quote, limits, status and failure reason |
| Internal transfer | Transfer domain and ledger | Same validation, confirmation and final status |
| FX and ZAR | Approved pricing/reference and settlement services | Same quote source, timestamp, precision, disclosure and execution result |
| Spot/trading | Certified exchange adapter and order domain | Same provider policy, order state, fees, fills and history |
| Investment/RWA | Approved product, eligibility and distribution domains | Same disclosures, subscription state and payout records |
| Referrals/agency/commission | Commercial domain; ledger posting via approved command | Same attribution and verified commission status; MLM remains gated |
| Notifications/support | Notification and case-management domains | Cross-client consistent events, preferences and case history |

## 5. API and schema governance

### 5.1 Contract inventory first

Before changing routes, inventory every mobile repository call and every web API call. For each operation record:
- client feature and caller;
- HTTP method, exact path and API version;
- request/response schema and required/optional fields;
- authentication, authorization scope and step-up requirements;
- validation, error envelope and retry semantics;
- pagination, sorting and filtering;
- idempotency key and duplicate-submission behavior;
- rate limits, audit events and sensitive-data classification;
- matching backend implementation and deployed-release evidence.

The mobile archive currently contains generic `/api` route constants, including auth, profile, exchange and finance route families. The backend archive contains compiled route artifacts for related families. This is not sufficient proof of exact contract compatibility. No endpoint should be rewritten or assumed compatible based only on similar names.

### 5.2 Contract source of truth

- Establish an authoritative, version-controlled OpenAPI document from verified backend handlers and schemas.
- Keep shared error models, pagination, money/quantity precision, asset identifiers, timestamps and enums in the contract.
- Generate a Dart client for Flutter and a TypeScript client for the web from the same approved contract.
- CI must fail on undocumented breaking changes, stale generated clients, schema drift and unapproved contract changes.
- Use an adapter/compatibility layer where current legacy paths must remain supported. Do not mass-rename existing production routes until consumers and deployment behavior are known.
- Version the contract deliberately; deprecate with telemetry and a documented sunset window.

## 6. Identity, authentication and session consistency

- The backend is the identity authority. Do not create separate web and mobile user stores.
- Browser sessions and mobile device sessions are distinct session instances for the same principal and can be individually listed, revoked and risk-scored.
- Mobile access tokens should be short-lived according to approved policy; refresh tokens must be real server-issued credentials, rotated/revocable and stored only in platform secure storage.
- Remove placeholder token persistence. Never log access tokens, refresh tokens, authorization headers, OTPs, passwords, recovery codes or raw identity payloads.
- MFA, email/phone verification, recovery, account lockout and step-up authorization must use the same server policy and state model.
- Google, wallet or other identity providers remain disabled unless their exact backend contracts, redirect/deep-link protections and security review are approved.
- NFID / Internet Identity is an identity mechanism only; it does not become financial authorization, custody or transaction-signing authority by implication.

## 7. Configuration and environment management

- Separate development, staging and production builds for web, Android and iOS.
- Production API and WebSocket origins must be approved and environment-specific. The current mobile archive's demo origin is a release blocker.
- Runtime public configuration may contain public endpoints, public feature flags and publishable client identifiers only. No private API key, database credential, signing key or provider secret may ship in the app.
- A server-owned bootstrap/capabilities response may publish app-compatible API versions, feature availability, minimum supported version, maintenance state, public branding and support URLs.
- Validate bootstrap response signature/transport, cache expiry, rollback behavior and safe defaults. Never let a remote flag bypass server authorization.
- App display name, icons, package/bundle identifiers, deep links, universal links, privacy manifests, push configuration and store metadata must be ZARID-approved. Preserve existing published identifiers if upgrade continuity requires them.

## 8. Financial and real-time consistency

- All client financial commands are authenticated requests to server-owned workflows.
- The backend validates ownership, KYC, sanctions/geographic eligibility, limits, fees, available funds, destination, risk, step-up and idempotency before state transition.
- Client balances are read models only. Clearly distinguish available, held, pending, unsettled and total amounts.
- A successful HTTP acknowledgement is not proof of settlement. Show server-defined pending/confirmed/failed states with timestamps and traceable references.
- WebSocket events are hints/updates, not the financial source of truth. On reconnect, app resume, sequence gap or stale cache, clients re-fetch authoritative state.
- REST fallback, exponential backoff with jitter, bounded retry, cancellation and offline-safe read-only behavior must be defined. Never automatically replay a non-idempotent financial command without a valid idempotency contract.
- Market/chart streaming is separated from financial command authority. Chart Engine has no wallet, order authorization, ledger or settlement authority.

## 9. Shared experience system

- Maintain a shared design-token and product-language specification for color, typography, spacing, iconography, components, validation, status labels, empty/error/loading states and accessibility.
- Web uses responsive layouts; Android and iOS use platform-appropriate navigation, permissions, biometrics, secure storage and share/deep-link behaviors.
- Core journeys must have the same terminology, required disclosures and outcomes across all clients.
- Localization, number formatting, currencies, time zones, right-to-left and left-to-right behavior must be centrally specified and tested. Do not infer locale from device language when account preference is authoritative.
- Maintain accessibility requirements: semantics, screen-reader labels, contrast, scalable text, keyboard navigation on web and platform accessibility checks on mobile.
- Avoid cloning the full web UI into Flutter; reuse domain contracts and design system definitions, not platform-inappropriate presentation code.

## 10. Release and change coordination

- Maintain a compatibility matrix: backend API version, web build, Android build, iOS build, minimum supported app versions and feature flags.
- Use CI gates for contract generation/diff, static analysis, tests, dependency/SBOM review, secret scanning, build reproducibility and artifact signing.
- Deploy backward-compatible backend changes before clients that depend on them; use expand/migrate/contract for schema changes.
- Release web, Android and iOS from coordinated release trains with separate approvals and staged rollout/rollback.
- Use server-side feature flags and kill switches for risky capabilities; a hidden UI control is not an authorization control.
- Observe crash-free sessions, API latency/error rate, auth failure, stale financial state, duplicate command rejection, payment/withdrawal state age and version adoption without collecting secrets or unnecessary PII.

## 11. Mobile archive-specific remediation gates

The current `zarid-mobile.zip` static assessment identifies these blockers:
- demo API/WebSocket origin in packaged configuration;
- Android INTERNET permission found only in debug manifest, not main manifest;
- Android release build configured with debug signing;
- placeholder refresh token persistence;
- sensitive authentication/user response logging;
- generic BiCrypto app metadata and Android package identity;
- insufficient visible test footprint in the archive.

Each finding requires source-level correction, release artifact inspection and automated/device test evidence. iOS release settings, bundle identity, entitlements, Keychain behavior, universal links, push notifications and signing still require a dedicated inspection; Android findings must not be generalized to iOS.

## 12. Delivery sequence and gates

| Phase | Work | Exit evidence |
|---|---|---|
| 0 — Baseline | Freeze artifact hashes; map web/mobile/backend modules, routes, data models and runtime provenance | Traceable inventory; no assumptions presented as deployed facts |
| 1 — Contract | Establish verified OpenAPI source, shared schemas, Dart/TypeScript generated clients and compatibility policy | Contract tests pass; no undocumented client route |
| 2 — Identity/config | Unify account/session policy; repair token lifecycle; environment bootstrap; platform secure storage | Auth, refresh, revocation, MFA and environment tests pass |
| 3 — Financial parity | Align wallet, deposit, withdrawal, transfer, FX and trading state machines | Ledger-backed integration tests, idempotency and reconciliation pass |
| 4 — Experience parity | Shared design system, navigation, localization, notifications, support and accessibility | Cross-client journey acceptance matrix passes |
| 5 — Quality/release | Android/iOS builds, web CI, device matrix, security/privacy review, SBOM, staged rollout | Signed reproducible artifacts and separate release approval |

No calendar estimate or release date is committed until Phase 0 establishes actual source completeness, deployed version and test environment.

## 13. Cross-client acceptance matrix

For every critical journey, test the same account across web, Android and iOS:
1. Sign in, MFA, recover, refresh, sign out and revoke a single device session.
2. View profile, KYC state, preferences and notification settings.
3. View wallet and balances with identical asset identity, precision and status semantics.
4. Initiate deposit and follow pending/confirmed/failed state consistently.
5. Create withdrawal with step-up, duplicate-submit protection and server status.
6. Validate and complete internal transfer; verify both sides in ledger and history.
7. Receive price/order updates; confirm identical order lifecycle and fills.
8. Receive notification on one device and observe read/preference state consistently.
9. Change account preference on one client and verify propagation to the others.
10. Upgrade app/backend across supported version combinations without session or financial-state corruption.

Every test must capture build IDs, API contract version, test identity, correlation IDs, expected and actual state, server/ledger evidence and result. Use synthetic test accounts and non-production assets.

## 14. Decisions and approvals still required

- Confirm approved ZARID public brand, Android application ID, iOS bundle ID and store ownership.
- Confirm the authoritative deployed backend build and exact source provenance.
- Confirm API contract publication and compatibility ownership.
- Confirm supported countries, app-store distribution, privacy notices, analytics and push providers.
- Confirm which existing mobile modules are retained, corrected, replaced or deferred after endpoint mapping.
- Explicitly approve any source changes, signing configuration, deployment, app-store submission or Production release separately.

## 15. Change boundary

This document defines target architecture and work sequencing only. It does not modify application source, API handlers, databases, customer data, wallets, ledgers, canisters, production configuration or running services. It does not authorize mainnet operations, financial transactions, signing-key creation, deployment, release or store submission.
