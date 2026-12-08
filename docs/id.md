# Asset Access Probe

Asset Access Probe adalah aplikasi pendamping untuk Windows bagi Studio Asset Library Pro, sebuah plugin untuk Roblox Studio.

**Versi 1.10.0.** Studio Asset Library Pro dapat dibeli di [Roblox Creator Store](https://create.roblox.com/store/asset/131018311828342/Studio-Asset-Library-Pro).

**[Unduh ZIP untuk Windows x64](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/AssetAccessProbe-1.10.0-windows-x64.zip)**

## Cara memulai

1. Ekstrak arsip ZIP.
2. Jalankan `AssetAccessProbe.exe`.
3. Hubungkan aplikasi di Studio Asset Library Pro.

Gunakan akun Roblox yang sama di aplikasi pendamping dan di Studio. Untuk masuk ke akun, Anda memerlukan Microsoft Edge WebView2 Runtime.

[Catatan rilis di GitHub (bahasa Inggris)](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/tag/v1.10.0) · [Pilih bahasa lain](https://github.com/NimbleMeGames/studio-asset-library-pro#readme)

[Studio Asset Library di situs NimbleMe](https://nimbleme.dev/id/tools/studio-asset-library/)

## Kompatibilitas dan verifikasi

Gunakan Studio Asset Library Pro 1.10.0 dengan Asset Access Probe 1.10.0. Tutup aplikasi pendamping lama sebelum menjalankan EXE baru dari folder terpisah. Pembaruan dipasang secara manual.

[SHA256SUMS.txt](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/SHA256SUMS.txt)

Unduh SHA256SUMS.txt bersama ZIP. Di PowerShell, jalankan perintah berikut dan bandingkan hasilnya dengan entri ZIP. Setelah mengekstrak, periksa AssetAccessProbe.exe dengan cara yang sama. Checksum memastikan byte cocok; build ini tidak memiliki tanda tangan digital.

```powershell
Get-FileHash -LiteralPath .\AssetAccessProbe-1.10.0-windows-x64.zip -Algorithm SHA256
```
