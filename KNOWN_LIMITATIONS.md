# FolioPDF — Known Limitations (`v1.0.0`)

1. **Ad-Hoc Code Signing (Not Notarized):** Distributed without a paid Apple Developer ID certificate. macOS Gatekeeper requires right-click → **Open** (or `xattr -dr com.apple.quarantine`) on first launch.
2. **External Homebrew CLI Tools:** `qpdf` (`12.4.3`), `tesseract`, and `libreoffice` are invoked from Homebrew rather than bundled inside `FolioPDF.app`.
3. **Redaction Scope:** `PDFiumExecutor.redactRects` removes intersecting top-level text and image objects with `FPDF_NO_INCREMENTAL`, but does **not** recursively redact inside nested Form XObjects (`FPDF_PAGEOBJ_FORM`), vector paths, metadata, annotations, or attachments.
4. **Bengali OCR (`bn`):** Apple Vision Rev 3 lacks Bengali (`bn`). Install `brew install tesseract tesseract-lang` to enable the built-in `TesseractBridge` fallback.
5. **PDF Permissions Are Advisory:** AES-256 R6 / AES-128 permission flags are enforced only by compliant readers, not absolute DRM.
6. **Memory & APFS Erasure:** Passwords are held transiently in ARC-managed Swift `String` values (perfect memory erasure is not claimed). Zero-overwriting `qpdf` `@argfile` temp files is best-effort under APFS copy-on-write (enable FileVault for volume-level protection).
7. **No XFA Forms:** XFA forms are detected and flagged via `hasXFA`, not rendered or edited.
8. **Digital Signatures:** Offline verification reports revocation as `"Not checked (offline)"`. RFC 3161 TSA timestamps, direct Keychain signing without `.p12` export, and visual `/Widget` annotation linking for `/Sig` remain pending future releases.
9. **Lossy Compression:** Medium/High/Maximum/Custom presets rasterize full pages (preserving searchable text via invisible CoreText) rather than rewriting individual XObject streams in place. Use `Low (Lossless)` to preserve editable annotations and AcroForms.
10. **Document Comparison:** Line-level text diff per aligned page; pixel-level visual-only differences are not highlighted.
11. **Office Exports:** Native DOCX export does not embed inline images; native XLSX export does not reconstruct merged cell spans. Strict PDF/A-2b validation (`CV-07`) is not included.
12. **Independent Implementation:** Inspired by the observable workflow of Wondershare PDFelement `12.1.28`, FolioPDF is **independently developed and is not affiliated with Wondershare**. Cloud/proprietary features (Wondershare Cloud, Spaces, Agreement, AI Tools, Template Store) are intentionally omitted.
