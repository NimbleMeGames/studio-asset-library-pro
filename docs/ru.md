# Asset Access Probe

Asset Access Probe — приложение-компаньон для Windows, которое работает вместе с плагином Studio Asset Library Pro в Roblox Studio.

**Версия 1.10.0.** Плагин Studio Asset Library Pro можно приобрести в [Roblox Creator Store](https://create.roblox.com/store/asset/131018311828342/Studio-Asset-Library-Pro).

**[Скачать ZIP для Windows x64](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/AssetAccessProbe-1.10.0-windows-x64.zip)**

## Как запустить

1. Распакуйте ZIP-архив.
2. Запустите `AssetAccessProbe.exe`.
3. Подключите приложение в Studio Asset Library Pro.

Войдите под одним и тем же аккаунтом Roblox в приложении и в Studio. Для входа нужен Microsoft Edge WebView2 Runtime.

[Заметки к выпуску на GitHub (на английском)](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/tag/v1.10.0) · [Выбрать другой язык](https://github.com/NimbleMeGames/studio-asset-library-pro#readme)

[Studio Asset Library на сайте NimbleMe](https://nimbleme.dev/ru/tools/studio-asset-library/)

## Совместимость и проверка

Используйте Studio Asset Library Pro 1.10.0 с Asset Access Probe 1.10.0. Перед запуском нового EXE из отдельной папки закройте прежний компаньон. Обновления устанавливаются вручную.

[SHA256SUMS.txt](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/SHA256SUMS.txt)

Скачайте SHA256SUMS.txt рядом с ZIP. В PowerShell выполните команду ниже и сравните результат со строкой ZIP. После распаковки так же проверьте AssetAccessProbe.exe. Контрольные суммы подтверждают совпадение байтов; у этой сборки нет цифровой подписи.

```powershell
Get-FileHash -LiteralPath .\AssetAccessProbe-1.10.0-windows-x64.zip -Algorithm SHA256
```
