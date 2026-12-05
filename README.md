<div align="center">

<img src="apps/desktop/app-icon.svg" alt="ScreenSway logo" width="128" height="128" />

# ScreenSway

**Local-first screen recorder with automatic, cursor-aware zooms.**
Record once. ScreenSway follows the action with smooth zooms and pans, no keyframes needed.

[![Version](https://img.shields.io/badge/version-0.4.4-0a84ff?style=flat-square)](https://github.com/nvdekay/ScreenSway/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-15%2B-000000?style=flat-square&logo=apple&logoColor=white)](https://download.screensway.site/latest/ScreenSway-macos-universal.dmg)
[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)](https://download.screensway.site/latest/ScreenSway-windows-x64-setup.exe)
[![Browser](https://img.shields.io/badge/Browser-beta-0a84ff?style=flat-square&logo=googlechrome&logoColor=white)](https://screensway.site/app/)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey?style=flat-square)](LICENSE)

[![Release macOS app](https://img.shields.io/github/actions/workflow/status/nvdekay/ScreenSway/release.yml?style=flat-square&label=release)](https://github.com/nvdekay/ScreenSway/actions/workflows/release.yml)
[![Windows build](https://img.shields.io/github/actions/workflow/status/nvdekay/ScreenSway/windows.yml?style=flat-square&label=windows%20build)](https://github.com/nvdekay/ScreenSway/actions/workflows/windows.yml)
[![Deploy landing page](https://img.shields.io/github/actions/workflow/status/nvdekay/ScreenSway/web.yml?style=flat-square&label=site)](https://github.com/nvdekay/ScreenSway/actions/workflows/web.yml)

<br />

<a href="https://download.screensway.site/latest/ScreenSway-macos-universal.dmg"><img src="https://img.shields.io/badge/Download_for_macOS-0071E3?style=for-the-badge&logo=apple&logoColor=white" alt="Download for macOS" /></a>
&nbsp;
<a href="https://download.screensway.site/latest/ScreenSway-windows-x64-setup.exe"><img src="https://img.shields.io/badge/Download_for_Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows" /></a>
&nbsp;
<a href="https://screensway.site/app/"><img src="https://img.shields.io/badge/Try_in_browser-1c1c1e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Try in browser" /></a>

[🌐 Website](https://screensway.site/) · [📖 Architecture](docs/architecture.md) · [🗺️ Roadmap](docs/product.md) · [🚀 Releasing](docs/releasing.md)

</div>

---

## ✨ Highlights

|  |  |
|---|---|
| 🎯 **Cursor-aware zooms** | Zooms in where the pointer settles and pans smoothly with a spring camera. Adjust strength, timing and position, or add your own. |
| 🔒 **Local-first** | Recordings stay on your device as `.screensway` projects in `~/Movies/ScreenSway`. No account, no watermark, no upload. |
| 🎙️ **Audio that sounds right** | System audio and microphone with processing, webcam track with echo removal, and background music mixed on export. |
| ✂️ **Real editing** | Trim, middle cuts with undo/redo, caption-based cuts, speed changes (0.5–8×), redactions and region capture. |
| 💬 **Offline captions** | English and Vietnamese captions generated on-device, editable, exported as SRT. Speech search with chapters. |
| 🖼️ **Styled frames** | Built-in styles, frame types, brand kit, and filled 9:16 output with follow or held framing. |
| 📦 **Export anywhere** | MP4 up to 4K/60 fps, GIF, copy to clipboard, presets and a chosen export folder. |
| ⚡ **Automation** | Quick record, opt-in shortcut keys and `screensway://` links. |

## 💻 Platforms

| Platform | Status | Notes |
|---|---|---|
| <img src="https://cdn.simpleicons.org/apple/white" width="14" /> **macOS 15+** | ✅ Stable | Universal (Apple silicon + Intel). Ad-hoc signed, not notarized yet. |
| <img src="https://cdn.simpleicons.org/windows/0078D4" width="14" /> **Windows x64** | ✅ Available | Unsigned NSIS installer: SmartScreen asks for **More info → Run anyway**. Offline captions need AVX2. |
| <img src="https://cdn.simpleicons.org/googlechrome/white" width="14" /> **Browser** | 🧪 Beta | Chrome/Edge on a computer at [`screensway.site/app/`](https://screensway.site/app/). No captions, library or pause. |

Installed apps check a signed update feed after launch and install updates only after verifying their signature.

## 🧱 Tech stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri_2-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white)

## 🗂️ Repository

```text
apps/
├── desktop         Tauri 2 shell + React UI (studio in src/frame/)
├── web             Landing page (EN/VI)
├── studio-web      Browser version (beta), served at /app/
├── site            Cloudflare Worker serving the landing + browser app
├── downloads       Cloudflare Worker + R2: installers and update feed
└── analytics       Cloudflare Worker + D1: anonymous usage stats and feedback
packages/
└── core            Shared zoom engine, spring camera, frame painter, render plan
native/
├── macos-capture   Swift sidecar: ScreenCaptureKit capture + MP4 exporter
└── windows-capture Rust sidecar: capture, WASAPI audio, Media Foundation export, Whisper captions
docs/               Product, architecture, release and validation docs
```

## 🛠️ Development

### Requirements

- **Node.js** 22+ and **pnpm** 11+
- **Rust** stable
- **macOS:** Xcode Command Line Tools (the capture helper needs macOS 15+)
- **Windows:** Microsoft C++ Build Tools with Windows SDK, WebView2, CMake and LLVM/libclang

### Getting started

```bash
pnpm install

pnpm dev:web               # landing page
pnpm dev:site              # landing + browser version on one address (app at /app/)
pnpm dev:studio-web        # browser version alone

pnpm build:capture:macos   # macOS: build the Swift capture helper first
pnpm dev:desktop           # desktop app
```

On first use, macOS asks for **Screen Recording** permission. Recordings live in `~/Movies/ScreenSway`; exports go to `~/Movies/ScreenSway/Exports`.

### 🧪 Checks

```bash
pnpm typecheck && pnpm test                       # TS types + core and desktop UI tests
(cd apps/desktop/src-tauri && cargo test --lib)   # Rust unit tests
pnpm test:capture:macos                           # real screen/window/audio capture
pnpm build:macos                                  # universal app + compressed DMG
```

<details>
<summary><b>About <code>test:capture:macos</code></b></summary>

It performs real display and window recordings (with system audio and the default microphone; set `SCREENSWAY_TEST_MICROPHONE=0` to skip it), a trimmed export with a caption, exercises pause/resume and stop, and validates the MP4, audio track, manifest, pointer metadata and timeline alignment. With `SCREENSWAY_TEST_CAPTIONS=1` it also runs on-device captions in Vietnamese and English (needs Speech Recognition permission).

It requires Screen Recording permission, an unlocked screen, and `ffprobe` from FFmpeg.

</details>

<details>
<summary><b>End-to-end tests for the web apps and Workers</b></summary>

```bash
pnpm --filter @screensway/studio-web test:e2e   # browser version in Edge (BROWSER=chrome)
pnpm --filter @screensway/analytics test:e2e    # analytics API + dashboard on a local D1
pnpm --filter @screensway/downloads test:e2e    # downloads Worker on a local R2
```

</details>

### 🪟 Windows

The Windows helper (`native/windows-capture`, Rust) implements display/window capture, system audio and microphone processing, pause/resume, Studio MP4 export up to 4K/60 fps, and editable offline English/Vietnamese captions with SRT. Captions use a bundled 574 MB Whisper model and require AVX2. See [Windows validation](docs/windows-validation.md).

```bash
pnpm setup:windows-speech   # download and verify the bundled offline model
pnpm test:capture:windows   # real capture/audio checks; FFmpeg on PATH
pnpm test:export:windows
pnpm dev:desktop
pnpm build:windows          # NSIS installer in apps/desktop/src-tauri/target/release/bundle/nsis
```

The **Windows build** workflow runs the same build on `windows-latest` for relevant pushes to `main`.

## 🚀 Releases

Push a tag matching the app version (for example `v0.4.4`). The release workflow builds and verifies the macOS DMG, publishes the release, dispatches the matching Windows build from the same tag, and redeploys the site and the downloads Worker. See [docs/releasing.md](docs/releasing.md).

## 🔐 Privacy

ScreenSway works offline. Anonymous usage statistics are **opt-in** and never include recording content, file names or paths. The only other network request is feedback you choose to send. Details in [docs/analytics.md](docs/analytics.md).

## 📄 License

ScreenSway is free to use but **proprietary**: the source is public, not open source. See [LICENSE](LICENSE).

<div align="center">
<br />
<sub>Made with 💙 in Vietnam · <a href="https://screensway.site/">screensway.site</a></sub>
</div>
