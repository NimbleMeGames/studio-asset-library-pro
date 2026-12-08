# Asset Access Probe

Asset Access Probe est l’application compagnon pour Windows de Studio Asset Library Pro, une extension pour Roblox Studio.

**Version 1.10.0.** Vous pouvez acheter Studio Asset Library Pro sur le [Roblox Creator Store](https://create.roblox.com/store/asset/131018311828342/Studio-Asset-Library-Pro).

**[Télécharger le ZIP pour Windows x64](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/AssetAccessProbe-1.10.0-windows-x64.zip)**

## Premiers pas

1. Décompressez l’archive ZIP.
2. Lancez `AssetAccessProbe.exe`.
3. Connectez l’application dans Studio Asset Library Pro.

Utilisez le même compte Roblox dans l’application et dans Studio. La connexion à votre compte nécessite Microsoft Edge WebView2 Runtime.

[Notes de version sur GitHub (en anglais)](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/tag/v1.10.0) · [Choisir une autre langue](https://github.com/NimbleMeGames/studio-asset-library-pro#readme)

[Studio Asset Library sur le site de NimbleMe](https://nimbleme.dev/fr/tools/studio-asset-library/)

## Compatibilité et vérification

Utilisez Studio Asset Library Pro 1.10.0 avec Asset Access Probe 1.10.0. Fermez l’ancienne application avant de lancer le nouvel EXE depuis un dossier séparé. Les mises à jour s’installent manuellement.

[SHA256SUMS.txt](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/SHA256SUMS.txt)

Téléchargez SHA256SUMS.txt avec le ZIP. Dans PowerShell, exécutez la commande ci-dessous et comparez le résultat à la ligne du ZIP. Après extraction, vérifiez AssetAccessProbe.exe de la même façon. Les sommes confirment que les octets correspondent ; cette version ne possède pas de signature numérique.

```powershell
Get-FileHash -LiteralPath .\AssetAccessProbe-1.10.0-windows-x64.zip -Algorithm SHA256
```
