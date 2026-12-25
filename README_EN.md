# GO ULTRA TOOL (Android)

[繁體中文](README.md) | **English**

This project was created because the official Insta360 app is overly bloated, requests too many permissions, and transfers files slowly. **GO ULTRA TOOL** is a minimal, lightweight companion app for the **Insta360 GO Ultra**, built for users who care about **privacy** and **speed**.

It includes only the essentials: **live preview & remote capture**, **photo viewer & video streaming**, **fast file transfer**, and **delete media**.

## Releases & Editions (v1.9.2)

Both editions share the same codebase via Android `productFlavors` (`zh` / `en`) and use separate package names so they can be installed side by side:

| Edition | APK Filename | Package Name | App Name | Size (R8 Release) |
| :--- | :--- | :--- | :--- | :---: |
| **English** | `GO ULTRA TOOL.apk` | `com.goultra.tool.en` | `GO ULTRA TOOL` | ~2.28 MB |
| **Traditional Chinese** | `GO ULTRA 小工具.apk` | `com.goultra.tool` | `GO ULTRA 小工具` | ~2.28 MB |

---

## Installation & Usage

### Install via APK (Recommended)
1. Download the APK from the [Releases](https://github.com/SAOJSM/INSTA360-GO-ULTRA-TOOL/releases) page:
   - English: `GO ULTRA TOOL.apk`
   - Traditional Chinese: `GO ULTRA 小工具.apk`
2. Open the APK on your Android device (**Android 10 or later**) and allow installation from unknown sources if prompted.
3. Launch the app—**no location, Bluetooth, camera, microphone, or storage permissions are required**.

### How to Connect
1. Power on your **Insta360 GO Ultra**, swipe down from the top → **Settings** → enable **Wi-Fi**.
2. Connect your phone's Wi-Fi to the camera hotspot (`GO Ultra XXXXXX.OSC`).
3. Open **GO ULTRA TOOL** and tap **Connect Camera** (default IP: `192.168.42.1`).
4. Once connected:
   - **Gallery**: browse thumbnails, filter by All / Photos / Videos, tap photos to zoom/save/delete, tap videos to stream directly, or long-press for batch download/delete.
   - **Preview & Capture**: toggle **Standard / High Quality** preview, switch **Photo / Video Mode**, and shoot photos or start/stop recording.
   - **Transfers**: track real-time progress and speed (MB/s), cancel, retry, or clear finished items.

> **Testing on Android Emulator**: Emulators cannot join a physical Wi-Fi hotspot directly. Connect your **host PC's Wi-Fi** to `GO Ultra XXXXXX.OSC` first, then connect to `192.168.42.1` inside the emulator.

---

## Important Notes

- **Preview tearing does NOT affect actual recordings**: Live preview is strictly an auxiliary framing feed. Any tearing, macroblocking, or brief stutter caused by Wi-Fi interference **never affects the quality of captured photos or recorded videos**. All actual capture and recording are performed independently by the **camera hardware** and written straight to camera storage.
- **Live Preview & Physical Shutter Button Limitation**: While live preview (`StartLiveStream`) is active, the GO Ultra firmware enters remote preview mode (hiding the "Return to Preview" button on the camera screen) and locks/intercepts the physical shutter button on the camera body.
  - To use the **physical shutter button on the camera**, tap **Stop Preview** in the app (**keeping the connection active**) and the body button will immediately respond again.
  - To shoot while watching the live feed, use the **Photo / Record buttons inside the app**.

---

## Privacy & Permissions

- **Only 2 normal network permissions** (no runtime permission dialogs):
  - `android.permission.INTERNET`
  - `android.permission.ACCESS_NETWORK_STATE` (binds TCP/HTTP traffic to the camera Wi-Fi via `ConnectivityManager` so Android does not route requests over mobile data)
- **Zero unnecessary access**: no location, Bluetooth, camera, microphone, contacts, or storage permissions.
- **Scoped cleartext traffic**: `network_security_config.xml` restricts cleartext HTTP strictly to `192.168.42.1` (camera hotspot) and `127.0.0.1` (local loopback video proxy).

---

## Implementation Details

### Protocol Overview

| Service | Endpoint | Purpose |
| :--- | :--- | :--- |
| Control & Live Preview | `TCP 192.168.42.1:6666` | `SYNC` handshake, 2 s `KEEPALIVE`, protobuf commands, and H.265 Annex B stream |
| Media Viewing & Download | `HTTP 192.168.42.1:80` | Direct photo loading, video streaming, and file transfers (requires TCP `6666` session open) |

Command IDs used:
- `1` `StartLiveStream` / `2` `StopLiveStream`
- `3` `TakePicture` / `4` `StartCapture` / `5` `StopCapture`
- `7` `SetOptions` / `8` `GetOptions` (time sync, reading/setting `PHOTO_SUB_MODE(40)` and `VIDEO_SUB_MODE(41)`)
- `12` `DeleteFiles` / `13` `GetFileList` / `15` `GetCurrentCaptureStatus` / `30` `GetMiniThumbnail`

### How Each Feature Works
- **Zero Third-Party Bloat**: pure Kotlin + Jetpack Compose with a custom minimal protobuf codec, native `HttpURLConnection`, and native hardware `MediaCodec`.
- **Live Preview (HEVC Hardware Decoding)**: parses H.265 Annex B NAL units from `01 00 00` packets, reassembles Access Units by `ptsMs` and `AUD (NAL 35)`, waits for VPS/SPS/PPS and a keyframe, and decodes directly to `SurfaceView`. Uses a 45 ms jitter buffer for smooth pacing, supports **Standard / High Quality** stream parameters (with automatic fallback), limits auto-recovery to 2 attempts to avoid restart loops, and pauses background thumbnail requests during preview to preserve bandwidth.
- **Remote Capture & Mode Sync**: mode switching (`SetOptions`) and start/stop recording go straight over TCP `6666`, **keeping live preview active during recording** for framing. **Taking a photo briefly pauses preview → captures → auto-resumes preview** to avoid channel conflicts. Uses the official `CameraCaptureState` enum to distinguish video recording from photo shooting (preventing false `REC` indicators during photos) and listens for notifications `8198`, `8200`, `8201`, `8202`, `8208`, `8211`, and `8212`.
- **Gallery Thumbnails & Caching**: bounded concurrency (`Semaphore(2)`) with multi-source fallback (`GetMiniThumbnail` → `.lrv` proxy `GetMiniThumbnail` → HTTP `80` downsampled photo / `MediaMetadataRetriever` first-second video frame), plus both `LruCache` memory cache and disk cache (`cacheDir/thumbs/`).
- **In-App Video Streaming**: a lightweight local loopback HTTP proxy (`127.0.0.1`) routes `VideoView` playback and `Range` seek requests through `WifiNetworkBinder` over the camera Wi-Fi (so playback still works with mobile data enabled). Prefers smaller `.lrv` proxy files and automatically falls back to the original `.mp4`.
- **Fast Transfer & Delete**: streams downloads with a 256 KB buffer and saves atomically via `MediaStore` (`IS_PENDING`) to `Pictures/GoUltra` and `Movies/GoUltra` (no storage permission needed). Deleting a video via `CMD_DELETE_FILES (12)` also removes its matching `.lrv` proxy file.

---

## References

- Insta360 GO Ultra User Manual (Wi-Fi connection workflow)
- [Daiki-Iijima/insta360-go-ultra-sdk](https://github.com/Daiki-Iijima/insta360-go-ultra-sdk) (TCP `6666` / H.265 live stream protocol)
- [veelenga/insta360-go-ultra-transfer](https://github.com/veelenga/insta360-go-ultra-transfer) (file listing, thumbnails, and HTTP `80` session gating)
- [RigacciOrg/insta360-wifi-api](https://github.com/RigacciOrg/insta360-wifi-api) (protobuf schemas and state definitions)

> **Disclaimer**: Unofficial open-source project, not affiliated with Insta360 / Arashi Vision. Use at your own risk.
