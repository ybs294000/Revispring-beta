# Revispring — offline study workspace

**Unlocked Android beta · 1.3.0 · Android 8.0+ · about 5.1 MB**

[Download APK](https://github.com/ybs294000/Revispring-beta/releases/download/v1.3.0-beta.1/Revispring-1.3.0-beta.apk) · [Release details and checksum](https://github.com/ybs294000/Revispring-beta/releases/tag/v1.3.0-beta.1) · [Testing guide](TESTING.md) · [Report a problem](https://github.com/ybs294000/Revispring-beta/issues/new?template=bug_report.md)

A native study workspace for subjects/chapters, quizzes, flashcards, notes, Q&A recall, spaced revision, focus timers and planning. This download repository contains the APK and testing information; the development source is not included.

## Included

- Single/multiple-choice and true/false quizzes, configurable marking/hints/timers/shuffling/feedback, saved attempts, review and retry.
- Flashcards, Markdown notes/sheets, Q&A, scoped adaptive/fixed/weekday recall and optional reminders/timer alerts.
- Offline maths/chemistry, local raster/plain SVG images, Markdown/image ZIP imports, full/selected image bundles and common legacy/current Anki packages.
- Named exam presets, bulk moves/deletes, optional verified automatic backups and conservative storage cleanup. All conveniences are unlocked in this beta.
- Light/dark/system appearance, Sky white/light blue and Forest palettes, large-text navigation and optional permission explanations.

Anki support is a bounded common subset. Unsupported audio/video, scripts/add-ons/custom constructs are surfaced as warnings; this is not a replacement Anki runtime or FSRS implementation. Notion/Obsidian imports cover common Markdown/image exports, not arbitrary databases/plugins. Decks support up to 10,000 cards within byte limits; JSON text is capped at 20 MiB. Audio playlists and AI are not included.

## Installation and data

Use Android's normal package installer and follow its security prompts. Do not disable Play Protect or antivirus software. This is minified release code with a development signature, not a Play Store installation. Device/organisation installation policies can vary.

Back up important existing data before updating. Same-key 1.2 installations can update without uninstalling; both emulator upgrades retained their collection counts. Do not uninstall to work around an update error before exporting. Uninstalling clears private data. Use a bundle with images: JSON/standalone Markdown contain references without image bytes. A future Play-signed installation may need backup/re-import.

No app account, backend, ads, analytics, Internet or billing permission. Purchases cannot run in this beta; the Play SDK is excluded. Optional notifications/precise timer access and a selected backup folder are explained in Settings. A cloud storage provider you choose operates under its own terms. Full backups may contain history and original imported Anki fields; review exports before sharing.

## Verification and feedback

180 core JVM tests and 145 Android tests on each Android 8/API26 and Android 17/API37 emulator passed without failures, errors or skips. Builds, signature, permission and 16-KiB native alignment checks passed. Exact signed-APK checks cover quiz/flashcard/focus recovery, real file pickers, modern Anki import/export, Markdown/image notes, media backup and background timer behavior. An independent official Anki installation verified interoperability. Limited light/dark visual checks are complete; physical-phone/OEM/TalkBack and broader real-content feedback are still welcome.

This is early sideload feedback, separate from Google Play closed testing. No Play publication or live paid purchase is claimed. Read [TESTING.md](TESTING.md) for useful cases.

![Offline note with image and equation in the Sky theme](screenshots/note-1.3-light.png)

[Preserved 1.2 fallback](https://github.com/ybs294000/Revispring-beta/releases/tag/v1.2.0-beta.1). Its assets remain unchanged and do not contain 1.3 rich-content features. Do not downgrade an installation containing important data without a compatible backup.
