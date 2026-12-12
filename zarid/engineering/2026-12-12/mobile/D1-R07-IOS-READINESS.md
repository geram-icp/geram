# D1-R07 — iOS release readiness

**Status: PARTIAL; no IPA/archive produced.**

- Aligned all Xcode project deployment targets to iOS `13.0`, matching the Podfile minimum.
- Added `NSCameraUsageDescription` and `NSPhotoLibraryUsageDescription`.
- Bundle identifier remains `com.bicrypto.mobile`; it was not changed without confirmed App Store ownership and migration decision.
- No Xcode/macOS/CocoaPods environment is available; signing Team ID, certificates, provisioning profiles, capabilities, archive validation and device permission prompts remain unverified.

Blockers: macOS/Xcode runner, approved bundle/team identity, provisioning and signed archive evidence.