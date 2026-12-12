# D1-R13 — Mobile assets, branding and version consistency

**Status: COMPLETE for source-level consistency; product identity approval remains open.**

- Replaced text placeholder `assets/icons/app_icon.png` with the existing brand asset `assets/ICON.png`.
- Generated a padded transparent adaptive foreground and corrected `flutter_launcher_icons` keys to supported `adaptive_icon_foreground`, `adaptive_icon_background`, `remove_alpha_ios`; removed invalid `android_adaptive_icon` and `ios_marketing`.
- Black adaptive background preserves the white mark.
- Aligned active version metadata to `5.2.0`; pubspec remains `5.2.0+1`.
- Removed documentation references to a missing `install.command`.
- Generic app ID `com.bicrypto.mobile` remains unchanged pending approval.