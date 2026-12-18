# FolioPDF — Official macOS Releases

**A native, offline-first macOS PDF editor for Apple Silicon (`arm64`).**  
*Developed by [Riyad Hasan](https://github.com/riyad-tech). Copyright © 2026 Riyad Hasan. All rights reserved.*

> **Note:** This is the **public binary distribution and release-notes repository** for FolioPDF.  
> It contains compiled macOS release downloads, SHA-256 checksums, installation instructions, update metadata, and required third-party license notices. The FolioPDF source repository is private.

---

## Product Overview

FolioPDF is an independent native macOS PDF editor built with Swift 6, SwiftUI + AppKit, PDFKit, PDFium, Apple Vision, Security.framework, SQLite3, and Sparkle 2.

- **100% Local & Private:** All PDF viewing, editing, OCR, conversion, and signing run locally on your Mac with zero cloud dependency and zero telemetry.
- **Native Editing & Annotations:** Edit existing PDF text and images directly in the content stream, annotate with 14+ tools, erase annotations, and permanently redact top-level text/image objects.
- **Offline OCR & Conversion:** Local Apple Vision OCR, searchable PDF generation, scan enhancement, native DOCX/XLSX export, and image/text/HTML/RTF export.
- **Security, Forms & Signatures:** Optional `qpdf` AES-256 R6 encryption and repair, AcroForm authoring/filling, embedded attachments, handwritten signatures, and PKCS#7 / CMS digital signatures.
- **Organize & Batch:** Page reorder, crop, merge, cross-merge, split, compress, watermarks, headers/footers, Bates numbering, document comparison, and batch processing.

*FolioPDF is independently developed and is not affiliated with Wondershare.*

---

## Downloads

Download official releases from the **[Releases](https://github.com/riyad-tech/FolioPDF-Releases/releases)** page.

- **System requirements:** macOS 14.0 (Sonoma) or later on Apple Silicon (`arm64`).
- **Installation & Gatekeeper:** See [INSTALLATION.md](INSTALLATION.md).
- **Known limitations:** See [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md).
- **Support & feedback:** See [SUPPORT.md](SUPPORT.md).

---

## Automatic Updates

Future releases of FolioPDF include opt-in Sparkle 2 automatic update checks verified with EdDSA signatures against `https://riyad-tech.github.io/FolioPDF-Releases/appcast.xml`. Automatic downloading and installation are disabled by default; updates install only after explicit user approval.

---

## Licensing

- **FolioPDF (current & future versions):** Original FolioPDF binaries and assets are governed by the [FolioPDF Proprietary Software License](LICENSE) (`Copyright © 2026 Riyad Hasan. All rights reserved.`).
- **Historical `v0.7.0` release:** The archived `v0.7.0` release was originally published under the MIT License ([LICENSE-v0.7.0-MIT.txt](LICENSE-v0.7.0-MIT.txt)). Those prior MIT permissions remain unchanged for copies of `v0.7.0`.
- **Third-Party Components:** PDFium (BSD-3-Clause), Sparkle 2 (MIT), and optional external tools (`qpdf`, `tesseract`, `LibreOffice`) remain under their own licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
