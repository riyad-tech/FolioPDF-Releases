# Installing FolioPDF on Windows (x64)

## System Requirements

- **OS:** Windows 10 (version 1809 / build 17763+) or Windows 11 (`x64`)
- **Architecture:** 64-bit (`x64`)
- **Runtimes:** [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and [Windows App SDK Runtime](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/downloads)
- **Memory:** 8 GB RAM minimum (16 GB+ recommended for larger local Folio AI models)
- **Disk Space:** ~200 MB extracted

## Download & Install (Version 2.0.1)

1. Download [`FolioPDF-v2.0.1-windows-x64.zip`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.1/FolioPDF-v2.0.1-windows-x64.zip) and [`SHA256SUMS.txt`](https://github.com/riyad-tech/FolioPDF-Releases/releases/download/v2.0.1/SHA256SUMS.txt) from the [FolioPDF — Version 2.0.1 Release](https://github.com/riyad-tech/FolioPDF-Releases/releases/tag/v2.0.1).
2. Verify the SHA-256 checksum in PowerShell:
   ```powershell
   Get-FileHash .\FolioPDF-v2.0.1-windows-x64.zip -Algorithm SHA256
   ```
   Confirm the hash matches `3b6f374ff83bd149dff0bdb4612886e77f446e7468ca383a7694930a85b6ec23` in `SHA256SUMS.txt`.
3. Extract `FolioPDF-v2.0.1-windows-x64.zip` to a local folder (e.g., `%LOCALAPPDATA%\FolioPDF\`).
4. All required native DLLs (`folio_ffi.dll`, `pdfium.dll`, `qpdf`, `tesseract`, `leptonica`) and `tessdata` (`eng`, `ben`) are bundled alongside `FolioPDF.Windows.exe`.
5. Launch `FolioPDF.Windows.exe`.

### First-Launch SmartScreen Note (Unsigned Build)

Because `v2.0.1` is currently unsigned (pending Windows Authenticode EV/OV signing), Windows Defender SmartScreen may display *"Windows protected your PC"*:
- Verify the SHA-256 hash first, then click **More info** → **Run anyway**.

## Optional Add-Ons

- **Folio AI (Local Ollama):** Install Ollama from [ollama.com](https://ollama.com) or `winget install Ollama.Ollama`, ensure it runs on `http://127.0.0.1:11434`, and pull a model (e.g., `ollama pull qwen3:1.7b`).
- **Optional PPTX Import:** Install LibreOffice (`winget install TheDocumentFoundation.LibreOffice`). DOCX, XLSX, PNG, JPEG, TIFF, and TXT import work natively without LibreOffice.
