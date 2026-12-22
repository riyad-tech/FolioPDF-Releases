# Security Policy — FolioPDF

## Supported Versions

| Version | Platforms | Status |
|---|---|---|
| `2.0.x` | macOS (Apple Silicon ARM64) & Windows (x64) | Active |
| `1.0.x` | macOS (Apple Silicon ARM64) | Maintenance |
| `< 1.0` | macOS (Apple Silicon ARM64) | Unsupported |

## Reporting a Vulnerability

Please report security vulnerabilities **privately** using GitHub Security Advisories at:
https://github.com/riyad-tech/FolioPDF-Releases/security/advisories/new

Do **not** open public issues with exploit details or confidential user PDFs.

## Security & Privacy Model

- **100% Local Processing:** FolioPDF processes documents locally on your machine with zero cloud uploads and zero telemetry.
- **Loopback-Only Local AI:** Optional Folio AI connects exclusively to local Ollama on `127.0.0.1` / `localhost` and rejects any non-loopback endpoint.
- **No Untrusted PDF JavaScript Execution:** Embedded PDF JavaScript is never executed and can be inspected and stripped cleanly.
- **Permanent Redaction:** Object-level redaction permanently destroys underlying text and bytes rather than drawing reversible masks.
- **Cryptographic Protection:** AES-256 R6 encryption with granular permissions and PKCS#7/CMS `/ByteRange` digital signature verification.
- **Checksums & Signing Status:** `v2.0.0` packages are currently unsigned / ad-hoc signed pending Apple Developer ID notarization and Windows Authenticode signing. Always verify downloaded archives against the official `SHA256SUMS.txt` attached to each GitHub Release.
