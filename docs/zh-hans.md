# Asset Access Probe

Asset Access Probe 是 Studio Asset Library Pro 的 Windows 配套应用。Studio Asset Library Pro 是 Roblox Studio 插件。

**版本 1.10.0**。可在 [Roblox Creator Store](https://create.roblox.com/store/asset/131018311828342/Studio-Asset-Library-Pro) 购买 Studio Asset Library Pro。

**[下载 Windows x64 版 ZIP 文件](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/AssetAccessProbe-1.10.0-windows-x64.zip)**

## 开始使用

1. 解压 ZIP 文件。
2. 运行 `AssetAccessProbe.exe`。
3. 在 Studio Asset Library Pro 中连接配套应用。

在配套应用和 Studio 中使用同一个 Roblox 账户。登录需要 Microsoft Edge WebView2 Runtime。

[GitHub 发布说明（英语）](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/tag/v1.10.0) · [选择其他语言](https://github.com/NimbleMeGames/studio-asset-library-pro#readme)

[NimbleMe 网站上的 Studio Asset Library](https://nimbleme.dev/zh-hans/tools/studio-asset-library/)

## 兼容性与文件校验

请搭配使用 Studio Asset Library Pro 1.10.0 和 Asset Access Probe 1.10.0。从单独的文件夹运行新 EXE 前，请先关闭旧版配套程序。更新需要手动安装。

[SHA256SUMS.txt](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/SHA256SUMS.txt)

下载 ZIP 时也请下载 SHA256SUMS.txt。在 PowerShell 中运行以下命令，将结果与 ZIP 对应的条目比较。解压后，以相同方式校验 AssetAccessProbe.exe。校验和用于确认字节是否一致；此构建没有数字签名。

```powershell
Get-FileHash -LiteralPath .\AssetAccessProbe-1.10.0-windows-x64.zip -Algorithm SHA256
```
