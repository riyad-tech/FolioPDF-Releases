# Security Policy

## Supported Versions

| Version | Supported |
|---|---|
| `1.0.x` | Yes |
| `< 1.0.0` | No (archived) |

## Reporting a Vulnerability

Please do **not** report security vulnerabilities through public GitHub issues.

1. Use **GitHub Private Vulnerability Reporting** on this repository (if enabled under the **Security** tab), or contact the maintainer (`@riyad-tech`) privately.
2. Include the FolioPDF version/build, macOS version, reproduction steps, and potential impact.
3. Do not include confidential personal PDFs.

## Signing & Update Verification
- Official `v1.0.0` builds are **ad-hoc signed** and **not** notarized by Apple. Always verify `SHA256SUMS.txt` before opening a downloaded DMG.
- Future Sparkle automatic updates are cryptographically signed with EdDSA (Ed25519) and require explicit user approval before installation.
