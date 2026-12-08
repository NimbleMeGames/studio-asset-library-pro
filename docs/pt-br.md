# Asset Access Probe

O Asset Access Probe é o aplicativo complementar para Windows do Studio Asset Library Pro, um plugin para o Roblox Studio.

**Versão 1.10.0.** Adquira o Studio Asset Library Pro na [Roblox Creator Store](https://create.roblox.com/store/asset/131018311828342/Studio-Asset-Library-Pro).

**[Baixar ZIP para Windows x64](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/AssetAccessProbe-1.10.0-windows-x64.zip)**

## Como começar

1. Extraia o arquivo ZIP.
2. Execute `AssetAccessProbe.exe`.
3. Conecte o aplicativo no Studio Asset Library Pro.

Use a mesma conta do Roblox no aplicativo e no Studio. Para entrar, você precisa do Microsoft Edge WebView2 Runtime.

[Notas da versão no GitHub (em inglês)](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/tag/v1.10.0) · [Escolher outro idioma](https://github.com/NimbleMeGames/studio-asset-library-pro#readme)

[Studio Asset Library no site da NimbleMe](https://nimbleme.dev/pt-br/tools/studio-asset-library/)

## Compatibilidade e verificação

Use Studio Asset Library Pro 1.10.0 com Asset Access Probe 1.10.0. Feche o aplicativo anterior antes de executar o novo EXE em uma pasta separada. As atualizações são instaladas manualmente.

[SHA256SUMS.txt](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/SHA256SUMS.txt)

Baixe SHA256SUMS.txt junto com o ZIP. No PowerShell, execute o comando abaixo e compare o resultado com a linha do ZIP. Depois de extrair, verifique AssetAccessProbe.exe da mesma forma. As somas confirmam que os bytes correspondem; esta versão não tem assinatura digital.

```powershell
Get-FileHash -LiteralPath .\AssetAccessProbe-1.10.0-windows-x64.zip -Algorithm SHA256
```
