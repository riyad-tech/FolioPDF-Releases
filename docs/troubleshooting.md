# Troubleshooting — FolioPDF

## macOS

- **Gatekeeper says the app cannot be opened / unidentified developer:**
  `v2.0.0` is currently ad-hoc signed (not notarized). Right-click → **Open**, or run `xattr -dr com.apple.quarantine` on the extracted folder after verifying `SHA256SUMS.txt`.
- **Architecture mismatch:**
  FolioPDF for macOS requires Apple Silicon (`arm64` — M1/M2/M3/M4) running macOS 14.0+. Intel Macs are not supported.

## Windows

- **Windows Defender SmartScreen warning:**
  `v2.0.0` is currently unsigned. Verify `SHA256SUMS.txt` using `Get-FileHash`, then click **More info** → **Run anyway**.
- **App fails to launch on Windows:**
  Ensure both [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and [Windows App SDK Runtime](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/downloads) are installed, and extract the **entire** `.zip` archive (do not run `FolioPDF.Windows.exe` directly from inside a compressed zip preview).

## Folio AI (Optional Local Ollama)

- **Folio AI shows Ollama as Missing or Unreachable:**
  Install Ollama locally from [ollama.com](https://ollama.com) and confirm it is running on `http://127.0.0.1:11434`. Remote/cloud URLs are intentionally blocked for privacy.
- **Low-RAM devices (8 GB RAM):**
  Use compact local models such as `qwen3:1.7b`.

## Need More Help?

Open an issue at [GitHub Issues](https://github.com/riyad-tech/FolioPDF-Releases/issues) (without attaching sensitive documents).
