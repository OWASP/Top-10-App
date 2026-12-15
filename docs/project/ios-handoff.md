# iOS handoff — OWASP Top 10 Pocket Guide

**Recorded:** 15 Dec 2026 · **Status:** iOS platform folder generated; **not built or run** (no macOS or Xcode on the machine that prepared it).
**Owners:** Russell Tait (iOS lead) and Marc Daniel Sevigny (engineering and release; iOS).
**Branch:** `iOS` (fast-forwarded from `main` at the same commit).

## What is already in place

| Item | State |
| --- | --- |
| `ios/` Flutter platform folder | Generated with Flutter 3.47.7 (`flutter create --platforms=ios`) |
| Bundle identifier | `org.owasp.top10app` in all six `PRODUCT_BUNDLE_IDENTIFIER` entries (matches Android) |
| Display name | `OWASP Top 10 Pocket Guide` (matches Android label) |
| Deployment target | iOS 15.0 (scaffold default; confirm) |
| Network and tracking | No ATS exceptions, no network permission keys, no analytics or ads SDKs |
| Accessibility settings button | Dart side handles a missing channel and shows a neutral message; no native iOS handler yet |

Shared Dart code is platform-neutral: Riverpod, `go_router`, Drift (`drift_flutter`), and the bundled content. There is no `dart:io` or platform branching in `lib/`.

## Steps on a Mac (in order)

1. Install Xcode (current stable), its command-line tools, and the CocoaPods/Swift Package setup that the Flutter 3.47.7 template uses.
2. From the repo root with the pinned SDK: `flutter pub get`, then `cd ios && pod install` only if a `Podfile` is added. The current scaffold has none.
3. `flutter analyze` and `flutter test` must still pass on the Mac (expect 34 passing).
4. `flutter build ios --no-codesign --debug`. Fix any compile errors this surfaces.
5. In Xcode, open `ios/Runner.xcworkspace`. Set the signing team to the organisation's Apple developer account. Confirm the bundle ID is `org.owasp.top10app` and version `0.1.0` (1).
6. Run on the iOS Simulator (iPhone, current iOS) and on one physical iPhone. Check that the app launches, bookmarks and progress persist across a restart, and the quiz works.
7. **Accessibility, real device:** VoiceOver on, Dynamic Type at the largest size, reduce motion, and high contrast. Confirm labels are read, touch targets are at least 44 pt, and nothing clips.
8. **Accessibility settings button:** on iOS there is no equivalent deep link to VoiceOver settings. Decide the iOS behaviour: either open the app's own Settings page (`UIApplication.openSettingsURLString`) through a small native handler on the same channel, or hide the button on iOS. Update `lib/features/accessibility/` to match.
9. **Privacy manifest:** add `ios/Runner/PrivacyInfo.xcprivacy` declaring no tracking and no collected data. Check which required-reason APIs the Drift/SQLite and Flutter plugins use, and declare them. Add the file to the Runner target in Xcode.
10. Confirm the iOS app is covered by the same security review as Android (`docs/security/`) before any distribution. Re-run the assessment on the release build.

## Gates before any iOS distribution

These match the Android release gates in `status.md`:

- Content is `final` (every risk has named reviewers): see `docs/sme-review/`.
- Organisation confirms permission for the bundle ID `org.owasp.top10app`, and the Apple developer account owner is named (open question O2/R2).
- App Store listing and privacy statement are written (R3).
- Code licence is settled (L1 is marked decided as GPL-3.0; confirm before publishing).

## Warnings for the iOS developer

- Do not copy `android/key.properties` or any keystore into the iOS project. iOS signing uses Apple certificates only.
- `ios/Flutter/` contains generated files with local paths. They are git-ignored by `ios/.gitignore`; do not commit them.
- The draft banner stays until content is final. It must appear on iOS too.
