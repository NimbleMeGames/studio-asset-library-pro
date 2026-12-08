# Asset Access Probe

Asset Access Probe는 Roblox Studio 플러그인인 Studio Asset Library Pro의 Windows용 보조 앱입니다.

**버전 1.10.0.** Studio Asset Library Pro는 [Roblox Creator Store](https://create.roblox.com/store/asset/131018311828342/Studio-Asset-Library-Pro)에서 구매할 수 있습니다.

**[Windows x64용 ZIP 다운로드](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/AssetAccessProbe-1.10.0-windows-x64.zip)**

## 시작하기

1. ZIP 파일의 압축을 풉니다.
2. `AssetAccessProbe.exe`를 실행합니다.
3. Studio Asset Library Pro에서 보조 앱을 연결합니다.

보조 앱과 Studio에서 같은 Roblox 계정을 사용하세요. 로그인하려면 Microsoft Edge WebView2 Runtime이 필요합니다.

[GitHub 릴리스 노트 (영어)](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/tag/v1.10.0) · [다른 언어 선택](https://github.com/NimbleMeGames/studio-asset-library-pro#readme)

[NimbleMe 웹사이트의 Studio Asset Library](https://nimbleme.dev/ko/tools/studio-asset-library/)

## 호환성과 파일 확인

Studio Asset Library Pro 1.10.0과 Asset Access Probe 1.10.0을 함께 사용하세요. 새 EXE를 별도 폴더에서 실행하기 전에 이전 보조 앱을 종료하세요. 업데이트는 수동으로 설치합니다.

[SHA256SUMS.txt](https://github.com/NimbleMeGames/studio-asset-library-pro/releases/download/v1.10.0/SHA256SUMS.txt)

ZIP과 함께 SHA256SUMS.txt를 다운로드하세요. PowerShell에서 아래 명령을 실행하고 결과를 ZIP 항목과 비교하세요. 압축을 푼 후 AssetAccessProbe.exe도 같은 방법으로 확인하세요. 체크섬은 바이트가 일치하는지 확인하는 값이며, 이 빌드에는 디지털 서명이 없습니다.

```powershell
Get-FileHash -LiteralPath .\AssetAccessProbe-1.10.0-windows-x64.zip -Algorithm SHA256
```
