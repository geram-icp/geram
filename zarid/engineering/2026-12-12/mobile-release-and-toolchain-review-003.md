# ZARID Stage 0 — Mobile Release Configuration and Toolchain Review 003

Date: 2026-12-12
Status: OPEN — RELEASE CONFIGURATION BLOCKERS IDENTIFIED
Canonical mobile archive: `zarid-mobile.zip`
SHA-256: `0db876c81a3cf52539aa1a460cf1cb91264cf7899e5cddaeec7728e69e33b971`

## Toolchain available in this inspection environment
- Node.js: v22.16.0
- npm: 10.9.2
- Java: OpenJDK 21.0.12
- pnpm: not installed
- Flutter: not installed
- Dart: not installed
- Xcode / xcodebuild: unavailable
- Gradle CLI: unavailable (archive includes Gradle wrapper configuration)
No dependency installation or build was attempted. The absence of Flutter/Dart and Xcode prevents honest Flutter analysis/test, Android Flutter release build, and iOS archive/signing validation in this environment.

## Android configuration — release blocker
Inspected:
- `android/settings.gradle.kts`: Android Gradle Plugin 8.9.1, Kotlin Android plugin 2.1.0.
- `android/gradle/wrapper/gradle-wrapper.properties`: Gradle 8.12.
- `android/app/build.gradle.kts`: release build type currently uses `signingConfigs.getByName("debug")`.

The Release variant must not be signed with the debug key. This is a release blocker. Final implementation must define a secure release-signing contract that reads credentials from a controlled secret store/CI environment, never commits keystore bytes or passwords, verifies signing certificate continuity, and produces an auditable signed artifact. Until app ownership and existing Play/App Store identity are confirmed, do not change the existing application ID merely to rename the product.

## iOS configuration — identity and build blockers
- Project bundle identifier is `com.bicrypto.mobile` across Runner configurations.
- Project contains a hard-coded development team setting.
- Deployment target settings are inconsistent across configurations (12.0 and 13.0 observed).
- Xcode is unavailable here, so no signing, archive, provisioning-profile or device/simulator validation was possible.

Before release, confirm app ownership, bundle ID continuity, Apple Developer team, provisioning profiles, signing certificates, minimum supported iOS version, entitlements, push notification capabilities and version/build-number policy. Resolve deployment-target inconsistency and verify all configurations with xcodebuild on a controlled macOS runner. Do not silently rename bundle ID or change team identity.

## Mobile dependency manifest
- Dart SDK constraint: `^3.5.0`.
- Pub lockfile exists.
- Flutter SDK dependencies include Flutter framework and Flutter test.
- Notable dependencies include Dio, web_socket_channel, flutter_secure_storage, flutter_stripe, Firebase-free Google Sign-In, local notifications and code-generation packages.
- Full compatibility, advisory, license and platform support checks remain open pending Flutter SDK installation in a controlled build runner.

## Backend build provenance — repeated hard stop
- Backend `package-lock.json` exists (lockfileVersion 3).
- `package.json` has no explicit `packageManager` or `engines` declaration.
- `tsconfig.json` includes `src/**/*.ts`, `models/**/*.ts`, `utils/**/*.ts` and type files, but excludes `api/**/*.ts` and `services/**/*.ts`.
- Inspected backend source contains 2 TS files under `src`, 30 under `api`, 171 under `models`, and 1 under `services`.
- Compiled runtime contains 1,617 JS files under `dist/src/api`, 39 under `dist/src/services`, 23 under `dist/src/handler`, and 66 JS files under `dist/src/utils`.
- `bundle` runs `clean` first; `clean` recursively deletes the entire `dist` directory. This is unsafe until a complete matching source tree and reproducible build have been demonstrated.
- Do not run `npm run bundle`, `npm run clean` or another destructive build on the canonical archive or server.

## Acceptance actions
1. Establish app ownership and signing continuity for Android and iOS.
2. Configure Android Release signing via CI-managed secrets; verify certificate fingerprint against existing store identity.
3. Align iOS deployment targets and validate bundle ID, team, entitlements and provisioning.
4. Pin/declare Node, npm/pnpm, Flutter, Dart, Java, Gradle, Android SDK/NDK and Xcode versions in a reproducible build specification.
5. Install dependencies from lockfiles in isolated CI runners; run license/security/SBOM checks.
6. Run Flutter analyze/test, Android release build, iOS archive, frontend lint/typecheck/test/build and backend source-provenance build in disposable environments.
7. Attach logs, artifact hashes and signing evidence before marking G4/G5/G6 complete.

## Validation performed
Static inspection of the canonical mobile and backend manifests/configuration plus tool availability checks. No build, signing operation, app store upload, server access, customer data access, database write, external payment call or production change occurred.
