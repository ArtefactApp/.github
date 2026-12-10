<div align="center">

<img src="https://raw.githubusercontent.com/ArtefactApp/Artefact/main/docs/media/artefact-icon.png" alt="Artefact" width="104">

# Artefact

**Free, open-source PDF reader and document editor for Android.**

PDFs, Word, Excel and PowerPoint files, notes, lists, photos and voice memos on one desk.
Everything stays on your phone.

<p>
  <a href="https://github.com/ArtefactApp/Artefact/releases/latest"><b>Download</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/ArtefactApp/Artefact">Source</a>
  &nbsp;·&nbsp; <a href="https://github.com/ArtefactApp/Artefact/releases">Releases</a>
  &nbsp;·&nbsp; <a href="https://github.com/ArtefactApp/Artefact/discussions">Discussions</a>
  &nbsp;·&nbsp; <a href="https://github.com/ArtefactApp/Artefact/blob/main/CONTRIBUTING.md">Contribute</a>
</p>

<p>
  <a href="https://github.com/ArtefactApp/Artefact"><img src="https://img.shields.io/github/stars/ArtefactApp/Artefact?style=flat-square&color=FF9F0A" alt="GitHub stars"></a>
  <a href="https://github.com/ArtefactApp/Artefact/releases/latest"><img src="https://img.shields.io/github/v/release/ArtefactApp/Artefact?style=flat-square&color=0A84FF&label=latest%20release&include_prereleases" alt="Latest release"></a>
  <a href="https://github.com/ArtefactApp/Artefact/releases"><img src="https://img.shields.io/github/downloads/ArtefactApp/Artefact/total?style=flat-square&color=BF5AF2&label=downloads" alt="Downloads from GitHub releases"></a>
  <a href="https://github.com/ArtefactApp/Artefact/blob/main/LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-30D158?style=flat-square" alt="MIT or Apache-2.0 license"></a>
  <img src="https://img.shields.io/badge/status-beta-FF9F0A?style=flat-square" alt="Beta">
</p>

</div>

## What Artefact is

Artefact is an Android app for reading, signing and editing PDFs, opening and editing Word and Excel files, and keeping notes, to-do and shopping lists, photos and voice memos in one place. It has no ads and no account system, and it does not declare Android's `INTERNET` permission, so it cannot reach the network.

