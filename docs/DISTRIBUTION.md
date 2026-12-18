# Distribution Channels & GitHub Packages Evaluation

**Official Channel:** **GitHub Releases** (`https://github.com/riyad-tech/FolioPDF-Releases/releases`)

---

## GitHub Packages Compatibility Assessment

We evaluated **GitHub Packages** for distributing `FolioPDF-1.0.0.dmg` (a native macOS Apple Silicon disk image). GitHub Packages currently supports the following ecosystems only:

| Registry | Ecosystem | Suitable for macOS `.dmg`? | Reason |
|---|---|---|---|
| **Container Registry (`ghcr.io`)** | Docker / OCI images | **No** | Designed for Linux/container images. Wrapping a macOS `.dmg` inside a fake OCI/Docker image misrepresents the artifact and breaks normal macOS downloading. |
| **npm** | JavaScript / Node.js | **No** | Intended for JS packages installed via `npm`/`yarn`, not standalone GUI `.app`/`.dmg` installers. |
| **Apache Maven / Gradle** | Java / JVM | **No** | Requires JVM POM coordinates and JAR/AAR artifacts. |
| **RubyGems** | Ruby | **No** | Intended for Ruby libraries. |
| **NuGet** | .NET | **No** | Intended for .NET assemblies. |

Unlike GitLab Generic Packages, **GitHub Packages does not provide a native generic binary registry or macOS `.dmg`/`.pkg` package registry**.

## Decision

- **We do NOT create a fake Docker/OCI image** or pretend a macOS DMG is a container.
- **GitHub Releases** remains the single, official, verifiable public distribution channel for FolioPDF `.dmg` installers, `.zip` update archives, and `SHA256SUMS.txt` checksums (with direct HTTPS CDN downloads and immutable SHA-256 digests).
- **Future macOS-native option:** A dedicated **Homebrew Cask tap** (e.g. `riyad-tech/homebrew-foliopdf`) referencing the GitHub Release DMG URL and SHA-256 checksum can be added later for one-command `brew install --cask` installs.
