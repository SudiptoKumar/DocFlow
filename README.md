<div align="center">

<img src=".github/assets/logo.png" alt="DocFlow logo" width="128" height="128" />

# DocFlow

**Write, convert and read documents on Android — all local.**

A native Android document studio: Markdown editor with rich preview, PDF and
DOCX import, scanned-PDF OCR, export to PDF/DOCX/HTML, and read-aloud.
Your documents stay on your phone.

[![Android](https://img.shields.io/badge/Android-Kotlin%20%2B%20Compose-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#build-locally)
[![Local first](https://img.shields.io/badge/Local-first-0f766e?style=for-the-badge)](#privacy-and-safety)
[![CI](https://img.shields.io/github/actions/workflow/status/SudiptoKumar/DocFlow/build-apk.yml?style=for-the-badge&label=APK%20build)](https://github.com/SudiptoKumar/DocFlow/actions)

[Download APK builds](https://github.com/SudiptoKumar/DocFlow/actions) · [Releases](https://github.com/SudiptoKumar/DocFlow/releases)

</div>

## Screenshots

<div align="center">

<img src=".github/assets/screenshot-desktop.png" alt="DocFlow preview card with main features" width="760" />

| Phone preview |
| :---: |
| <img src=".github/assets/screenshot-phone.png" alt="DocFlow phone preview card" width="300" /> |

</div>

## Features

| Feature | What it does |
| --- | --- |
| Markdown editor | Native editor with autosave and rich preview |
| HTML mode | HTML input and preview |
| PDF import | Text extraction with PdfBox-Android |
| Scanned PDF OCR | ML Kit OCR with Android PdfRenderer |
| DOCX | Import and export Word documents |
| Export | PDF, DOCX, HTML, Markdown and plain text |
| Read aloud | Android Text-to-Speech |
| Snapshots | Version history with line-based diff and restore |
| Find and replace | Search inside the document |
| LaTeX and tables | Insert math and build Markdown tables |
| Zen mode | Distraction-free writing |
| Outline | Heading outline / mind-map style view |
| DuoFlow | English + Bangla mixing, validation, interwoven and side-by-side modes |

## How it works

1. **Open or create** a document — Markdown, HTML, PDF or DOCX.
2. **Edit** with autosave, snapshots and find-and-replace.
3. **Preview** rich Markdown, including Mermaid and KaTeX in the preview.
4. **Export or listen** — PDF/DOCX/HTML export, copy, or read aloud.

## Privacy and safety

- The document engine is local. No account or cloud service is required for
  editing, import, preview, OCR or export.
- Files stay on the device unless you export or share them yourself.

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Kotlin |
| UI | Jetpack Compose |
| PDF | PdfBox-Android, Android PdfRenderer |
| OCR | ML Kit |
| Build | Android Gradle Plugin 9.4, JDK 17, API 37 SDK |
| CI | GitHub Actions APK build and unit tests |

## Build locally

Use Android Studio with JDK 17 and an Android SDK that supports API 37.

```bash
gradle :app:assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`

## Project structure

```text
app/        Android app source (editor, engines, export, theme)
.github/    APK build workflow and README assets
docs/       Documentation
```

## Author

**Sudipto Kumar (Karn)**

[Portfolio](https://sudiptokumar.vercel.app) · [GitHub](https://github.com/SudiptoKumar) · [LinkedIn](https://www.linkedin.com/in/sudipto-kumar) · [Support](https://buymeacoffee.com/sudiptokumar)

---

## Developer notes

## Native parity notes

Some browser-only internals from the original app were replaced with native equivalents. The editor is native Compose instead of CodeMirror. Mermaid/KaTeX rendering is handled by the preview WebView so the rich preview can remain close to the original. Function-plot fences are preserved as code with a clear fallback message in the Android build.

The first version intentionally keeps the document engine local. No Supabase dependency is required for core editing, import, preview, OCR or export.

## Build locally

Use Android Studio with JDK 17 and an Android SDK that supports API 37.

From the project root:

```bash
gradle :app:assembleDebug
```

The generated APK is:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## GitHub Actions

The repository contains `.github/workflows/build-apk.yml`.

Every push/PR builds the debug APK, runs the unit tests, and uploads the APK as a workflow artifact. A tag such as `v1.0.0` also creates a GitHub Release and attaches the debug APK. The workflow uses current Node 24-compatible GitHub Actions versions.

A production-signed release can be added later with `DOCFLOW_KEYSTORE_BASE64`, `DOCFLOW_KEYSTORE_PASSWORD`, and `DOCFLOW_KEY_ALIAS` GitHub secrets without changing the app source.

## Repository structure

```text
DocFlow/
├── app/
│   ├── src/main/java/com/sudiptokumar/docflow/
│   │   ├── MainActivity.kt
│   │   ├── MarkdownEngine.kt
│   │   ├── FileEngine.kt
│   │   ├── DocFlowModels.kt
│   │   ├── DuoFlowEngine.kt
│   │   ├── DiffEngine.kt
│   │   ├── Storage.kt
│   │   ├── PdfWriter.kt
│   │   └── ui/theme/Theme.kt
│   └── src/main/res/
├── .github/workflows/build-apk.yml
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## Build-fix notes

The supplied CI log failed before compilation because AGP 9.4 already provides built-in Kotlin, while the module also applied `org.jetbrains.kotlin.android`. That duplicate Kotlin extension caused `Cannot add extension with name 'kotlin'`. The project is now migrated to AGP 9+ built-in Kotlin and keeps only the Compose compiler plugin.

The Markdown engine also avoids Android framework-only helpers so its JVM unit tests can execute on GitHub Actions without Android “method not mocked” failures.


## Build 1.0.5
Fixed the Compose `Modifier.clip()` import used by the restored design UI.