It is the next version of [ClearPDF](https://github.com/ArtefactApp/Artefact/tree/clearPDF) and installs over it as an update, keeping your files and settings. Artefact is in beta.

## Core features

| | |
|---|---|
| **PDF** | Read, search, select and copy text. Highlight, draw, add shapes and notes, and edit the PDF's own text. Fill forms, and sign with a drawn, typed or certificate signature. Merge, split, compress, protect and organise pages. On-device OCR for scans. |
| **Word and Markdown** | Open `.docx`, `.doc`, `.odt`, `.rtf`, Markdown and text. Edit paragraphs in place with bold, italic, lists, alignment and headings. Save as Word, OpenDocument, RTF, HTML, Markdown, text or PDF. |
| **Excel** | Open `.xlsx`, `.xls`, `.xlsb`, `.ods` and `.csv`. Edit values and formulas that recalculate, format cells, and insert rows and columns. Save as Excel or CSV, or export to PDF. |
| **PowerPoint** | View `.pptx` slides, present full screen, search, and export to PDF. |
| **Notes, lists, photos, voice** | Quick notes, to-do and shopping lists you tick on the desk, voice memos with a waveform, photo notes and a photo editor. |
| **Quick Preview** | Open a file from WhatsApp, Gmail or a file manager and it appears as a floating card over that app. Drag it up to open it in Artefact. |

## Technology

- **Engine.** Rust. The PDF crates (`pdfcraft-*`) and the mobile bridge `artefact-mobile` are built into one native library, `libartefact.so`, which the app loads through [UniFFI](https://github.com/mozilla/uniffi-rs). Word, PowerPoint, Excel and image work go through the WordCraft, DeckCraft, GridCraft and LightCraft engines by [storytold](https://github.com/storytold). The app never parses a document itself; it asks the engine.
- **App.** Kotlin and Jetpack Compose, with liquid-glass surfaces and Material 3 Expressive motion.
- **Text recognition.** On-device OCR with models bundled in the app.
- **Platform.** Android 10 (API 29) or newer. Eleven languages: English, Arabic, German, Spanish, French, Italian, Portuguese (Brazil and Portugal), Russian, Simplified Chinese and Vietnamese.
- **Offline by rule.** CI fails any build whose APK requests `INTERNET`.

The code guide is [CODE.md](https://github.com/ArtefactApp/Artefact/blob/main/CODE.md), and the design guide is [DESIGN.md](https://github.com/ArtefactApp/Artefact/blob/main/DESIGN.md).

## Install

Download the APK for your device from the [latest release](https://github.com/ArtefactApp/Artefact/releases/latest). Most current phones need `arm64-v8a`.

| APK suffix | For |
|---|---|
| `-arm64-v8a.apk` | Most current 64-bit ARM phones and tablets |
| `-armeabi-v7a.apk` | 32-bit ARM devices |
| `-x86_64.apk` / `-x86.apk` | x86 emulators and devices |
| `-universal.apk` | A larger package with every supported ABI |

To get updates automatically, [add Artefact to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/ArtefactApp/Artefact). The README has [ADB install steps](https://github.com/ArtefactApp/Artefact#install-the-latest-apk-via-adb) too.

## Repositories

| Repository | Contents |
|---|---|
| [**Artefact**](https://github.com/ArtefactApp/Artefact) | The Android app (`android/`), the Rust engine (`engine/`), docs, and store listings in nine languages (`fastlane/`) |

## Contribute

Bug reports, ideas and focused pull requests are welcome.

- Read [CONTRIBUTING.md](https://github.com/ArtefactApp/Artefact/blob/main/CONTRIBUTING.md) first. It covers the build, the design and code rules, and what a pull request needs.
- Open a [bug report](https://github.com/ArtefactApp/Artefact/issues/new?template=bug_report.yml) or a [feature request](https://github.com/ArtefactApp/Artefact/issues/new?template=feature_request.yml).
- For anything large, start a [discussion](https://github.com/ArtefactApp/Artefact/discussions) so the approach can be agreed before you write code.
- Everyone taking part follows the [Code of Conduct](https://github.com/ArtefactApp/Artefact/blob/main/CODE_OF_CONDUCT.md).

## Community and support

- Questions and ideas: [Discussions](https://github.com/ArtefactApp/Artefact/discussions)
- Bugs and feature requests: [Issues](https://github.com/ArtefactApp/Artefact/issues)
- Help and what to include in a report: [SUPPORT.md](https://github.com/ArtefactApp/Artefact/blob/main/SUPPORT.md)
- Security problems, privately: [report a vulnerability](https://github.com/ArtefactApp/Artefact/security/advisories/new) and read [SECURITY.md](https://github.com/ArtefactApp/Artefact/blob/main/SECURITY.md)
- Privacy: [PRIVACY.md](https://github.com/ArtefactApp/Artefact/blob/main/PRIVACY.md)

## Built on open source

Artefact is licensed under either the [MIT License](https://github.com/ArtefactApp/Artefact/blob/main/LICENSE-MIT) or the [Apache License 2.0](https://github.com/ArtefactApp/Artefact/blob/main/LICENSE-APACHE), at your option. It builds on [PdfCraft for Android](https://github.com/artcraft-android/pdfcraft-android) by the ArtCraft Team and on storytold's PdfCraft, WordCraft, DeckCraft, GridCraft and LightCraft engines. Every work it uses, with its licence, is listed in [ATTRIBUTION.md](https://github.com/ArtefactApp/Artefact/blob/main/ATTRIBUTION.md).
