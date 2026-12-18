# Third-Party Licenses — FolioPDF

FolioPDF is an independent macOS application. It contains **zero** proprietary source code, assets, or licensing mechanisms from any commercial PDF editor.

---

## Active Bundled / Linked Dependencies (v1.0.0)

### 1. Apple macOS SDK (System Frameworks)
- `SwiftUI`, `AppKit`, `PDFKit`, `CoreGraphics`, `CoreImage`, `CoreText`, `Vision`, `Security`, `OSLog` — provided by macOS.
- **SQLite3** — Public Domain (linked from macOS system library `libsqlite3`).
- **zlib** — zlib License (linked from macOS system library `libz`, used for OpenXML ZIP packaging in `FolioZip.swift`).

### 2. PDFium (`chromium/8206`, version `161.0.8206.0`, `arm64` macOS, no V8)
- **License:** BSD-3-Clause (see full text bundled inside `FolioPDF.app/Contents/Resources/Licenses/pdfium/pdfium.txt` and `Vendor/PDFium/licenses/pdfium.txt`).
- **Binary Packaging:** `bblanchon/pdfium-binaries` — **MIT License** (Copyright 2014–2025 Benoit Blanchon; see `WRAPPER_MIT.txt`).
- **SHA-256 of pinned archive (`pdfium-mac-arm64.tgz`):** `ff8b91a67548f723170700a4b6ca68d4facf40c12996b503f33b7a8b440fbc45`
- **Transitive Permissive Notices (all copied into `Contents/Resources/Licenses/pdfium/`):**
  - `abseil.txt` (Apache-2.0)
  - `agg23.txt` (BSD/Anti-Grain Geometry)
  - `dragonbox-Apache2-LLVM.txt` / `dragonbox-Boost.txt` (Apache-2.0 / BSL-1.0)
  - `fast_float.txt` (Apache-2.0 / MIT / BSL-1.0)
  - `freetype.txt` (FreeType License)
  - `harfbuzz.txt` (Old MIT)
  - `highway.txt` (Apache-2.0)
  - `icu.txt` (Unicode-DFS-2016)
  - `lcms.txt` (MIT)
  - `libjpeg_turbo.ijg` / `libjpeg_turbo.md` (IJG / BSD-3-Clause / zlib)
  - `libopenjpeg.txt` (BSD-2-Clause)
  - `libpng.txt` (libpng License)
  - `llvm-libc.txt` (Apache-2.0 with LLVM Exception)
  - `simdutf.txt` (Apache-2.0 / MIT)
  - `zlib.txt` (zlib License)

### 3. Sparkle 2 (`2.11.0`, universal `arm64`/`x86_64` macOS)
- **License:** MIT License (see full text bundled inside `FolioPDF.app/Contents/Resources/Licenses/sparkle/LICENSE` and `Vendor/Sparkle/LICENSE`).
- **SHA-256 of pinned archive (`Sparkle-for-Swift-Package-Manager.zip`):** `f5328479d1cc4474e22ee872b4bba05f1db736490aedf9edfa50cf07f98a6c15`
- **Source:** https://github.com/sparkle-project/Sparkle

---

## External Optional CLI Tools (Not Bundled)
- **`qpdf` (`12.4.3`, installed via Homebrew at `/opt/homebrew/bin/qpdf`)** — **Apache-2.0** (active in Phase 7 for AES-256 R6 encryption/decryption, structural validation/repair, embedded attachments, and OCG JSON visibility writes).
- **`LibreOffice` (`soffice`, optional via Homebrew)** — **MPL-2.0** (optional headless Office conversion).
- **`Tesseract` + `tesseract-lang` (optional via Homebrew)** — **Apache-2.0** (optional Bengali OCR where Apple Vision Rev 3 lacks `bn`).
