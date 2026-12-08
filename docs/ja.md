# Asset Access Probe

Asset Access Probe は、Roblox Studio プラグイン「Studio Asset Library Pro」の Windows 用連携アプリです。

**バージョン 1.10.0**。Studio Asset Library Pro は [Roblox Creator Store](https://create.roblox.com/store/asset/131018311828342/Studio-Asset-Library-Pro) で購入できます。

**[Windows x64 用の ZIP をダウンロード](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/AssetAccessProbe-1.10.0-windows-x64.zip)**

## 使い始めるには

1. ZIP ファイルを展開します。
2. `AssetAccessProbe.exe` を実行します。
3. Studio Asset Library Pro で連携アプリを接続します。

連携アプリと Studio で同じ Roblox アカウントをお使いください。ログインには Microsoft Edge WebView2 Runtime が必要です。

[GitHub のリリースノート（英語）](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/tag/v1.10.0) · [別の言語を選ぶ](https://github.com/NimbleMeGames/studio-asset-library-pro#readme)

[NimbleMe サイトの Studio Asset Library](https://nimbleme.dev/ja/tools/studio-asset-library/)

## 互換性とファイルの確認

Studio Asset Library Pro 1.10.0とAsset Access Probe 1.10.0を組み合わせて使用してください。新しいEXEを別のフォルダーから起動する前に、以前のコンパニオンを終了してください。更新は手動でインストールします。

[SHA256SUMS.txt](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/SHA256SUMS.txt)

ZIPと一緒にSHA256SUMS.txtをダウンロードしてください。PowerShellで次のコマンドを実行し、結果をZIPの項目と比較してください。展開後、AssetAccessProbe.exeも同じ方法で確認してください。チェックサムで確認できるのはバイトの一致です。このビルドにはデジタル署名がありません。

```powershell
Get-FileHash -LiteralPath .\AssetAccessProbe-1.10.0-windows-x64.zip -Algorithm SHA256
```
