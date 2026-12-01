# Revispring

![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Offline first](https://img.shields.io/badge/Study-offline_first-246B55)
[![MIT License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

An offline Android study workspace for quizzes, flashcards, rich notes and planned recall. Keep material on your device, focus on the content and move it between tools with portable exports.

No required account, advertisements or analytics SDK. Optional AI uses a personal Groq key, is off by default and sends only reviewed, selected text. Ordinary study works offline.

![Verified cases](https://img.shields.io/badge/Checks-382_JVM_%2B_354_cases_per_API-246B55)

## Screenshots

<p>
  <img src="docs/screenshots/1.4/quiz-light.png" width="240" alt="Quiz question with readable answer choices and compact navigation" />
  <img src="docs/screenshots/1.4/exam-plan-light.png" width="240" alt="Exam planning dialog showing a reviewed two-task study proposal" />
  <img src="docs/screenshots/1.4/notes-dark-large-text.png" width="240" alt="Dark distraction-free note reading at enlarged system text size" />
</p>

Authentic, visually reviewed captures from the signed 1.4.0 APK. [Capture context and review notes](docs/screenshots/1.4/README.md).

## Download

[Revispring 1.4.0 APK](https://github.com/ybs294000/Revispring-beta/releases/download/v1.4.0/Revispring-1.4.0.apk) · [Release and checksum](https://github.com/ybs294000/Revispring-beta/releases/tag/v1.4.0) · [Licenses archive](https://github.com/ybs294000/Revispring-beta/releases/download/v1.4.0/Revispring-1.4.0-notices.zip) · [Phone checklist](TESTING.md) · [Report a problem](https://github.com/ybs294000/Revispring-beta/issues/new?template=bug_report.md)

Version 1.4.0 requires Android 8.0 or newer. The APK is about 6.6 MB and uses a development signing identity for sideload testing. This repository distributes packages and testing documentation; it does not contain the native development source.

## Study tools

- Subjects and chapters, search/tags, favourites/pins, backlinks and related content.
- Eight quiz types, marking/hints/timers/shuffling, resumable attempts, historical review and retry incorrect answers.
- Basic/reversed/cloze/typed/template/image-occlusion flashcards and optional audio cues.
- Markdown/math/images, Q&A, revision sheets and adjustable focus reading.
- Audio recording/import, bookmarks, chapter playlists and background media controls.
- PDF reading, page bookmarks, sidecar annotations and printable study exports.
- Exams/syllabus, bounded study plans, recall workload controls, local insights, goals and calendar.
- Optional reminders/timer alerts, private-default widgets, shortcuts and light/dark/AMOLED appearance.
- Trash, independent copies, durable editor undo/recovery and verified manual/automatic media backups.

Common Markdown/image exports and legacy/current Anki packages are supported with validation and warnings. Arbitrary Anki scripts/add-ons, full Notion databases, Obsidian plugins, OCR, transcription and unlimited archives are outside the implementation. See [release details](RELEASE.md) for verification boundaries.

## Installation and data

Follow Android's normal installation/security prompts. Do not disable Play Protect or uninstall important data to bypass a signature conflict. Before updating, export a full-library media ZIP outside the app and keep another copy. JSON/standalone Markdown do not contain image/audio/PDF originals. A differently signed installation may require explicit export/import.

Selected exports can contain private study content; an audio excerpt bundle includes its full original recording. Review files before sharing. [Privacy information](PRIVACY.md) describes local storage, optional permissions and selected AI transmission. [The phone checklist](TESTING.md) covers audibility, headset/OEM behavior, notifications, personal files and TalkBack.

## License

Project code is licensed under [MIT](LICENSE). Bundled components retain their [third-party notices](THIRD_PARTY_NOTICES.md). Imported study material retains its original ownership and permissions. Preserved older packages remain in [release history](https://github.com/ybs294000/Revispring-beta/releases).
