<h1 align="center">Hi, I'm Lin, Shang-Kai (Uyen666)</h1>

<p align="center">
  <strong>Biomedical Engineering @ Chang Gung University (CGU)</strong><br />
  Native Rust Tools · Android & Wear OS Launchers · Biomedical Computer Vision · 3D Game Engines<br />
  <sub>長庚大學生醫工程學系 · 原生系統工具、穿戴與掌機應用、生醫 AI 視覺驗證與 3D 遊戲引擎開發者</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Bevy-232326?style=flat-square&logo=bevy&logoColor=white" alt="Bevy" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
</p>

---

### What I Build / 開發領域

- **Native Systems & Media Utilities**：以 **Rust** 打造極致輕量、零依賴負擔的跨平台桌面與 CLI 工具（`egui`、`Tauri v2`、`FFmpeg` 串流重封裝）。
- **Android & Wear OS Engineering**：以 **Kotlin + Jetpack Compose** 開發掌機與智慧手錶自訂啟動器、硬體感測控制與 WebSocket 低延遲跨裝置連動系統。
- **3D Graphics & Game Engineering**：從底層打造 **Rust + Bevy (`wgpu` / WGSL)** 體素引擎（AO 梯度貪婪網格、Swept AABB 連續碰撞、流體物理）與 **Godot 4 (C#)** 多人連線框架。
- **Biomedical AI & Biomechanics** *(Private Lab / Clinical R&D)*：整合 **Google MediaPipe 3D 骨架追蹤**、**Polar BLE HRV / Radix-2 FFT 生醫訊號處理** 與臨床起立行走測試（TUG）驗證管線。

---

### Featured Public Projects / 精選公開專案

| Project | Stack | Highlights | Links |
| :--- | :--- | :--- | :--- |
| [**movtomp4**](https://github.com/Uyen666/movtomp4) | `Rust` `egui` `FFmpeg` | 4.5 MB 原生跨平台無損影音重封裝工具（MOV/MKV/TS → MP4），三段式智慧引擎、CLI 與 Windows 右鍵即轉 | [Releases](https://github.com/Uyen666/movtomp4/releases/latest) |
| [**cavegame_in_rust**](https://github.com/Uyen666/cavegame_in_rust) | `Rust` `Bevy` `WGSL` | 3D 體素遊戲引擎：AO 梯度貪婪網格、32-bit 頂點壓縮、Swept AABB 連續碰撞、非同步區塊載入與硬核生存系統 | [Code](https://github.com/Uyen666/cavegame_in_rust) |
| [**Kai_Launcher_galaxywatch5pro**](https://github.com/Uyen666/Kai_Launcher_galaxywatch5pro) | `Kotlin` `Wear OS` `Python` | **WristHub** — Galaxy Watch 5 Pro 自訂啟動器，結合 Compose HUD 錶盤、抬腕 Gemini 語音助理與毫秒級 PC 遙控守護程式 | [Code](https://github.com/Uyen666/Kai_Launcher_galaxywatch5pro) |
| [**UyenAndroidPlayer**](https://github.com/Uyen666/UyenAndroidPlayer) | `Kotlin` `Compose` `Android` | **UyenLauncher** — PS5 / SteamOS 風格 Android 掌機啟動器，支援全螢幕海報牆、Galgame 目錄識別與實時效能 HUD | [Code](https://github.com/Uyen666/UyenAndroidPlayer) |
| [**YoutubePlaylistManager**](https://github.com/Uyen666/YoutubePlaylistManager) | `JS` `Chrome MV3` `Gemini` | YouTube 播放清單 & Bilibili 收藏夾 AI 批次分類擴充功能，支援 0-Token 純擷取、一鍵建立原生清單與匯出 | [Releases](https://github.com/Uyen666/YoutubePlaylistManager/releases/latest) |
| [**blender5.1_copilot-Gemini-**](https://github.com/Uyen666/blender5.1_copilot-Gemini-) | `Python` `Blender` `Gemini` | Blender 5.x/4.x 非同步自然語言 AI 建模外掛，內建 AST 語法預檢、5.x 相容 Polyfill、自動容災與完整 Undo | [Releases](https://github.com/Uyen666/blender5.1_copilot-Gemini-/releases/latest) |
| [**ocg_ez_manager**](https://github.com/Uyen666/ocg_ez_manager) | `Python` `OpenCV` `FastAPI` `Vue 3` | 遊戲王 OCG 實體卡視覺掃描與九宮格卡冊管理系統，支援四角透視校正、1~5 鍵罕貴度入庫與 `.ydk` 取卡路線規劃 | [Code](https://github.com/Uyen666/ocg_ez_manager) |
| [**multiplayer_godot**](https://github.com/Uyen666/multiplayer_godot) | `C#` `.NET` `Godot 4` | Godot 4 3D 第一人稱多人連線遊戲模板（ENet、Jolt Physics、Forward+、手電筒權限同步） | [Code](https://github.com/Uyen666/multiplayer_godot) |

---

### Playable Web Mini-Games / 瀏覽器即開即玩小遊戲

| Game | Description | Live Demo |
| :--- | :--- | :--- |
| [**Win7 Chaos Simulator (`comvirus`)**](https://github.com/Uyen666/comvirus) | 復古 Windows 7 Aero 網路病毒彈窗生存模擬器 | [Play Live](https://uyen666.github.io/comvirus/) |
| [**Deep Water Exploration (`deepwater`)**](https://github.com/Uyen666/deepwater) | HTML5 海底深度探索與氧氣管理街機遊戲（支援觸控） | [Play Live](https://uyen666.github.io/deepwater/) |
| [**BIO-SYSTEM / BeamSeater (`Pac-man`)**](https://github.com/Uyen666/Pac-man) | 工業復古 CRT 風格無限生存 Pac-Man（Canvas 2D + 鎖幀物理） | [Play Live](https://uyen666.github.io/Pac-man/) |

---

### Tech Stack / 常用技術棧

- **Languages**: Rust · Kotlin · Python · C# · JavaScript · HTML5 / CSS3 · WGSL
- **Desktop / Mobile / Web**: Jetpack Compose · Wear OS · Tauri v2 · egui · FastAPI · Vue 3 · Chrome Extensions (MV3)
- **Graphics / Vision / AI**: Bevy (`wgpu`) · Godot 4 · Blender `bpy` · OpenCV · Google MediaPipe · Google Gemini API · FFmpeg
- **Tooling**: Git · GitHub Actions · Gradle · Cargo · Docker / ADB / WebSocket
