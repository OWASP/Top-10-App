# Beta handoff — OWASP Top 10 Pocket Guide

**Recorded:** 10 Dec 2026 · **Owner decisions by:** project leader
**Purpose:** state of beta readiness, so any session (including Claude CLI) can continue without re-deriving it.

## Decisions made

| Item | Decision | Where recorded |
|---|---|---|
| Source licence | GPL-3.0 kept. Relicensing later needs consent of all copyright holders. | `open-questions.md` L1 |
| Package ID | `org.owasp.top10app` (repo is under `github.com/OWASP`). Alternative allowed by the user: a GitHub-based ID. | `open-questions.md` N2 |
| Version | `0.1.0+1` (versionName 0.1.0, versionCode 1) | `pubspec.yaml` |
| Draft banner | Kept until the content is signed off. Not removed for beta. | — |
| Signing key | Generated locally, outside the repo (see below). Organisation key is required before any public or Play distribution. | `open-questions.md` R1 |
| Stale test APK | `build/app/outputs/apk/release/app-release.apk` deleted (security item M-05). | `security-test-report.md` |

## Done in the repo

- `android/app/build.gradle.kts`: `namespace` and `applicationId` = `org.owasp.top10app`.
- `MainActivity.kt` moved to `android/app/src/main/kotlin/org/owasp/top10app/` (via `git mv`).
- `android/key.properties` written (gitignored) and points to the keystore below.
- `pubspec.yaml` version `0.1.0+1`.
- `open-questions.md`: L1 and N2 marked decided.

## Signing material (NOT in the repo)

- Keystore: held outside the repository by the build owner (RSA 4096, alias `top10-pocketguide`, JKS, about 25 years validity).
- Passwords: stored separately from the keystore, in the build owner's password manager. Never paste into chat, commits or docs.
- **Back up both files** to a password manager and an offline copy. Losing the keystore means no update can ever ship under this ID.

## Not verified yet

- No Flutter on this machine, so `flutter analyze`, `flutter test` and a release build have **not** been run after the package rename.
- The release APK has not been produced with the new keystore.

## Next steps (in order)

1. Install Flutter 3.47.7 (pinned in `.fvmrc`), JDK 21 and Android SDK 36.
2. From the repo root: `flutter pub get`, `flutter analyze`, `flutter test`. All must pass.
3. Build a release APK: `flutter build apk --release`. It should succeed (keystore present).
4. Verify the signature: `apksigner verify --print-certs build/app/outputs/flutter-apk/app-release.apk`. The DN must be `CN=OWASP Top 10 Pocket Guide`, not `CN=Android Debug`.
5. Confirm `aapt dump badging` shows `package: name='org.owasp.top10app' versionName='0.1.0'`.
6. Confirm written permission from OWASP for `org.owasp.top10app` and the Play developer account owner (O2/R2).
7. Update stale references to the placeholder ID: `README.md` (status line), `docs/project/status.md`, `docs/stakeholders/project-summary.md`, `docs/stakeholders/build_deck.py`. Leave `docs/security/security-test-report.md` and `security-test-methodology.md` as historical records, with a note that they describe `com.example.top_10_app`.
8. Content review (M1/C1): 0 of 60 risks signed off. The draft banner stays until this is done.

## Upgrade rule

Any build with `com.example.top_10_app` is a different app. Uninstall it before installing `org.owasp.top10app`.

## Open decisions still blocking release

- R1 owner for the organisation keystore (the local one is for beta only).
- R2 Play developer account.
- R3 privacy statement and store listing.
- C1 SME reviewers for all six editions.
- L3 licence for documentation and the SME packet (currently unlicensed by default).
- L4 third-party notices review.
- O4/O5 public contact route and security-report recipient.
