# Revispring 1.4.0

Native Android study workspace for quizzes, flashcards, rich notes and scheduled recall. Ordinary study is offline and requires no account. Optional personal-key AI requires network and explicit reviewed requests.

## Package

| Property | Value |
| --- | --- |
| Android | 8.0 / API 26 or newer |
| Version / code | 1.4.0 / 14 |
| APK bytes | 6,556,091 |
| APK SHA-256 | `5716067cf437fea49238117f77c51ecadff3ff301dc33ed52e0adf52e184ae93` |
| Data | Room 6, JSON 6, media ZIP 2 |
| Signing | Development identity for sideload testing |

The APK is minified, non-debuggable and 16 KiB aligned. Static signature, packaged-credential-pattern and development-harness exclusion checks pass. No advertising or analytics SDK is included.

## Verification

- 382 JVM engine tests pass, with no failures, errors or skips. Debug/release lint, APK assembly and bundle generation pass.
- API 37 has passing evidence for all 354 distinct native cases: 351 in the intact full report, with the remaining three in a clean targeted rerun after synchronization repairs. Application bytes are identical; original failures are retained. This is not a single 354/0 invocation.
- API 26 native regression passes all 354 cases in one full run, with zero failures, errors or skips. Exact APK runtime acceptance also passes.
- Exact signed APK checks on both APIs pass compressed Anki import/export with independent official Anki, Markdown/images, audio/background controls/recording, PDF recovery, quiz/card/focus recovery and actual file-provider export/restore. API 37 additionally passes real background timer delivery with denial/no replay; API 26 has native alarm/worker coverage.
- All eight physical quiz flows pass on both APIs. Self-assessment persists after restart without rewriting the original completion result. Saved exams on both APIs produce reviewed 120-minute plans and no duplicate proposals after restart. API 26 resumes the final deduplication assertion after a touch-helper repair; the original proposal and final hierarchy remain separate evidence.
- Both APIs pass four actual AI process-stop scenarios each, using a synthetic transport. Separate real synthetic Groq requests previously passed through the compiled transport; credentials and personal content are not included in evidence.

[Authentic reviewed screenshots](docs/screenshots/1.4/README.md) identify their package and device context. The [phone checklist](TESTING.md) covers audibility, headset routes, OEM notifications, TalkBack and personal files. Emulator evidence does not establish those hardware/provider properties or Google Play approval.

## Data and compatibility

Export a full-library media ZIP outside the app before updating. JSON alone does not contain image/audio/PDF originals. A differently signed installation may require explicit export/import; do not uninstall your only copy to bypass a signature conflict.

Common Markdown/image exports and legacy/current Anki packages are supported with validation and warnings. Full Notion databases, Obsidian plugins, arbitrary Anki scripts/add-ons, OCR, transcription and unrestricted PDF editing are outside the implementation. See [privacy](PRIVACY.md), [license](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md).

Published 1.2 and 1.3 packages remain unchanged in release history.
