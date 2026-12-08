# Asset Access Probe

Asset Access Probe ist die Windows-Begleit-App für Studio Asset Library Pro, ein Plug-in für Roblox Studio.

**Version 1.10.0.** Studio Asset Library Pro ist im [Roblox Creator Store](https://create.roblox.com/store/asset/131018311828342/Studio-Asset-Library-Pro) erhältlich.

**[ZIP für Windows x64 herunterladen](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/AssetAccessProbe-1.10.0-windows-x64.zip)**

## Erste Schritte

1. Entpacke die ZIP-Datei.
2. Starte `AssetAccessProbe.exe`.
3. Verbinde die App in Studio Asset Library Pro.

Verwende in der App und in Studio dasselbe Roblox-Konto. Für die Anmeldung brauchst du Microsoft Edge WebView2 Runtime.

[Versionshinweise auf GitHub (Englisch)](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/tag/v1.10.0) · [Andere Sprache auswählen](https://github.com/NimbleMeGames/studio-asset-library-pro#readme)

[Studio Asset Library auf der NimbleMe-Website](https://nimbleme.dev/de/tools/studio-asset-library/)

## Kompatibilität und Prüfung

Verwende Studio Asset Library Pro 1.10.0 mit Asset Access Probe 1.10.0. Schließe die bisherige Begleit-App, bevor du die neue EXE aus einem separaten Ordner startest. Updates werden manuell installiert.

[SHA256SUMS.txt](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/SHA256SUMS.txt)

Lade SHA256SUMS.txt zusammen mit der ZIP-Datei herunter. Führe den folgenden Befehl in PowerShell aus und vergleiche das Ergebnis mit dem ZIP-Eintrag. Prüfe nach dem Entpacken AssetAccessProbe.exe auf dieselbe Weise. Prüfsummen bestätigen übereinstimmende Bytes; diese Version ist nicht digital signiert.

```powershell
Get-FileHash -LiteralPath .\AssetAccessProbe-1.10.0-windows-x64.zip -Algorithm SHA256
```
