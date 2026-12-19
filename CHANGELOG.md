# Changelog

All notable public releases of **FolioPDF** for macOS (Apple Silicon `arm64`).

---

## [v1.0.2] — Build 102 (2026-12-19)

Fixes duplicate application windows and duplicate document tabs when opening PDFs from Finder, Dock drag-and-drop, or "Open With".

### Fixed
- Switched primary workspace scene from `WindowGroup` to single-instance `Window("FolioPDF", id: "main-workspace")` with `.handlesExternalEvents(matching: ["*"])` and primary window activation.
- Added centralized `DocumentOpenCoordinator` with symlink/Unicode/case URL canonicalization, batch deduplication, in-flight duplicate rejection, and dual-delivery burst coalescing.
- Added `applicationShouldHandleReopen(_:hasVisibleWindows:)` and preserved multi-tab workspace, unsaved-document safety, security-scoped resource lifecycle, and recent documents.

### Downloads
- `FolioPDF-1.0.2.dmg` (`7.9 MB`, `8,261,511` bytes) — SHA-256: `c464c48c3c78de1939dce21b2b07430e2c970be44a58c392d39a8c22572b2f52`
- `FolioPDF-1.0.2-macos-arm64.zip` (`7.9 MB`, `8,335,803` bytes) — SHA-256: `8d4bfc56f75ca242388e5d40cff336bdc65be11f08cfde37ceeee9686935e10d`
- `SHA256SUMS.txt`

---

## [v1.0.1] — Build 101 (2026-12-19)

Patch release fixing **Check for Updates** and activating the signed Sparkle 2 update feed.

### Fixed & Improved
- Published the EdDSA-signed Sparkle 2 `appcast.xml` feed (`https://riyad-tech.github.io/FolioPDF-Releases/appcast.xml`) and `FolioPDF-1.0.1-macos-arm64.zip` archive.
- Added `GitHubReleaseChecker` querying the official public GitHub Releases API for reliable latest-version detection (semantic version comparison, ignores drafts/prereleases, never misreports offline/HTTP errors as up to date).
- Upgraded **Settings → Updates** with explicit status states (`Checking...`, `You're using the latest version.`, `An update is available.`, `Unable to check for updates. Check your internet connection.`, `Update service unavailable.`, `Download failed.`), `Installed Version`, `Latest Available Version`, `Last Checked`, and **Download Release** link.

### Downloads
- `FolioPDF-1.0.1.dmg` (`7.9 MB`, `8,254,276` bytes) — SHA-256: `ca06c039c69cecdd21e40e6805b0ef07ee62dd2c0c8365053edd6c401bbf9208`
- `FolioPDF-1.0.1-macos-arm64.zip` (`7.9 MB`, `8,322,371` bytes) — SHA-256: `3e079faddd3a180d55d4c0e7d230724bae9816fd36cb132239555afff8de78e4`
- `SHA256SUMS.txt`

---

## [v1.0.0] — Build 100 (2026-12-19)

First stable public release of FolioPDF for macOS Apple Silicon (`arm64`), distributed as a proprietary binary (`Copyright © 2026 Riyad Hasan. All rights reserved.`).

### Highlights
- **Editing Engine & Performance:**
  - In-memory PDFium bridge (`FPDF_LoadMemDocument64` + memory buffer save) and single-pass page inspection (~2.6× faster on 50-page documents).
  - Inline multiline text insertion and existing-text editing with visible caret (`Cmd+Return` or click outside to commit; `Escape` to cancel).
  - Smooth overlay-only drag-to-move and 8-handle resize (with `Shift` aspect lock and proportional font-size scaling for native text).
  - Live-bound contextual toolbars with native `ColorPicker`, swatches, opacity, font family, size, Bold/Italic/Underline, and undoable annotation style edits.
  - Tool-specific, haloed AppKit cursors (Pen, Highlighter, Eraser with hover hit-area highlight, Shapes, Sticky Note, Stamp, Signature, Move, and 8 resize handles).
  - Unified `CanvasInteractionState` state machine, zoom-independent topmost-first hit testing, and smooth quadratic freehand ink.
- **Organize, Optimize & Compare:**
  - Full-canvas Organize thumbnail grid (drag-and-drop reorder, rotate, duplicate, delete, insert, extract, replace).
  - Crop Pages, Merge, Split, Cross-Merge, Compress PDF (lossless + lossy with no-bloat guard), Watermarks, Headers & Footers, Bates Numbering, Batch PDFs Hub, Batch Rename (collision guard + undo), and side-by-side Document Comparison.
  - Interactive OCG Layers visibility toggles persisted via `qpdf`.
- **Onboarding & macOS Integration:**
  - One-time Welcome sheet (with automatic migration for existing installs).
  - Separate native Default PDF Application prompt and **Settings → General → Default PDF Application** using Apple's `NSWorkspace.setDefaultApplication(at:toOpen:)` API.
  - Annotation Eraser tool, unified `AppIcon.icns`, dedicated About window with third-party notices, async bounded thumbnail cache, and Sparkle `2.11.0` opt-in update framework (EdDSA-verified).
- **Security Hardening:**
  - Overflow-safe `/ByteRange` and empty `/Contents <>` guards, `0600` `qpdf` `@argfile` password passing inside `0700` `TempVault`, symlink-escape and null-byte attachment sanitization, and 50 MB streaming attachment extraction cap.

### Download
- `FolioPDF-1.0.0.dmg` (`7.8 MB`) — SHA-256: `4101dd33f9c349ca208b926a8063d91899218c2c64db2a92aae52c6742e666f2`
- `SHA256SUMS.txt`

---

## [v0.7.0] — Build 70 (2026-12-18) *(Historical MIT Release)*

Archived release covering Phases 1–7 (5-region macOS workspace, PDFKit reader, SQLite3 library, PDFium editing & permanent redaction, Apple Vision OCR & Enhance Scan, native DOCX/XLSX export, optional `qpdf` AES-256 R6 encryption/repair, AcroForms, attachments, and handwritten/PKCS#7 signatures).

- Originally published under the MIT License ([LICENSE-v0.7.0-MIT.txt](LICENSE-v0.7.0-MIT.txt)).
- `FolioPDF-v0.7.0-macos-arm64.zip` (`6.0 MB`) — SHA-256: `bc5b1b0cd870ba9bc07141945191f3e5cb5a3c56c67774572e7dbd60b1052116`
