# Revispring — offline study workspace

**Early Android beta · 1.2.0 · Android 8.0+ · about 2.3 MB**

[**Download the APK**](https://github.com/ybs294000/Revispring-beta/releases/download/v1.2.0-beta.1/Revispring-1.2.0-test.apk) · [Release page](https://github.com/ybs294000/Revispring-beta/releases/tag/v1.2.0-beta.1) · [Testing checklist](TESTING.md) · [Report a problem](https://github.com/ybs294000/Revispring-beta/issues/new?template=bug_report.md)

An offline study workspace for subjects, quizzes, flashcards, Markdown notes, Q&A recall, spaced revision, focus timers and daily plans. Android 8.0+ required. Approximately 2.3 MB.

## Download and installation

Download Revispring-1.2.0-test.apk from this release. The accompanying SHA256SUMS.txt identifies the exact file. Install it using Android's normal package-installer process; Android may request permission for your browser/file app to install this downloaded APK. Follow the device's security prompts. We do not ask you to disable Play Protect or antivirus software.

This is minified release code with a local development signature, distributed for early feedback. It is not published on Google Play. Installation requirements can vary by device, organisation policy and region. Export a JSON backup before uninstalling or replacing an existing installation that contains important material.

## Data and permissions

This build has no account, advertisements, analytics or Internet permission. Study data stays in the app on your device unless you export it through Android's file picker. A chosen cloud file provider may transfer an exported backup under its own terms. Notifications and precise timer access are optional. Camera, microphone, contacts, location and all-files access are not requested. Android automatic cloud backup is disabled, so use the in-app full JSON export before uninstalling or changing phones.

## What was verified

For this exact packaged 1.2.0 candidate: 62 JVM engine tests and 69 Android tests on each of Android 8/API26 and Android 17/API37 passed. Release builds, database migration/upgrade, saved quiz answers across process death, real file-picker export/import, background timer delivery and denied-notification/no-replay checks passed. Representative light/dark and 200% text screens were inspected. These are emulator checks, not a claim that every phone or workflow is bug-free.

Feedback is especially welcome on installation, real keyboards, longer study content, manufacturer battery restrictions, accessibility and your preferred file provider.

## Feedback

Use TESTING.md for a short checklist. Open a GitHub issue or reply to the original tester invitation with your phone model, Android version, app version, steps, expected result and actual result. Screenshots help with visual issues. Avoid posting your private study material or personal data in a public report.

The planned Pro upgrade and its presets/bulk/automatic-backup tools are not in this APK yet. No purchases, BYOK AI, image support or Anki import are included. Participation is free. Sideload testing does not count toward Google's later Play closed-test requirement.

## Screenshots

These screenshots use sample quiz content.

| Library | Quiz |
|---|---|
| <img src="screenshots/library.png" width="300" alt="Library with a sample science subject and bottom navigation"> | <img src="screenshots/quiz.png" width="300" alt="Single-choice sample quiz with readable answer options"> |

## Repository purpose

This repository hosts public beta information and release downloads. The development source is maintained separately. This beta download does not grant a source-code licence. No Play Store release or independent security certification is claimed.
