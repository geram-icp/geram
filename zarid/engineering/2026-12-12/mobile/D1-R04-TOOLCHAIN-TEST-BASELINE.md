# D1-R04 — Mobile toolchain and test baseline

**Status: BLOCKED BY TOOLCHAIN.**

- Flutter SDK and Dart SDK: not installed.
- JDK/system Gradle: not available.
- Xcode/iOS SDK/CocoaPods: not available; iOS archive builds cannot run on this Linux host.
- `flutter pub get`, `dart analyze`, `flutter test`, Android APK/AAB and iOS IPA/archive builds were NOT RUN.
- Static checks PASSED: YAML, JSON, Android XML, iOS plist, Podfile Ruby syntax, shell syntax, PNG validity, Gradle wrapper JAR integrity and ZIP integrity.
- Three root test files are an insufficient demonstrated test baseline; no test result is claimed.

Next: pinned Flutter CI runner, Android SDK/JDK runner, and macOS/Xcode runner.