# GO Ultra 小工具（Android）

**繁體中文** | [English](README_EN.md)

此專案是因為原廠 APP 太過臃腫、要求過多權限，且檢視相片與傳輸檔案反應緩慢，因此開發的極簡 **Insta360 GO Ultra** Android 連線小工具，專為**在乎隱私權**與**想要輕量化 APP** 的使用者設計。

只保留最核心的四大功能：**即時預覽與遠端拍攝**、**檢視相片／串流播放影片**、**高速檔案傳輸**、**刪除相片／影片**。

## 版本資訊（v1.9.2）

中英文版透過 Android `productFlavors`（`zh` / `en`）共用同一套核心程式碼，包名不同，**可在同一支手機同時安裝**：

| 版本 | APK 檔案 | 包名（Package Name） | APP 名稱 | 體積（R8 正式版） |
| :--- | :--- | :--- | :--- | :---: |
| **繁體中文版** | `GO ULTRA 小工具.apk` | `com.goultra.tool` | `GO ULTRA 小工具` | ~2.28 MB |
| **英文版** | `GO ULTRA TOOL.apk` | `com.goultra.tool.en` | `GO ULTRA TOOL` | ~2.28 MB |

---

## 安裝與使用方式

### 直接安裝 APK（推薦）
1. 前往本專案的 [Releases](https://github.com/SAOJSM/INSTA360-GO-ULTRA-TOOL/releases) 頁面，下載對應版本的 APK：
   - 繁體中文版：`GO ULTRA 小工具.apk`
   - 英文版：`GO ULTRA TOOL.apk`
2. 在 Android 手機（**Android 10 以上**）開啟下載的 APK 檔案，若系統提示「安全性」請允許安裝未知來源應用程式。
3. 安裝完成後即可使用（**不需授予任何定位、藍牙、相機、麥克風或儲存空間權限**）。

### 連線與操作步驟
1. 開啟 **Insta360 GO Ultra** 電源，從螢幕頂端下滑 → **設定** → 開啟 **Wi-Fi**。
2. 在手機系統 Wi-Fi 連上相機熱點 `GO Ultra XXXXXX.OSC`。
3. 開啟 **GO ULTRA 小工具**，點擊「**連線相機**」（預設 IP 為 `192.168.42.1`）。
4. 連線成功後即可使用：
   - **相簿**：瀏覽縮圖、篩選全部／相片／影片、點擊相片放大縮小／儲存／刪除、點擊影片直接串流播放、長按多選批次下載或刪除。
   - **預覽與拍攝**：切換「標準／高畫質」預覽、「拍照模式／錄影模式」，點擊拍照或開始／停止錄影。
   - **傳輸**：查看即時下載進度與速度（MB/s）、取消、重試或清除已完成任務。

> **在 Android 模擬器測試**：模擬器無法直接連上實體 Wi-Fi 熱點，請先讓電腦的 Wi-Fi 連上 `GO Ultra XXXXXX.OSC`，再於模擬器中連線至 `192.168.42.1`。

---

## 重要注意事項

- **預覽畫面撕裂不影響實際拍攝**：即時預覽僅作為輔助構圖畫面，若因 Wi-Fi 訊號波動出現輕微撕裂、馬賽克或短暫卡頓，**完全不會影響實際拍下來的相片與錄製的影片畫質**。所有實際拍攝動作皆由 **GO Ultra 相機本體獨立執行並寫入機身記憶體**。
- **預覽模式與機身實體快門限制**：當 App 開啟「即時預覽」（`StartLiveStream`）時，相機韌體會進入遠端預覽狀態（隱藏機身螢幕的「返回預覽」按鈕），並鎖定／攔截機身實體拍攝鍵。
  - 若想使用**相機本體實體拍攝鍵**，請先在 App 點擊「**停止預覽**」（**無需中斷連線**），機身按鍵就會立即恢復正常。
  - 若想邊看畫面邊拍攝，請直接透過 **App 介面上的拍照／錄影按鈕**操作拍攝。

---

## 隱私與權限設計

- **僅宣告 2 項一般網路權限**（無任何執行期授權彈窗）：
  - `android.permission.INTERNET`
  - `android.permission.ACCESS_NETWORK_STATE`（透過 `ConnectivityManager` 將 TCP／HTTP 流量綁定至相機 Wi-Fi，避免 Android 自動切到行動網路）
- **完全不需要**：定位、藍牙、相機、麥克風、聯絡人或儲存空間權限。
- **明文傳輸白名單**：透過 `network_security_config.xml` 嚴格限制明文 HTTP 僅能連向相機熱點 `192.168.42.1` 與本機 loopback 影片代理 `127.0.0.1`。

---

## 功能實現原理

### 通訊協定總覽

| 服務 | 位置 | 用途 |
| :--- | :--- | :--- |
| 控制與即時預覽 | `TCP 192.168.42.1:6666` | `SYNC` 握手、每 2 秒 `KEEPALIVE`、Protobuf 控制指令與 H.265 Annex B 串流 |
| 媒體檢視與下載 | `HTTP 192.168.42.1:80` | 直接串流讀取相片、播放影片與下載原檔（需維持 TCP `6666` 工作階段開啟） |

使用到的主要指令 ID：
- `1` `StartLiveStream` / `2` `StopLiveStream`
- `3` `TakePicture` / `4` `StartCapture` / `5` `StopCapture`
- `7` `SetOptions` / `8` `GetOptions`（時間同步、讀寫 `PHOTO_SUB_MODE(40)` 與 `VIDEO_SUB_MODE(41)`）
- `12` `DeleteFiles` / `13` `GetFileList` / `15` `GetCurrentCaptureStatus` / `30` `GetMiniThumbnail`

### 各功能實作方式
- **零第三方肥大套件**：純 Kotlin + Jetpack Compose，搭配自寫的極簡 Protobuf 編解碼器、原生 `HttpURLConnection` 與原生硬體 `MediaCodec`。
- **即時預覽（HEVC 硬體解碼）**：解析 `01 00 00` 影像封包內的 H.265 Annex B 資料流，依 `ptsMs` 與 `AUD (NAL 35)` 邊界重組 Access Unit，等待 VPS／SPS／PPS 與關鍵幀後交由硬體 `MediaCodec` 直出 `SurfaceView`；內建 45 ms 微型 Jitter Buffer 平滑出幀，支援「標準／高畫質」碼率切換（含自動 fallback），並限制最多自動重啟 2 次避免頻繁斷流重連。預覽期間會自動暫停背景縮圖請求以保護頻寬。
- **遠端拍攝與模式同步**：切換拍照／錄影模式（`SetOptions`）與開始／停止錄影皆直接透過 TCP `6666` 控制通道送給相機，**錄影時保留即時預覽畫面**方便邊錄邊構圖；**拍照時會短暫暫停預覽 → 拍照 → 寫檔後自動恢復預覽**，避免拍照與預覽通道衝突。依據原廠 `CameraCaptureState` 嚴格區分「錄影狀態」與「拍照狀態」（避免拍照時誤亮 `REC` 紅燈），並監聽 `8198`、`8200`、`8201`、`8202`、`8208`、`8211`、`8212` 通知同步狀態。
- **相簿與多來源縮圖快取**：限制縮圖併發數（`Semaphore(2)`），採用三層備援載入策略（`GetMiniThumbnail` → 影片 `.lrv` 的 `GetMiniThumbnail` → 相片 HTTP `80` 降採樣／影片 `MediaMetadataRetriever` 擷取第一秒畫面），並搭配 `LruCache` 記憶體快取與本機磁碟快取（`cacheDir/thumbs/`），再次開啟相簿可秒開。
- **影片直接串流播放**：內建輕量級 `127.0.0.1` loopback HTTP 代理，讓原生 `VideoView` 的播放與 `Range` 拖曳請求強制透過 `WifiNetworkBinder` 走相機 Wi-Fi（避免開啟行動網路時播放失敗）；優先串流較小的 `.lrv` 代理檔，失敗時自動 fallback 至原始 `.mp4`。
- **高速檔案傳輸與刪除**：以 256 KB 緩衝區串流下載，並透過 Android `MediaStore`（`IS_PENDING`）原子寫入系統相簿 `Pictures/GoUltra` 與 `Movies/GoUltra`（免儲存空間權限）。刪除檔案時透過 `CMD_DELETE_FILES (12)` 一併移除影片對應的 `.lrv` 代理檔。

---

## 參考資料

- Insta360 GO Ultra 使用說明書（Wi-Fi 連線與操作流程）
- [Daiki-Iijima/insta360-go-ultra-sdk](https://github.com/Daiki-Iijima/insta360-go-ultra-sdk)（TCP `6666` / H.265 即時串流協定）
- [veelenga/insta360-go-ultra-transfer](https://github.com/veelenga/insta360-go-ultra-transfer)（檔案清單、縮圖與 HTTP `80` 工作階段機制）
- [RigacciOrg/insta360-wifi-api](https://github.com/RigacciOrg/insta360-wifi-api)（Protobuf 欄位與狀態定義參考）

> ⚠️ 本專案為非官方開源實作，與 Insta360 / Arashi Vision 無關，請自行評估使用風險。
