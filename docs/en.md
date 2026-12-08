# Asset Access Probe

Asset Access Probe is the Windows companion for Studio Asset Library Pro, a plugin for Roblox Studio.

**Version 1.10.0.** Get Studio Asset Library Pro from the [Roblox Creator Store](https://create.roblox.com/store/asset/131018311828342/Studio-Asset-Library-Pro).

**[Download ZIP for Windows x64](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/AssetAccessProbe-1.10.0-windows-x64.zip)**

## Get started

1. Extract the ZIP archive.
2. Run `AssetAccessProbe.exe`.
3. Connect the companion in Studio Asset Library Pro.

Use the same Roblox account in the companion and in Studio. Sign-in requires Microsoft Edge WebView2 Runtime.

[Release notes on GitHub (English)](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/tag/v1.10.0) · [Choose another language](https://github.com/NimbleMeGames/studio-asset-library-pro#readme)

[Studio Asset Library on the NimbleMe website](https://nimbleme.dev/en/tools/studio-asset-library/)

## Compatibility and verification

Use Studio Asset Library Pro 1.10.0 with Asset Access Probe 1.10.0. Close the previous companion before running the new EXE from a separate folder. Updates are installed manually.

[SHA256SUMS.txt](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/SHA256SUMS.txt)

Download SHA256SUMS.txt alongside the ZIP. In PowerShell, run the command below and compare the result with the ZIP entry. After extraction, check AssetAccessProbe.exe in the same way. Checksums confirm matching bytes; this build is not digitally signed.

```powershell
Get-FileHash -LiteralPath .\AssetAccessProbe-1.10.0-windows-x64.zip -Algorithm SHA256
```
