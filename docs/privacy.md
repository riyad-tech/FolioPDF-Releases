# Privacy & Security — FolioPDF

FolioPDF is built for confidential documents where cloud uploads are not acceptable.

- **100% Local Processing:** Every PDF feature executes locally on your Mac or Windows PC.
- **Zero Cloud Uploads & Zero Telemetry:** FolioPDF never uploads user documents, extracts analytics, or tracks usage.
- **Strictly Loopback-Only Folio AI:** Optional Folio AI connects exclusively to local Ollama at `http://127.0.0.1:11434` (`localhost`). Any remote or cloud URL is rejected before opening a socket.
- **Permanent Redaction:** Redacted text and objects are permanently destroyed rather than hidden under visual overlays.
- **Untrusted PDF Protection:** Embedded PDF JavaScript is never executed and can be inspected and stripped cleanly.
- **Atomic File Safety:** File-modifying operations avoid overwriting source PDFs in place and clean temporary files safely.

For vulnerability reporting, see [SECURITY.md](../SECURITY.md).
