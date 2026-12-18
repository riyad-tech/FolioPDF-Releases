# Frequently Asked Questions

### Why does macOS show a security warning on first launch?
FolioPDF `v1.0.0` is **ad-hoc signed** and is **not** signed with a paid Apple Developer ID certificate or notarized by Apple. macOS Gatekeeper flags un-notarized downloads from the internet. Always verify the SHA-256 checksum first, then right-click `FolioPDF.app` in `/Applications` → **Open**, or run:
```bash
xattr -dr com.apple.quarantine /Applications/FolioPDF.app
```

### Does FolioPDF upload my PDFs to the cloud?
No. All viewing, editing, OCR, conversion, encryption, and signing happen **100% locally** on your Mac with zero telemetry or cloud accounts.

### Does FolioPDF support Intel Macs?
No. FolioPDF is built specifically for **Apple Silicon (`arm64`)** running **macOS 14.0 (Sonoma)** or later.

### Why are `qpdf`, Tesseract, and LibreOffice optional Homebrew installs?
They are external CLI tools with separate licenses and large footprints. Keeping them optional keeps the FolioPDF installer compact (`7.8 MB` DMG) while still giving you full AES-256 R6 encryption/repair (`qpdf`), Bengali OCR (`tesseract`), and headless Office conversion (`libreoffice`) when installed.

### Can FolioPDF edit any text inside a PDF?
FolioPDF edits genuine top-level PDF text objects directly in the content stream via PDFium. Color, opacity, size, and position changes preserve embedded/subset fonts in place. If you change characters in an embedded subset font lacking those glyphs, FolioPDF substitutes a clean standard font and warns you. Automatic paragraph reflow across separate PDF text runs and text nested inside Form XObjects are not currently supported.

### How do I make FolioPDF my default PDF app?
On first launch (after the one-time Welcome screen), FolioPDF offers to set itself as your default PDF handler using macOS's native consent API. You can also change it anytime in **Settings → General → Default PDF Application**, or in Finder (**select any PDF → Get Info (⌘I) → Open with → FolioPDF → Change All…**).

### Where is the source code?
The FolioPDF source repository is private (`Copyright © 2026 Riyad Hasan. All rights reserved.`). The historical `v0.7.0` release was originally published under the MIT License and remains archived with its MIT license on the Releases page.
