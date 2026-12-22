# Changelog — FolioPDF

All notable public releases of **FolioPDF** are documented here.

## [2.0.2] — 2026-12-22

One-click automatic local AI runtime installation and streaming model download release for **macOS (ARM64)** and **Windows (x64)**.

### Added & Fixed
- **One-Click AI Model Download & Automatic Runtime Setup:** Clicking **Download** on any model now runs a real 12-state automatic workflow (`CheckingRuntime` → `RuntimeInstalling` → `RuntimeStarting` → `Connecting` → `ModelDownloading` → `ModelVerifying` → `ModelInstalled`), downloading official SHA-256-verified Ollama (`Ollama.dmg` / `OllamaSetup.exe`), launching the native OS installer, starting Ollama locally on `127.0.0.1:11434`, and automatically continuing the model download with live MB / % / speed progress, Cancel, and Retry.
- **Sparkle Auto-Update (`Build 202`):** Published EdDSA-signed `FolioPDF-v2.0.2-macos-arm64.zip` and updated `appcast.xml`.

---

## [2.0.1] — 2026-12-22

Cross-platform Folio AI UI integration and Sparkle update release for **macOS (ARM64)** and **Windows (x64)**.

### Added & Fixed
- **macOS Folio AI UI:** Dedicated Folio AI entry in the Home sidebar, far-left document mode rail, top bar, and **Tool → Folio AI… (`⌘⇧I`)** menu, with 6-tab local Ollama workspace, open-PDF indexing, clickable page citations, guided setup, and explicit download confirmation.
- **Windows Folio AI UI:** Dedicated Folio AI entry in the WinUI 3 top bar, Home sidebar, and document mode rail wired to the native M6 `FolioAiViewModel` and `folio_ffi.dll`.
- **Sparkle Auto-Update (`Build 201`):** Published EdDSA-signed `FolioPDF-v2.0.1-macos-arm64.zip` and updated `appcast.xml` so existing `v1.0.2` and `v2.0.0` installations upgrade cleanly.

---

## [2.0.0] — 2026-12-22

Major cross-platform release bringing **FolioPDF** to both **macOS (Apple Silicon ARM64)** and **Windows (x64)** on a unified, offline-first native engine.

### Highlights
- **Cross-Platform Native Releases:** Official standalone packages for **macOS ARM64** (`FolioPDF-v2.0.0-macos-arm64.tar.gz`) and **Windows x64** (`FolioPDF-v2.0.0-windows-x64.zip`) with verified `SHA256SUMS.txt`.
- **Advanced PDF Editing & Page Organization:** Content-stream text & image editing, UTF-16BE bookmarks (including Bengali/Unicode), page labels, page replacement, and XFDF annotations & review.
- **Forms, Redaction & Security:** AcroForm authoring/filling, PDF JavaScript inspection & sanitization, permanent object-level redaction, AES-256 R6 granular encryption, and PKCS#7/CMS digital signature verification.
- **Offline Multilingual OCR & Searchable PDF:** Embedded Tesseract 5 OCR (`eng`, `ben`, `ara`, `hin`) with searchable PDF invisible text-layer generation and adaptive Bengali OCR quality expansion.
- **Document Export, Import & Batch Conversion:** Export PDFs to PNG, JPEG, TIFF, and TXT; native offline import from DOCX, XLSX, PNG, JPEG, multipage TIFF, and TXT (plus optional local LibreOffice PPTX); memory-aware batch conversion with pause/resume/cancel, crash recovery, and JSON/CSV reports.
- **Professional PDF Tools:** Deep PDF Inspector, Optimization Analyzer, 6-Profile Compression with signed-PDF guard, Safe Non-Overwriting Repair, Two-Step Cleanup Preview + Apply, 8 Workflow Presets, and 10 Review Stamps.
- **Productivity Workspace:** Local Document Library, Tabbed Session & Crash Recovery, offline Cross-Document Search, Preferences & Shortcut Conflict Detection, Unified Task Center, and page-linked notes.
- **Folio AI (Optional Local Ollama):** Strictly loopback-only (`127.0.0.1:11434`) local AI runtime integration with hybrid document indexing, citation-verified Q&A, summarization, study assistant, structured JSON extraction, and AI security scanning.

### Documented Limitations in Version 2.0
- Real local Ollama model inference was **NOT TESTED** in automated release QA (Ollama was not installed on the build host).
- Interactive desktop GUI visual smoke testing was **NOT TESTED** in headless release QA.
- Optional LibreOffice PPTX runtime conversion was **NOT TESTED**.
- Packages are currently unsigned / ad-hoc signed pending Apple Developer ID notarization and Windows Authenticode signing.

---

## [1.0.2] — 2026-12-19
- macOS Apple Silicon (`arm64`) stability, security, and auto-updater release.

## [1.0.1] — 2026-12-19
- macOS Apple Silicon (`arm64`) maintenance update.

## [1.0.0] — 2026-12-18
- Initial macOS Apple Silicon (`arm64`) production release.

## [0.7.0] — 2026-12-18
- Historical MIT-licensed macOS Apple Silicon release.
