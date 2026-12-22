<div align="center">

<img src="assets/screenshots/logo.png" alt="FolioPDF Logo" width="88" />

# FolioPDF

**A native, offline-first cross-platform PDF editor, converter, and local AI document workspace for macOS and Windows**

[![Latest Release](https://img.shields.io/github/v/release/riyad-tech/FolioPDF-Releases?color=2563EB&label=Version)](https://github.com/riyad-tech/FolioPDF-Releases/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-14.0%2B%20Apple%20Silicon%20(ARM64)-000000?logo=apple&logoColor=white)](docs/installation/macos.md)
[![Windows](https://img.shields.io/badge/Windows-10%2F11%20(x64)-0078D6?logo=windows&logoColor=white)](docs/installation/windows.md)
[![Offline First](https://img.shields.io/badge/Privacy-100%25%20Local%20%C2%B7%20Zero%20Cloud-16A34A)](docs/privacy.md)
[![License](https://img.shields.io/badge/License-Proprietary%20Binary%20Distribution-374151)](LICENSE)

**Official Public Distribution Repository · Version 2.0.1 (`v2.0.1`)**  
*Developed by [Riyad Hasan](https://github.com/riyad-tech).*

</div>

---

## Download FolioPDF (Version 2.0.1)

> **Integrity Verification:** Always verify your downloaded package against `SHA256SUMS.txt` before extracting or running.

| Platform | Architecture | Package | Download |
|---|---|---|---|
| **macOS** | Apple Silicon (`ARM64`) | Standalone `.tar.gz` (`21 MB`) | [FolioPDF-v2.0.1-macos-arm64.tar.gz](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.1/FolioPDF-v2.0.1-macos-arm64.tar.gz) |
| **Windows** | 64-bit (`x64`) | Standalone `.zip` (`39 MB`) | [FolioPDF-v2.0.1-windows-x64.zip](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.1/FolioPDF-v2.0.1-windows-x64.zip) |
| **Checksums** | All Platforms | `SHA-256` Manifest | [SHA256SUMS.txt](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.1/SHA256SUMS.txt) |

- Browse all releases: [GitHub Releases](https://github.com/riyad-tech/FolioPDF-Releases/releases)
- Quick download & checksum guide: [downloads/README.md](downloads/README.md)

---

## Product Overview

**FolioPDF** is a fast, native desktop PDF application built for **both macOS (Apple Silicon ARM64) and Windows (x64)**. Every document operation — reading, editing, annotations, forms, multilingual OCR, document import/export, batch conversion, compression, repair, permanent redaction, AES-256 encryption, PKCS#7 signature verification, workspace search, and optional local Folio AI — executes **locally on your computer** with zero cloud uploads and zero telemetry.

---

## Key Features (Version 2.0.1)

- **Professional PDF Editing & Page Organization:** Edit text and replace images in the PDF content stream, manage Unicode/Bengali UTF-16BE bookmarks and page labels, and reorder, replace, extract, split, merge, or crop pages.
- **Annotation, Review & Forms:** Rich annotation tools with XFDF import/export, AcroForm authoring/filling, and PDF JavaScript security inspection & sanitization.
- **Offline Multilingual OCR & Searchable PDF:** Embedded Tesseract 5 OCR generating invisible searchable PDF text layers, including a dedicated Bengali (`ben`) adaptive OCR quality pipeline alongside English (`eng`), Arabic (`ara`), and Hindi (`hin`).
- **Import, Export & Batch Conversion:** Export PDFs to PNG, JPEG, TIFF, and TXT; natively import DOCX, XLSX, PNG, JPEG, multipage TIFF, and TXT to PDF (plus optional local LibreOffice PPTX conversion); convert batches with memory-aware scheduling, pause/resume/cancel, crash recovery, and JSON/CSV reports.
- **Advanced Professional PDF Tools:** Deep PDF Inspector, Optimization Analyzer, 6-Profile Compression (with signed-PDF protection), Safe Non-Overwriting Repair, Two-Step Cleanup Preview + Apply, 8 Workflow Presets, and 10 Review Stamps.
- **Productivity Workspace:** Local Document Library (favorites, pins, collections, tags, relink), Tabbed Session & Crash Recovery, offline Cross-Document Search, Preferences & Shortcut Conflict Detection, Unified Task Center, and page-linked notes.
- **Folio AI (Optional, Strictly Local):** Loopback-only (`http://127.0.0.1:11434`) Ollama integration for local Q&A with citations, hierarchical summarization, study assistant, structured JSON extraction, and AI security scanning.

Full feature breakdown: [docs/features.md](docs/features.md)

---

## Screenshots

Genuine macOS captures of FolioPDF:

<p align="center">
  <img src="assets/screenshots/home.png" alt="FolioPDF Home" width="49%" />
  <img src="assets/screenshots/edit.png" alt="FolioPDF Edit Mode" width="49%" />
</p>
<p align="center">
  <img src="assets/screenshots/comment.png" alt="FolioPDF Annotations" width="49%" />
  <img src="assets/screenshots/ocr.png" alt="FolioPDF Offline OCR" width="49%" />
</p>
<p align="center">
  <img src="assets/screenshots/forms.png" alt="FolioPDF Forms" width="49%" />
  <img src="assets/screenshots/organize.png" alt="FolioPDF Organize Pages" width="49%" />
</p>

> *Note:* Windows WinUI 3 desktop screenshots and live Folio AI UI captures are omitted in this release because automated Version 2.0.1 release QA ran in headless environments. No mockups are substituted.

---

## Installation Instructions

### macOS (Apple Silicon ARM64)
1. Download [`FolioPDF-v2.0.1-macos-arm64.tar.gz`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.1/FolioPDF-v2.0.1-macos-arm64.tar.gz) and [`SHA256SUMS.txt`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.1/SHA256SUMS.txt).
2. Verify checksum and extract:
   ```bash
   shasum -a 256 -c SHA256SUMS.txt --ignore-missing
   tar -xzf FolioPDF-v2.0.1-macos-arm64.tar.gz
   ```
3. All native shared libraries are bundled with `@loader_path` relative linkage — **no Homebrew installation is required**.
4. **Unsigned / Ad-hoc Build Note:** On first launch, right-click → **Open** (or run `xattr -dr com.apple.quarantine` on the extracted folder).

Full guide: [docs/installation/macos.md](docs/installation/macos.md)

### Windows (x64)
1. Install the [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and [Windows App SDK Runtime](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/downloads) if not already present.
2. Download [`FolioPDF-v2.0.1-windows-x64.zip`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.1/FolioPDF-v2.0.1-windows-x64.zip) and [`SHA256SUMS.txt`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.1/SHA256SUMS.txt).
3. Verify checksum in PowerShell:
   ```powershell
   Get-FileHash .\FolioPDF-v2.0.1-windows-x64.zip -Algorithm SHA256
   ```
4. Extract to a local folder (e.g., `%LOCALAPPDATA%\FolioPDF\`) and run `FolioPDF.Windows.exe`. All required native DLLs and `tessdata` are bundled.
5. **Unsigned Build Note:** If Windows Defender SmartScreen prompts, confirm the SHA-256 hash, then choose **More info** → **Run anyway**.

Full guide: [docs/installation/windows.md](docs/installation/windows.md)

---

## System Requirements & Supported Platforms

| Requirement | macOS | Windows |
|---|---|---|
| **Operating System** | macOS 14.0 (Sonoma) or later | Windows 10 (1809+) or Windows 11 |
| **Architecture** | Apple Silicon (`arm64`) | 64-bit (`x64`) |
| **RAM** | 8 GB minimum (16 GB+ for larger local AI models) | 8 GB minimum (16 GB+ for larger local AI models) |
| **Optional Runtimes** | Ollama (Folio AI), LibreOffice (PPTX import) | `.NET 8` Desktop Runtime, Windows App SDK, Ollama (Folio AI), LibreOffice (PPTX import) |

---

## Folio AI — Local Privacy Overview

Folio AI is **100% optional** and **strictly local**:
- **Zero Cloud APIs:** Your documents, prompts, and embeddings never leave your computer.
- **Loopback-Only Enforcement:** Folio AI connects exclusively to local Ollama on `http://127.0.0.1:11434` (`localhost`); remote endpoints are blocked at parse time.
- **No Forced Bloat:** Large AI models are not bundled in the installer; you install Ollama and pull models only if you choose to enable Folio AI.

---

## Privacy, Security & Honest Disclosures

- **Permanent Redaction:** Object-level redaction permanently removes underlying text and bytes.
- **No Untrusted PDF JavaScript Execution:** Embedded JavaScript is never executed and can be inspected and stripped.
- **Cryptography:** AES-256 R6 encryption with granular permissions and PKCS#7/CMS `/ByteRange` digital signature verification.
- **Current Version 2.0.1 Limitations (Honest Disclosure):**
  - **Real Local Ollama Inference:** `NOT TESTED` in automated release QA (Ollama was not installed on the build host; loopback protocol & synthetic local server tests passed).
  - **Interactive Desktop GUI Testing:** `NOT TESTED` in automated release QA (headless verification environments).
  - **Optional LibreOffice PPTX Runtime:** `NOT TESTED` (LibreOffice was not installed on the build host).
  - **Code Signing:** `v2.0.1` binaries are unsigned / ad-hoc signed pending Apple Developer ID notarization and Windows Authenticode signing.

See [docs/privacy.md](docs/privacy.md), [SECURITY.md](SECURITY.md), and [docs/troubleshooting.md](docs/troubleshooting.md).

---

## Version History & Support

- **Version History:** See [CHANGELOG.md](CHANGELOG.md).
- **Troubleshooting:** See [docs/troubleshooting.md](docs/troubleshooting.md).
- **Bug Reports & Feature Requests:** [Open an Issue](https://github.com/riyad-tech/FolioPDF-Releases/issues).
- **Support:** See [.github/SUPPORT.md](.github/SUPPORT.md).
- **License & Third-Party Notices:** See [LICENSE](LICENSE), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
