# Mio 同步畫面 Mio Screen Sync

把 PC 畫面透過區網同步給手機看：PC 端產生 QR Code，
手機掃描後立即接收畫面。不經網際網路、不上雲端。

本程式是為 Android 寫的，也多了一個讓 iPhone 接收畫面的功能：
iPhone 免裝 App，用瀏覽器掃了就能看；
Android App 還能反過來把手機畫面送到 PC。

## 直接下載

- PC 版（Windows）：到 [Releases](https://github.com/Shuh-Taiwan/mio-screen-sync/releases) 下載 `MioScreenSync.exe`（免安裝，單一檔案）
- Android App：到 [Releases](https://github.com/Shuh-Taiwan/mio-screen-sync/releases) 下載 `MioScreenSync.apk`

## 功能

| 方向 | 接收端 | 畫面 | 聲音 |
| --- | --- | --- | --- |
| PC → Android App | Android App | ✓ | ✓ |
| PC → iPhone／iPad | 瀏覽器 | ✓ | — |
| PC → 其他裝置 | 瀏覽器 | ✓ | — |
| Android → PC | PC 接收頁籤 | ✓ | — |

- 8 種語言：繁體中文、English、日本語、한국어、Español、Português、Deutsch、Français
- PC 與 Android 都內建「檢查更新」（手動按下才檢查，不自動更新）
- QR Code 每次啟動隨機產生，未經掃描的裝置連不進來

## 使用方式

PC → 手機：
1. PC 開啟程式，停在「分享畫面」頁籤。
2. 手機 App 按「掃描 QR Code」，或用瀏覽器開程式顯示的網址。

手機 → PC：
1. PC 切到「接收畫面」頁籤。
2. Android App 切到「發送畫面」，掃 PC 上的 QR Code，按「開始發送」。

## 系統需求

- PC：Windows 10／11
- Android：Android 6.0 以上
- PC 與手機需在同一個區網（同一個 Wi-Fi）

## 其他

- 授權：保留所有權利（見 LICENSE）
- 打賞：[Ko-fi](https://ko-fi.com/shuhtaiwan)
