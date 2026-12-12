# ZARID Mobile Application — Evidence-Based Assessment

**Assessment date:** 2026-12-12  
**Artifact:** `zarid-mobile.zip`  
**SHA-256:** `0db876c81a3cf52539aa1a460cf1cb91264cf7899e5cddaeec7728e69e33b971`  
**Reference backend artifact:** canonical `final.zip`  
**Backend SHA-256:** `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`  
**Scope:** static archive inspection and route-family comparison only. No device execution, Flutter build, backend runtime test, API call, penetration test, or Production verification was performed.

## 1. Artifact integrity and composition

- Both archives were retrieved from the user's Library; no re-upload was required.
- `final.zip`: 93,470,232 bytes; 53,159 entries; ZIP integrity test passed; SHA-256 matches the canonical project baseline.
- `zarid-mobile.zip`: 11,099,498 bytes; 3,639 ZIP entries including directory records; ZIP integrity test passed.
- Mobile archive contains 2,535 regular files, 1,195 Dart files under `lib/`, and approximately 235,261 lines across those Dart files.
- Flutter project structure includes `lib/core`, `lib/features`, `lib/injection`, Android, iOS, web, desktop platform folders, setup documentation and assets.
- `pubspec.yaml` declares package version `5.2.0+1` and Dart SDK constraint `^3.5.0`.
- The README identifies the product as a BiCrypto mobile application and documents a BiCrypto v5 backend dependency. This is product documentation, not proof of a compatible deployed backend.

## 2. Executive assessment

The archive is a substantial Flutter application codebase, not merely a mock-up. It contains feature modules for authentication, dashboard/home, market, spot/futures trading, wallet, deposits, withdrawals, transfers, history, KYC, notifications, profile, support, charting and add-ons.

However, the current archive is **not approved for a ZARID Production release**. Static inspection identified release-blocking configuration, Android packaging, authentication lifecycle and sensitive logging concerns. The mobile app also appears configured as a generic BiCrypto client rather than a ZARID-branded, ZAR-specific application.

No overall acceptance percentage is assigned at this stage. A numeric score would be misleading before dependency resolution, compilation, automated tests, device testing, endpoint contract verification and financial-flow integration tests.

## 3. Verified high-priority findings

### MOB-P0-001 — Non-production API origin in packaged configuration
**Evidence:** `assets/config/app_config.json` configures both API and WebSocket origins as `https://demo.mashdiv.com` and `wss://demo.mashdiv.com`.  
**Risk:** A release built from this configuration may communicate with a demonstration environment rather than the intended ZARID service.  
**Disposition:** BLOCK RELEASE. Introduce explicit dev/staging/production flavors and environment-specific configuration; production origin must be approved and verified independently. Never place private server secrets in a mobile asset.

### MOB-P0-002 — Android INTERNET permission absent from main manifest
**Evidence:** `android/app/src/main/AndroidManifest.xml` does not declare `android.permission.INTERNET`; the permission appears only in `android/app/src/debug/AndroidManifest.xml`.  
**Risk:** A release manifest may not contain the network permission required by the app.  
**Disposition:** BLOCK RELEASE pending merged-manifest inspection and a release-build network smoke test. Do not treat the debug manifest as evidence of release permission.

### MOB-P0-003 — Release build uses debug signing
**Evidence:** `android/app/build.gradle.kts` assigns `signingConfigs.getByName("debug")` to the release build type.  
**Risk:** The artifact is not configured for controlled, reproducible production signing and key custody.  
**Disposition:** BLOCK RELEASE. Establish protected signing configuration, CI secret handling, key backup/rotation and signed artifact verification. Never commit signing keys or passwords.

