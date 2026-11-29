# Dolphin MMJR2 - VBI 分支（繁體中文共存版）

[繁體中文 (台灣)](README.md) | [English](README.en.md)

這是基於 Dolphin MMJR2 開發的個人分支（支援 VBI 垂直同步中斷跳過加速 hack、分數縮放，以及掌機繁體中文獨立共存）。起初是為了將 Sam Belliveau 的 VBI Skip 加速技術整合進 MMJR2 程式碼庫，後來逐步發展為持續維護並保留 MMJR2 經典直覺介面的分支版本，同時持續整合上游 Dolphin 的新功能與修正。

## 免責聲明
- **警告**：此分支基於較舊的程式碼庫開發，可能會存在專屬 Bug 且能提供的支援有限。若您是模擬器新手或追求最高穩定性，請使用[官方版 Dolphin](https://dolphin-emu.org/)。

## Android 系統需求

* **作業系統**：Android 5.0 Lollipop 或以上（SDK >= 21）
* **處理器**：支援 `arm64-v8a` ABI 的 64 位元 ARM CPU
* **顯示晶片**：支援 OpenGL ES 3.0 或以上之 GPU（實際效能大幅取決於[驅動品質](https://dolphin-emu.org/blog/2013/09/26/dolphin-emulator-and-opengl-drivers-hall-fameshame/)）；建議支援完整桌面級 OpenGL 特性以獲得最佳效能。

## 補充說明
- 本分支會在裝置根目錄建立 `/mmjr2-vbi/` 資料夾作為使用者目錄。
- 原分支套件 ID 為 `org.dolphinemu.mmjr`，可與官方 Dolphin 同時安裝共存（本共存版亦支援與其他版本獨立共存）。

## 資料夾結構
* `Cache`：遊戲封面、UID 快取與著色器（Shader）快取
* `Config`：設定檔
* `Dump`：從 Dolphin 傾印出的檔案
* `GameSettings`：各遊戲獨立自訂設定
* `GC`：記憶卡與系統 BIOS
* `Load`：圖形模組、Riivolution 補丁、自訂材質包、WiiSDSync
* `Logs`：除錯日誌（若啟用）
* `ResourcePacks`：Android 版不支援 Resource Packs，請改用 `Load` 資料夾
* `ScreenShots`：遊戲截圖
* `StateSaves`：即時存檔（Save States）
* `Wii`：Wii NAND 系統資料

## 自訂材質包（Custom Textures）
自訂材質包請放置於使用者目錄下的 `Load/Textures/[GameID]/`（長按遊戲選擇「詳細資訊」即可查看 Game ID）。

## Riivolution 補丁
Riivolution 補丁請放置於 `Load/Riivolution/[GameID]/`，解壓縮後長按遊戲並選擇「使用 Riivolution 補丁啟動」。

## 致謝
感謝以下開發者與團隊的貢獻：
- **Dolphin Team**：打造出強大的 GameCube / Wii 模擬器。
- **原版 MMJR 與 MMJR2 開發者**：建立並維護這系列重視效能與手感的分支。
- **Lumince**：長期維護 MMJR2 並授權後續延伸開發。
- **Sam Belliveau**：開發出 VBI Skip 加速技術。

---

## Dolphin（GameCube 與 Wii 模擬器）簡介

[官方首頁](https://dolphin-emu.org/) | [專案網站](https://github.com/dolphin-emu/dolphin) | [Buildbot](https://dolphin.ci/) | [論壇](https://forums.dolphin-emu.org/) | [Wiki](https://wiki.dolphin-emu.org/) | [問題追蹤](https://bugs.dolphin-emu.org/projects/emulator/issues)

Dolphin 是一款可在 Windows、Linux、macOS 與現代 Android 裝置上執行 GameCube 與 Wii 遊戲的模擬器，採用 GNU General Public License v2 以上（GPLv2+）條款授權。使用前請先參閱 [FAQ](https://dolphin-emu.org/docs/faq/)。

## 桌面版與建置需求摘要
- **Windows / Linux / macOS**：支援 64 位元作業系統、具備 SSE2 之現代 CPU（建議雙核心 3GHz 以上）及 OpenGL 3.3 / 4.4 / Vulkan / D3D11+ 顯示卡。
- **Android Studio 建置**：建置前請先執行 `git submodule update --init --recursive`，並以 Android Studio 開啟 `./Source/Android` Gradle 專案（原生 C++ 部分將由 Gradle 自動呼叫 CMake 編譯）。
- **指令列工具（`Dolphin` / `dolphin-tool`）**：完整指令列參數與映像檔轉換（`convert`、`verify`、`header`、`extract`）請參閱英文原版說明 [README.en.md](README.en.md)。
