# NoLauncher (E-Ink Edition for MobiScribe WAVE & BooksPad)

改編自 [Saranomy/NoLauncher](https://github.com/Saranomy/NoLauncher) 的輕量級 Android 電子紙（E-Ink）桌面啟動器，專為 **MobiScribe WAVE** 與 **博客來 BooksPad**（7.8 吋 300 dpi E-Ink 閱讀器）重新設計與最佳化。

> Release APK 大小僅約 **890 KB**，無廣告、無網路權限、無背景動畫殘影。

## 實機畫面

| MobiScribe WAVE | BooksPad |
| :---: | :---: |
| ![MobiScribe WAVE 首頁畫面](docs/images/wave-home.png) | ![BooksPad 首頁畫面](docs/images/bookspad-home.png) |

## 與原版 NoLauncher 的主要差異與特別調整

原版 `Saranomy/NoLauncher` 為深色主題的純文字清單介面；本分支針對電子紙閱讀器的使用情境進行了以下調整：

1. **E-Ink 高對比卡片網格介面**
   - 改為純白背景（`#FFFFFF`）、淺灰圓角卡片（`#F5F5F5`）與清晰深灰邊框，取消水波紋與過場動畫，降低電子紙殘影。
   - 預設採 **3×4（每頁 12 格）** 滿版自適應卡片排版，無半截裁切卡片。
2. **大尺寸圖示與單行不換行字體**
   - 預設 3×4 模式下圖示放大至 `108dp`（以 `256px` 高解析度渲染，對應 300 dpi 螢幕清晰不模糊），標籤字體放大至 `23sp`。
   - 標籤強制單行顯示（`maxLines = 1`），若遇到較長 App 名稱會自動微調字級完整呈現，不換行、不截斷省略、不超出卡片方框。
3. **電子紙友善翻頁操作**
   - 以「分頁切換」取代捲動清單，支援 **左右滑動**、**底部 `< 1 / N >` 頁碼列**，以及 **實體音量鍵／翻頁鍵／方向鍵** 翻頁。
4. **右上角 5 個快速工具圖示**
   - **搜尋**：即時篩選所有已安裝 App，按 Enter 直接啟動第一筆結果。
   - **全部應用程式**：在「精選首頁」與「全部 App」之間快速切換。
   - **版面切換**：一鍵循環切換 `3×4` → `3×5` → `4×5`。
   - **重新整理**：重新載入已安裝 App 與圖示快取。
   - **設定**：可調整欄數、每頁列數、卡片邊框、灰階圖示模式、排序方式（自訂／A–Z）、管理顯示或隱藏的 App、開啟 Android 系統設定或變更預設主畫面。
5. **長按 App 卡片管理與常用閱讀 App 預設排序**
   - 長按任一卡片即可 **移至最前、往前／往後調整順序、從首頁隱藏、開啟應用程式資訊、解除安裝**，設定自動持久化。
   - 首次啟動預設優先排列常用閱讀與工具 App（博客來電子書、Kobo Books、HyRead、Pubu、Readmoo看書、靜讀天下、Readest、Anx Reader、書籍、筆記、EinkBro、檔案、DS file、Play 商店、設定），並自動隱藏多餘的系統內部項目。
6. **BooksPad 左上角 Home 鍵導向修正（`HomeButtonOverlayService`）**
   - BooksPad 系統狀態列左上角的 Home 圖示被原廠 `SystemUI` 寫死啟動博客來電子書 App，不會回到系統預設 Launcher。
   - 本專案內建輕量級無障礙服務 `HomeButtonOverlayService`，以 `TYPE_ACCESSIBILITY_OVERLAY` 在左上角 Home 圖示正上方建立透明攔截區，點擊時執行 `GLOBAL_ACTION_HOME` 直接切回 NoLauncher；不影響旁邊的返回鍵、不影響原有的 KeyMapper 無障礙服務，且仍可從桌面正常開啟博客來電子書。
7. **繁體中文在地化與套件相容性**
   - 新增 `zh-TW` 繁體中文介面字串。
   - 使用獨立 `applicationId`（`com.saranomy.nolauncher.wave`），可與 Play 商店原版 NoLauncher 並存；修正原版 `AppChangeReceiver` 於 `onStop` 反註冊後不再更新 App 列表的問題。

## 安裝與設定

可直接至 [Releases](https://github.com/huthief/NoLauncher/releases) 下載最新 APK，或透過 ADB 安裝與設定：

```bash
# 1. 安裝 APK
adb install -r NoLauncher-v2.1-wave.apk

# 2. 設為預設主畫面（Launcher）
adb shell cmd package set-home-activity com.saranomy.nolauncher.wave/com.saranomy.nolauncher.NoLauncher
```

### BooksPad 啟用左上角 Home 鍵導向（選用）

除了在 Android「設定 → 無障礙」中手動開啟 **NoLauncher 左上角 Home 鍵導向** 外，也可透過 ADB 直接啟用（會保留既有的無障礙服務，例如 KeyMapper）：

```powershell
$cur = (adb shell "settings get secure enabled_accessibility_services").Trim()
$svc = "com.saranomy.nolauncher.wave/com.saranomy.nolauncher.HomeButtonOverlayService"
$next = if ($cur -eq "null" -or [string]::IsNullOrWhiteSpace($cur)) { $svc } elseif ($cur -notlike "*$svc*") { "$cur`:$svc" } else { $cur }
adb shell "settings put secure enabled_accessibility_services '$next'"
adb shell "settings put secure accessibility_enabled 1"
```

## 自行編譯

需要 JDK 17 與 Android SDK（`compileSdk 34`）：

```bash
./gradlew assembleRelease
```

輸出位置：`app/build/outputs/apk/release/app-release.apk`

---

## Credits & License

- Original project: [Saranomy/NoLauncher](https://github.com/Saranomy/NoLauncher) (2023 Saranomy / Apache License 2.0)
- License: [Apache License 2.0](LICENSE)