### MOB-P0-004 — Placeholder refresh token persisted after login/registration
**Evidence:** `lib/features/auth/data/repositories/auth_repository_impl.dart` stores the literal placeholder value as the refresh token when persisting a successful login or registration.  
**Risk:** Session renewal and token lifecycle are not reliable; the application may retain a value that is not a valid refresh credential.  
**Disposition:** BLOCK FINANCIAL SESSION ACCEPTANCE. Confirm the backend response contract; persist only a real server-issued token; implement refresh, expiry, rotation, revocation, concurrent 401 handling and logout invalidation. Do not invent a refresh endpoint or payload.

### MOB-P0-005 — Sensitive authentication/user data written to application logs
**Evidence:** Auth local data source logs cached user JSON and email; auth remote data source logs response headers and response data; token/session metadata is logged during token persistence.  
**Risk:** PII, authentication artifacts or server response data may be exposed through device logs, crash reports or support diagnostics.  
**Disposition:** BLOCK RELEASE pending removal/redaction, production log policy, safe telemetry review and tests proving credentials/tokens/PII cannot enter logs.

### MOB-P1-001 — Generic BiCrypto identity and package metadata
**Evidence:** App configuration and platform metadata retain generic BiCrypto/mobile identity; Android namespace/application ID is `com.bicrypto.mobile`, and the Android app label is `mobile`.  
**Risk:** Brand, app identity, signing, deep-link and store distribution configuration may not represent the intended ZARID product.  
**Disposition:** CORRECT after product ownership and distribution identifiers are approved. Preserve upgrade compatibility only if this is an existing published app; do not casually change application ID.

### MOB-P1-002 — Lint and static-analysis rules suppress important diagnostics
**Evidence:** `analysis_options.yaml` disables or ignores numerous diagnostics, including unused code/imports, duplicate imports, async BuildContext usage and several type/control-flow checks.  
**Risk:** Defects and maintainability problems can be hidden from CI.  
**Disposition:** IMPROVE incrementally with a documented lint baseline, CI analyzer gate and no blanket suppression of security/financially relevant diagnostics.

### MOB-P1-003 — Minimal visible test footprint
**Evidence:** The archive contains only one regular file under the root `test/` directory.  
**Risk:** The archive does not demonstrate adequate unit, widget, integration, API contract or financial-flow test coverage.  
**Disposition:** BUILD a test pyramid, especially for auth/session, wallet display, deposit/withdrawal state, transfer, idempotency, stale data and error/retry behavior. This count does not include any tests outside the root test directory and does not prove that no external CI tests exist.

## 4. Existing mobile capability map

| Domain | Evidence in archive | Initial disposition | Acceptance status |
|---|---|---|---|
| Authentication / 2FA / email verification | Auth feature, remote/local data sources, repository and use cases | CORRECT | Not accepted; session defects above |
| Wallet and balances | Wallet entities, repositories, cache, BLoC and pages | IMPROVE | UI/data path exists; financial correctness unverified |
| Fiat/Spot/Ecosystem deposits | Deposit repositories, use cases, address/verification flows and UI | CORRECT / IMPROVE | Backend route families exist; live contract and settlement unverified |
| Withdrawals | Withdrawal datasource, repository, use cases, BLoC and UI | CORRECT | Authorization, step-up, idempotency and status reconciliation unverified |
| Internal transfers | Transfer feature and API constants | IMPROVE | Contract and ledger effects unverified |
| Market / chart / trading | Market, chart, spot/futures and WebSocket services | PENDING | Provider and order lifecycle certification absent |
| KYC / profile / support / notifications | Corresponding feature directories | IMPROVE | Operational and privacy behavior unverified |
| ICP / ICRC / ZAR-specific wallet | No evidence in the inspected core mobile configuration proving an integrated ZAR/ICRC wallet flow | BUILD / PENDING | Must be designed against approved ICP/ICRC contracts; no mainnet action authorized |
| Developer ecosystem / grants / partner tools | No evidence of a complete mobile implementation in this archive inspection | DEFER / BUILD by approved roadmap | Not a mobile release prerequisite unless explicitly scoped |

## 5. Backend route-family comparison

