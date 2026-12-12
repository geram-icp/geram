# ZARID Mobile Day 1 Report Suite — 2026-12-12

Canonical input: `zarid-mobile-offline-working.zip`  
Input SHA-256: `7c1cce17ebec467a8d5db136d3b174f43c37c4bd0c9646282e082bb2819db726`  
Remediated working ZIP SHA-256: `821f93e393d90365c0bbbcdb1d4bfcc65ffc8dab27a24d7353b43c10d51aae8c`  
Per-entry manifest SHA-256: `c587bb37e0980566287097f5e541b0296839e4c0c9575a13cdb195fab2e27d66`

**Overall:** Mobile static remediation PARTIAL; NOT RELEASE READY.

1. [D1-R01-ARCHIVE-IDENTITY ](D1-R01-ARCHIVE-IDENTITY.md)
2. [D1-R02-ARCHIVE-SAFETY-INVENTORY ](D1-R02-ARCHIVE-SAFETY-INVENTORY.md)
3. [D1-R03-SOURCE-INVENTORY ](D1-R03-SOURCE-INVENTORY.md)
4. [D1-R04-TOOLCHAIN-TEST-BASELINE ](D1-R04-TOOLCHAIN-TEST-BASELINE.md)
5. [D1-R05-RUNTIME-CONFIGURATION ](D1-R05-RUNTIME-CONFIGURATION.md)
6. [D1-R06-ANDROID-READINESS ](D1-R06-ANDROID-READINESS.md)
7. [D1-R07-IOS-READINESS ](D1-R07-IOS-READINESS.md)
8. [D1-R08-AUTH-SESSION-SECURITY ](D1-R08-AUTH-SESSION-SECURITY.md)
9. [D1-R09-WEBSOCKET-REALTIME ](D1-R09-WEBSOCKET-REALTIME.md)
10. [D1-R10-ORDER-SPOT-SAFETY ](D1-R10-ORDER-SPOT-SAFETY.md)
11. [D1-R11-WALLET-ECO-SAFETY ](D1-R11-WALLET-ECO-SAFETY.md)
12. [D1-R12-PAYMENT-LOG-PRIVACY ](D1-R12-PAYMENT-LOG-PRIVACY.md)
13. [D1-R13-ASSETS-BRANDING-VERSION ](D1-R13-ASSETS-BRANDING-VERSION.md)
14. [D1-R14-DEPENDENCY-SUPPLY-CHAIN ](D1-R14-DEPENDENCY-SUPPLY-CHAIN.md)
15. [D1-R15-RELEASE-GATE-CLOSEOUT ](D1-R15-RELEASE-GATE-CLOSEOUT.md)

## Evidence and limits

- Mobile ZIP: 11,254,798 bytes; 3,642 entries; ZIP integrity PASS.
- Safe inventory: no traversal/absolute paths, symlinks, duplicate paths, nested archives or case collisions.
- Static checks: YAML, JSON, XML, plist, PNG, Podfile syntax, shell syntax and Gradle wrapper JAR integrity PASS.
- Flutter/Dart/JDK/Gradle/Xcode/CocoaPods unavailable; Dart analysis, tests and platform release builds were NOT RUN.
- Historical `zarid-mobile.zip` and canonical Web ZIP raw bytes were unavailable; no legacy delta or unified Day 1 closeout is claimed.
- No Production/server/database/customer/provider/Mainnet/store action was performed.
- Full CSV manifest and unified source patch are retained as separate local audit artifacts.


## Source-link identity recheck

- [Dropbox link identity check 001](DROPBOX-LINK-IDENTITY-001.md) — current shared link resolves to the canonical filename and matching 11,254,798-byte size. This metadata-only check does not replace the prior byte-level SHA-256 verification.
