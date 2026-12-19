<div align="center">

<img src="screenshots/logo.png" alt="FolioPDF App Icon" width="96" height="96" />

# FolioPDF

**A native, offline-first macOS PDF editor for Apple Silicon.**

[![Latest Release](https://img.shields.io/github/v/release/riyad-tech/FolioPDF-Releases?label=Version&color=1F2937)](https://github.com/riyad-tech/FolioPDF-Releases/releases/tag/v1.0.2)
[![macOS](https://img.shields.io/badge/macOS-14.0%2B%20Apple%20Silicon-374151?logo=apple&logoColor=white)](https://github.com/riyad-tech/FolioPDF-Releases/releases/tag/v1.0.2)
[![DMG Size](https://img.shields.io/badge/DMG-7.9%20MB-4B5563)](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v1.0.2/FolioPDF-1.0.2.dmg)
[![License](https://img.shields.io/badge/License-Proprietary-6B7280)](LICENSE)

[**Download v1.0.2 (DMG)**](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v1.0.2/FolioPDF-1.0.2.dmg) · [**Website**](https://riyad-tech.github.io/FolioPDF-Releases/) · [**All Releases**](https://github.com/riyad-tech/FolioPDF-Releases/releases) · [**Installation**](INSTALLATION.md) · [**FAQ**](docs/FAQ.md)

*100% local · Zero cloud · Zero telemetry · Developed by [Riyad Hasan](https://github.com/riyad-tech).*

</div>

---

> **Official Distribution Repository:** This repository hosts public macOS binary releases, checksums, documentation, and third-party license notices for FolioPDF. The source repository is private. FolioPDF is independently developed and is not affiliated with Wondershare.

## Download

| Release | Build | Platform | File | Size | SHA-256 |
|---|---:|---|---|---:|---|
| **[v1.0.2](https://github.com/riyad-tech/FolioPDF-Releases/releases/tag/v1.0.2)** *(Latest)* | 102 | macOS 14.0+ (`arm64`) | [`FolioPDF-1.0.2.dmg`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v1.0.2/FolioPDF-1.0.2.dmg) | 7.9 MB | `c464c48c3c78de1939dce21b2b07430e2c970be44a58c392d39a8c22572b2f52` |
| [v1.0.1](https://github.com/riyad-tech/FolioPDF-Releases/releases/tag/v1.0.1) | 101 | macOS 14.0+ (`arm64`) | [`FolioPDF-1.0.1.dmg`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v1.0.1/FolioPDF-1.0.1.dmg) | 7.9 MB | `ca06c039c69cecdd21e40e6805b0ef07ee62dd2c0c8365053edd6c401bbf9208` |
| [v1.0.0](https://github.com/riyad-tech/FolioPDF-Releases/releases/tag/v1.0.0) | 100 | macOS 14.0+ (`arm64`) | [`FolioPDF-1.0.0.dmg`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v1.0.0/FolioPDF-1.0.0.dmg) | 7.8 MB | `4101dd33f9c349ca208b926a8063d91899218c2c64db2a92aae52c6742e666f2` |
| [v0.7.0](https://github.com/riyad-tech/FolioPDF-Releases/releases/tag/v0.7.0) *(Archived MIT)* | 70 | macOS 14.0+ (`arm64`) | [`FolioPDF-v0.7.0-macos-arm64.zip`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v0.7.0/FolioPDF-v0.7.0-macos-arm64.zip) | 6.0 MB | `bc5b1b0cd870ba9bc07141945191f3e5cb5a3c56c67774572e7dbd60b1052116` |

Checksums file: [`SHA256SUMS.txt`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v1.0.2/SHA256SUMS.txt) · Sparkle ZIP: [`FolioPDF-1.0.2-macos-arm64.zip`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v1.0.2/FolioPDF-1.0.2-macos-arm64.zip)

```bash
shasum -a 256 FolioPDF-1.0.2.dmg
```

> **Signing Notice:** FolioPDF `v1.0.0` is **ad-hoc signed** and is **not notarized by Apple**. macOS Gatekeeper may display a security warning on first launch. See [Installation Instructions](#installation) below.  
> **GitHub Packages:** GitHub Packages does not provide a native macOS `.dmg` or generic binary registry. See [docs/DISTRIBUTION.md](docs/DISTRIBUTION.md) for the full evaluation.

---

## Main Features

- **Native macOS Workspace:** Five-region SwiftUI + AppKit interface with multi-document tabs, 5 reading themes, Light & Dark modes, and 7 collapsible drawers (`Thumbnails`, `Comments`, `Bookmarks`, `Fields`, `Attachments`, `Search`, `Layers`).
- **Genuine PDF Editing:** Powered by pinned `arm64` PDFium (`chromium/8206`) with in-memory loading/saving. Inline multiline text insertion and editing, overlay-only drag-to-move and 8-handle resize, live color/font/style inspector, image insert/resize/replace/delete, and permanent top-level redaction.
- **Annotations & Tool Cursors:** 14+ annotation types (highlight, underline, strikethrough, squiggly, sticky notes, typewriter, text box, smooth freehand ink, shapes, directional arrows, stamps), geometry-aware **Annotation Eraser** with hover highlight, custom haloed AppKit cursors, and full undo/redo.
- **Offline OCR & Conversion:** Local Apple Vision OCR, searchable PDF generation, marquee OCR Area, Core Image Enhance Scan (before/after preview), native offline DOCX/XLSX export, PNG/JPEG/TIFF/TXT/HTML/RTF export, and Batch Convert.
- **Organize, Optimize & Compare:** Full-canvas thumbnail grid, Crop, Merge, Cross-Merge, Split, Compress PDF (lossless & lossy with no-bloat guard), Watermarks, Headers & Footers, Bates Numbering, Batch Rename, and side-by-side Document Comparison.
- **Security, Forms & Signatures:** AcroForm authoring/filling, embedded attachments, handwritten & PKCS#7/CMS digital signatures, interactive OCG layers, and optional `qpdf` AES-256 R6 encryption and repair.
- **macOS Integration:** Native Default PDF Application setup, Finder/Dock file opening, and Sparkle 2 opt-in update framework.

---

## Screenshots

<p align="center">
  <img src="screenshots/home.png" alt="FolioPDF Home Screen" width="49%" />
  <img src="screenshots/edit.png" alt="FolioPDF Edit Mode" width="49%" />
</p>
<p align="center">
  <img src="screenshots/comment.png" alt="FolioPDF Comment & Annotation Mode" width="49%" />
  <img src="screenshots/ocr.png" alt="FolioPDF Offline OCR Dialog" width="49%" />
</p>
<p align="center">
  <img src="screenshots/organize.png" alt="FolioPDF Organize Mode" width="49%" />
  <img src="screenshots/forms.png" alt="FolioPDF Forms Mode" width="49%" />
</p>

---

## Installation

1. Download **`FolioPDF-1.0.2.dmg`** from [Releases](https://github.com/riyad-tech/FolioPDF-Releases/releases/tag/v1.0.2) and verify its SHA-256 checksum.
2. Open the DMG and drag **`FolioPDF.app`** into **`/Applications`**.
3. On first launch (because the build is ad-hoc signed and not notarized):
   - Right-click **`FolioPDF.app`** in `/Applications` → **Open**, then click **Open**; **or**
   - Open **System Settings → Privacy & Security** → **Open Anyway**; **or**
   - Run:
     ```bash
     xattr -dr com.apple.quarantine /Applications/FolioPDF.app
     ```
4. *(Optional)* Install external Homebrew tools for extra engines:
   ```bash
   brew install qpdf                      # AES-256 R6 encryption, repair, attachments, OCG writes
   brew install tesseract tesseract-lang  # Optional Bengali (ben) OCR
   brew install --cask libreoffice        # Optional headless Office conversion
   ```

Full guide: [INSTALLATION.md](INSTALLATION.md)

---

## System Requirements

| Requirement | Specification |
|---|---|
| Operating System | macOS 14.0 (Sonoma) or later |
| Processor | Apple Silicon (`arm64` — M1, M2, M3, M4 or later) |
| Disk Space | ~30 MB for `FolioPDF.app` (`7.8 MB` DMG download) |
| Network | Not required (100% offline) |

---

## Version History & Changelog

See [CHANGELOG.md](CHANGELOG.md) for complete release notes and [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md) for honest scope disclosures.

## FAQ

See [docs/FAQ.md](docs/FAQ.md) for common questions about Gatekeeper, privacy, optional tools, text editing, and default app setup.

## Support & Bug Reporting

- **Bug reports & feature requests:** [Open an issue](https://github.com/riyad-tech/FolioPDF-Releases/issues) using the provided templates (do not attach personal or confidential PDFs).
- **Support guide:** [SUPPORT.md](SUPPORT.md)
- **Security disclosures:** [SECURITY.md](SECURITY.md)

## License & Third-Party Notices

- **FolioPDF (`v1.0.0`+):** Governed by the [FolioPDF Proprietary Software License](LICENSE) (`Copyright © 2026 Riyad Hasan. All rights reserved.`).
- **Historical `v0.7.0`:** Originally published under the MIT License ([LICENSE-v0.7.0-MIT.txt](LICENSE-v0.7.0-MIT.txt)); those prior MIT permissions remain unchanged.
- **Third-Party Components:** PDFium (BSD-3-Clause), Sparkle 2 (MIT), and optional external tools remain under their own licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
