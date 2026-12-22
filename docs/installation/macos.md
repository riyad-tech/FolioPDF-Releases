# Installing FolioPDF on macOS (Apple Silicon ARM64)

## System Requirements

- **OS:** macOS 14.0 (Sonoma) or later
- **Architecture:** Apple Silicon (`arm64` — M1, M2, M3, M4 series)
- **Memory:** 8 GB RAM minimum (16 GB+ recommended for larger local Folio AI models)
- **Disk Space:** ~150 MB for the FolioPDF standalone package

## Download & Install (Version 2.0.2)

1. Download [`FolioPDF-v2.0.2-macos-arm64.tar.gz`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.2/FolioPDF-v2.0.2-macos-arm64.tar.gz) and [`SHA256SUMS.txt`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.2/SHA256SUMS.txt) from the [FolioPDF — Version 2.0.2 Release](https://github.com/riyad-tech/FolioPDF-Releases/releases/tag/v2.0.2).
2. Verify the SHA-256 checksum:
   ```bash
   shasum -a 256 -c SHA256SUMS.txt --ignore-missing
   ```
3. Extract the standalone archive:
   ```bash
   tar -xzf FolioPDF-v2.0.2-macos-arm64.tar.gz
   ```
4. All required native libraries are bundled with `@loader_path` relative paths — **no Homebrew installation is required**.

### First-Launch Gatekeeper Note (Unsigned / Ad-hoc Signed)

Because `v2.0.2` is currently ad-hoc signed (not Apple Developer ID signed or notarized), macOS Gatekeeper may show a security prompt on first launch:
- Right-click → **Open** → confirm **Open**, or run:
  ```bash
  xattr -dr com.apple.quarantine ./FolioPDF-2.0.0-macos-arm64
  ```

## Optional Add-Ons

- **Folio AI (Local Ollama):** Install Ollama from [ollama.com](https://ollama.com) (`http://127.0.0.1:11434`) and pull a local model such as `ollama pull qwen3:1.7b`.
- **Optional PPTX Import:** Install LibreOffice (`brew install --cask libreoffice`). DOCX, XLSX, PNG, JPEG, TIFF, and TXT import work natively without LibreOffice.
