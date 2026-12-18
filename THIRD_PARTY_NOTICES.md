# Third-Party Notices — FolioPDF `v1.0.0`

Original FolioPDF source code and assets are licensed under the [FolioPDF Proprietary Software License](LICENSE) (`Copyright © 2026 Riyad Hasan. All rights reserved.`). The historical `v0.7.0` release (commit `2f3bdc3`) remains under the MIT License under which it was originally published. FolioPDF contains zero proprietary code, assets, or licensing mechanisms from any commercial PDF editor.

The third-party components listed below remain governed strictly by their own respective licenses:

## Bundled Dependencies
1. **PDFium** (`chromium/8206`, `161.0.8206.0`, `arm64` macOS, no V8)
   - **License:** BSD-3-Clause (full notices bundled in `FolioPDF.app/Contents/Resources/Licenses/pdfium/`)
   - **Packaging:** `bblanchon/pdfium-binaries` — MIT License
   - **Linking:** Dynamic (`@rpath/libpdfium.dylib`)
   - **SHA-256:** `ff8b91a67548f723170700a4b6ca68d4facf40c12996b503f33b7a8b440fbc45`
2. **Sparkle 2** (`2.11.0`, universal `arm64`/`x86_64` macOS)
   - **License:** MIT License (full notice bundled in `FolioPDF.app/Contents/Resources/Licenses/sparkle/LICENSE`)
   - **Source:** https://github.com/sparkle-project/Sparkle
   - **Linking:** Dynamic (`@rpath/Sparkle.framework/Versions/B/Sparkle`)
   - **SHA-256:** `f5328479d1cc4474e22ee872b4bba05f1db736490aedf9edfa50cf07f98a6c15`

## Apple macOS System Libraries (Not Redistributed)
- `SwiftUI`, `AppKit`, `PDFKit`, `CoreGraphics`, `CoreImage`, `CoreText`, `Vision`, `Security`, `CryptoKit`, `OSLog`
- **SQLite3** (`/usr/lib/libsqlite3.dylib`) — Public Domain
- **zlib** (`/usr/lib/libz.1.dylib`) — zlib License

## Optional External CLI Tools (User-Installed via Homebrew, Not Redistributed)
- **qpdf** (`12.4.3`) — Apache-2.0
- **Tesseract OCR** + `tesseract-lang` — Apache-2.0
- **LibreOffice** (`soffice`) — MPL-2.0

See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) for the complete transitive PDFium notice list.
