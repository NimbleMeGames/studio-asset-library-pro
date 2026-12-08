# Asset Access Probe

Asset Access Probe 是 Studio Asset Library Pro 的 Windows 配套應用程式。Studio Asset Library Pro 是 Roblox Studio 外掛程式。

**版本 1.10.0**。可在 [Roblox Creator Store](https://create.roblox.com/store/asset/131018311828342/Studio-Asset-Library-Pro) 購買 Studio Asset Library Pro。

**[下載 Windows x64 版 ZIP 檔案](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/AssetAccessProbe-1.10.0-windows-x64.zip)**

## 開始使用

1. 解壓縮 ZIP 檔案。
2. 執行 `AssetAccessProbe.exe`。
3. 在 Studio Asset Library Pro 中連線至配套應用程式。

在配套應用程式和 Studio 中使用同一個 Roblox 帳號。登入需要 Microsoft Edge WebView2 Runtime。

[GitHub 發行說明（英文）](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/tag/v1.10.0) · [選擇其他語言](https://github.com/NimbleMeGames/studio-asset-library-pro#readme)

[NimbleMe 網站上的 Studio Asset Library](https://nimbleme.dev/zh-hant/tools/studio-asset-library/)

## 相容性與檔案驗證

請搭配使用 Studio Asset Library Pro 1.10.0 和 Asset Access Probe 1.10.0。從另一個資料夾執行新 EXE 前，請先關閉舊版配套程式。更新需手動安裝。

[SHA256SUMS.txt](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/SHA256SUMS.txt)

下載 ZIP 時也請下載 SHA256SUMS.txt。在 PowerShell 中執行下列指令，將結果與 ZIP 對應的項目比較。解壓縮後，以相同方式驗證 AssetAccessProbe.exe。校驗和用來確認位元組是否一致；此組建沒有數位簽章。

```powershell
Get-FileHash -LiteralPath .\AssetAccessProbe-1.10.0-windows-x64.zip -Algorithm SHA256
```