The canonical backend archive contains compiled route artifacts for relevant families, including:
- `auth/login/flutter`, registration, logout, OTP and ICP authentication routes;
- finance wallet, transaction, fiat/spot deposit, fiat/spot withdrawal and transfer routes;
- exchange market, ticker and order routes.

This establishes that route-family artifacts are present in the archive. It does **not** prove that every mobile request path, HTTP method, request schema, response schema, authorization policy or deployed endpoint matches. A full endpoint-by-endpoint contract matrix remains required before integration acceptance.

The mobile API constants use a generic `/api` prefix and BiCrypto-style finance/exchange paths. Each mobile repository call must be mapped to the exact backend method/path and payload; path-name similarity alone is insufficient.

## 6. Required acceptance gates

1. **Artifact/configuration:** approved ZARID app identity, environment flavors, correct production origin, no embedded server secrets.
2. **Android/iOS release packaging:** merged manifest permissions, production signing, bundle identifiers, entitlements, deep links, minimum OS support and reproducible builds.
3. **Authentication:** actual backend token contract; no placeholders; expiry/refresh/rotation/revocation; 2FA; logout; secure storage; safe logs.
4. **API contract:** endpoint/method/request/response/error/auth/idempotency matrix against the canonical backend and deployed release.
5. **Financial safety:** wallet is display-only unless backed by authoritative server/ledger state; no client-side balance authority; withdrawals require server-side authorization and policy checks; retries must be idempotent.
6. **ZAR/ICP:** explicit denomination/asset identity, ICRC standard and canister verification, network/finality handling, address/account lifecycle and error recovery. Do not infer redeemability or backing from token display.
7. **Quality:** analyzer, unit/widget/integration tests, release build, device matrix, accessibility, localization, offline behavior and observability.
8. **Release governance:** signed artifact provenance, SBOM/dependency review, privacy review, security assessment, rollback and separately approved release authorization.

## 7. Immediate work sequence

| Order | Work package | Output | Gate |
|---|---|---|---|
| 1 | MOB-001 Configuration and release packaging audit | Environment matrix, merged manifest, signing plan, identity decision | P0 |
| 2 | MOB-002 Authentication/session repair design | Exact backend contract, token state machine, secure logging checklist | P0 |
| 3 | MOB-003 Mobile-to-backend endpoint matrix | Exact route/method/payload/auth/error mapping | P0 |
| 4 | MOB-004 Wallet/deposit/withdraw/transfer financial safety review | State-machine and idempotency matrix tied to ledger authority | P0 |
| 5 | MOB-005 Build/test and release quality baseline | CI checks, test coverage plan, release smoke test | P1 |
| 6 | MOB-006 ZAR/ICP mobile integration design | ICRC adapter boundary and ZAR user journey | P1/PENDING APPROVAL |

## 8. Safety and change boundary

This assessment is documentation and static analysis only. No application source, archive, database, customer record, wallet, ledger, canister, production configuration, running service, external API or financial operation was changed. No deployment, release, signing, mainnet, mint/burn, controller change or provider switch is authorized.

The mobile archive is a separate artifact from the canonical `final.zip`; its SHA-256 must remain attached to every assessment and future comparison. Any replacement mobile archive must be treated as a new version and re-hashed before comparison.


## 9. Canonical working archive revalidation and remediation — 2026-12-12

**Current artifact:** `zarid-mobile-offline-working.zip`  
**Size:** 11,254,798 bytes  
**Independently verified SHA-256:** `7c1cce17ebec467a8d5db136d3b174f43c37c4bd0c9646282e082bb2819db726`  
**ZIP integrity:** PASS. The prior assessment above describes the historical `zarid-mobile.zip`; it must not be conflated with this canonical working archive.

### 9.1 Revalidation of historical findings

