# D1-R14 — Mobile dependencies and supply chain

**Status: BLOCKED / PARTIAL.**

- `pubspec.yaml` and `pubspec.lock` are present; no dependency versions were upgraded.
- YAML syntax and lockfile presence verified. Launcher icon configuration cross-checked against the package's published schema.
- No `flutter pub get`, analyzer, SBOM, license inventory, vulnerability/advisory scan or transitive dependency resolution ran because Flutter/Dart tooling is unavailable.
- The materialized `ios/.symlinks/plugins` tree was preserved in the offline working copy; root `.gitignore` excludes generated symlinks from future source commits.

Open: dependency/license/advisory review and SBOM on pinned Flutter tooling. Do not upgrade dependencies without compatibility evidence.