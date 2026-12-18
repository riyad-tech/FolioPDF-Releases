# Installing FolioPDF (`v1.0.0`)

## System Requirements
- **macOS 14.0 (Sonoma)** or later
- **Apple Silicon (`arm64`)** — M1, M2, M3, M4 or later

## Install from DMG
1. Download **`FolioPDF-1.0.0.dmg`** from [GitHub Releases](https://github.com/riyad-tech/FolioPDF-Releases/releases) (once published).
2. *(Recommended)* Verify its checksum against `SHA256SUMS.txt`:
   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```
3. Double-click `FolioPDF-1.0.0.dmg` and drag **`FolioPDF.app`** into the **Applications** shortcut.
4. Eject the disk image.

## Signing & First Launch (Gatekeeper)
FolioPDF `v1.0.0` is **ad-hoc signed** and is **not** signed with a paid Apple Developer ID certificate or notarized by Apple. On first launch, macOS Gatekeeper may display an unverified-developer warning. To open FolioPDF:
- Right-click (or Control-click) `FolioPDF.app` in `/Applications` → click **Open** → confirm **Open**.
- Or remove the quarantine attribute manually in Terminal:
  ```bash
  xattr -dr com.apple.quarantine /Applications/FolioPDF.app
  ```

## Optional External Homebrew Engines
FolioPDF ships as a lean `~23 MB` bundle and invokes optional open-source CLI tools from Homebrew when installed:
```bash
brew install qpdf                      # AES-256 R6 encryption, repair, attachments & OCG visibility writes
brew install tesseract tesseract-lang  # Optional Bengali (ben) OCR fallback
brew install --cask libreoffice        # Optional headless Office conversion
```

## Automatic Updates
On first launch, Sparkle asks whether you want to enable optional automatic update checks. Automatic downloading and silent installation are **off** by default — you must approve every update. You can check manually anytime via **FolioPDF → Check for Updates…** or **Settings → Update**.
