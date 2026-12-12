# D1-R06 — Android release readiness

**Status: PARTIAL; no release artifact produced.**

- Main `android/app/src/main/AndroidManifest.xml` contains `android.permission.INTERNET`; the previous debug-only finding was NOT REPRODUCED.
- `mobile_scanner` plugin manifest declares CAMERA permission and optional camera feature; merged release manifest still requires build-time verification.
- Removed machine-specific `android/local.properties`; added root `.gitignore` for Flutter/Dart, local SDK state, signing material, environment files, Pods and generated files.
- Restored executable mode on `android/gradlew`.
- Release signing is intentionally NOT configured; there is no debug-signing fallback.
- Application ID remains `com.bicrypto.mobile` pending approved ownership/distribution identity.

Blockers: pinned Android toolchain, merged manifest, release signing, signed AAB and device smoke tests.