| Historical finding | Canonical working archive result |
|---|---|
| Demo API/WebSocket origin | NOT REPRODUCED as demo host; new archive used loopback defaults. Working copy now uses non-production placeholders. Production origin remains unapproved/unknown. |
| Android INTERNET only in debug manifest | NOT REPRODUCED; permission is present in main manifest. Merged release manifest still requires build verification. |
| Android Release signed with debug key | NOT REPRODUCED; release signing is not configured. No signed release artifact exists. |
| Placeholder refresh token persisted | NOT REPRODUCED; session renewal uses `GET /api/auth/session`; secure storage deletes the refresh-token key. Backend contract remains unverified. |
| Sensitive authentication/user data in logs | PARTIALLY CONFIRMED; current archive still logged payment client-secret fragments, 2FA codes/responses, profile/payment payloads, P2P payloads, notification payloads and financial/identity data. High-risk reviewed paths were redacted in the working copy. |

### 9.2 Additional canonical-archive findings corrected in the working copy

- Replaced loopback API/WebSocket defaults with explicit non-production placeholders; release endpoint guard must still reject placeholders. Stripe publishable key is empty by default and can be injected through `ZARID_STRIPE_PUBLISHABLE_KEY`.
- Removed machine-specific `android/local.properties`; added root Flutter/mobile `.gitignore`.
- Restored executable bits on `android/gradlew` and `setup/installers/install.sh`.
- Replaced placeholder app icon source with the existing brand asset; generated padded adaptive foreground; corrected launcher icon configuration keys.
- Aligned app config, About page, README and installer defaults to `5.2.0` (pubspec `5.2.0+1`). Removed references to a missing `install.command`.
- Aligned iOS Xcode deployment targets to 13.0 and added camera/photo-library purpose strings.
- Hardened native support WebSocket connection to require access token, session ID and CSRF token.
- Hardened 401 handling: only GET/HEAD/OPTIONS are automatically replayed; unsafe methods are not silently resubmitted. Safe retries reload refreshed session/CSRF headers.
- Preserved server-issued order ID requirement; SPOT and ECO deposit flows remain fail-closed pending backend integrity/auth fixes.

### 9.3 Current inventory and test capability

- ZIP entries: 3,642; extracted regular files: 2,539; application Dart files under `lib/`: 1,196; total archive Dart files: 1,379; root Dart test files: 3 (304 lines).
- Safe inventory: no absolute/traversal paths, symlinks, duplicate paths, nested archives or case-fold collisions.
- Targeted secret-pattern scan: zero hits for the scanned private-key, Stripe-secret, GitHub-token, AWS-key, Slack-token and generic private-secret patterns. This is not a full-history secret scan.
- Static validations passed for YAML, JSON, XML, plist, PNG, Podfile Ruby syntax, shell syntax and Gradle wrapper JAR integrity.
- Flutter/Dart/JDK/system Gradle/Xcode/CocoaPods were unavailable. Analyzer, Flutter tests, APK/AAB and IPA/archive builds were NOT RUN.

### 9.4 Remediated working artifact and remaining gates

- Remediated working ZIP: 11,101,453 bytes; SHA-256 `821f93e393d90365c0bbbcdb1d4bfcc65ffc8dab27a24d7353b43c10d51aae8c`; ZIP integrity PASS.
- Original canonical ZIP remains unchanged. The remediated ZIP is a working candidate, not a release artifact.
- Historical `zarid-mobile.zip` bytes were unavailable, so file-by-file legacy delta is incomplete. Canonical Web ZIP raw bytes also remain inaccessible, so unified D1.1/D1.2 and Day 1 closeout remain partial.
- Production API/WSS origin, approved app/package IDs, iOS Team ID, release signing/provisioning, backend contract verification and Flutter/platform build evidence remain open.
- Detailed D1-R01 through D1-R15 reports: [Mobile Day 1 Report Suite](engineering/2026-12-12/mobile/README.md).

**Decision: NOT RELEASE READY.** No server, Production, database, customer, provider transaction, Mainnet or app-store action was performed.
