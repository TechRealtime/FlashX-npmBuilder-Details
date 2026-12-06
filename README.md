<div align="center">

# ⚡ FlashX npmBuilder

**Zero-friction local build studio, multi-app preview server & Cloudflare Pages deployer for AI-generated and modern web projects.**

[![Version](https://img.shields.io/badge/version-v1.4.0-blue?style=flat-square)](https://github.com/TechRealtime/FlashX-npmBuilder/releases/tag/v1.4.0)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D6?style=flat-square&logo=windows)](https://github.com/TechRealtime/FlashX-npmBuilder/releases/latest)
[![Upcoming](https://img.shields.io/badge/Linux%20%26%20macOS-Coming%20Soon-f59e0b?style=flat-square)]()
[![License](https://img.shields.io/badge/license-MIT-emerald?style=flat-square)](https://github.com/TechRealtime/FlashX-npmBuilder/blob/main/LICENSE)

<br/>

**Development Stack:**
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Bundler-646CFF?style=flat-square&logo=vite&logoColor=white)
![C# WPF](https://img.shields.io/badge/C%23_.NET-WPF_Manager-512BD4?style=flat-square)

**Supported Packages & Frameworks:**
![React](https://img.shields.io/badge/React-Supported-10b981?style=flat-square)
![Vite](https://img.shields.io/badge/Vite-Supported-10b981?style=flat-square)
![Next.js](https://img.shields.io/badge/Next.js-Static%20%26%20.next-f59e0b?style=flat-square)
![Create React App](https://img.shields.io/badge/Create_React_App-Supported-10b981?style=flat-square)
![Astro](https://img.shields.io/badge/Astro-Supported-10b981?style=flat-square)
![Vue](https://img.shields.io/badge/Vue-Supported-10b981?style=flat-square)
![Svelte](https://img.shields.io/badge/Svelte-Supported-10b981?style=flat-square)
![Static HTML/CSS/JS](https://img.shields.io/badge/Static_HTML%2FCSS%2FJS-Supported-10b981?style=flat-square)

<br/><br/>

<img src="assets/FlashQuots.png" alt="FlashX npmBuilder Banner" width="100%" />

</div>

---

## 🎯 Main Goal of FlashX npmBuilder

AI code tools—like **Google AI Studio, Claude Artifacts, v0 by Vercel, Bolt.new, Lovable, and ChatGPT**—make generating full frontend apps effortless, but running them locally often turns into terminal frustration:

- `npm error code ERESOLVE` peer dependency mismatches (e.g., React 19 vs. packages pinned to React 18)
- Broken `esbuild` pins inside Vite exports
- Malformed `package.json` syntax (trailing commas, comments, missing `"build"` scripts)
- Manually juggling ports, local network IPs for mobile testing, and orphan background `node.exe` processes

**The goal of FlashX npmBuilder** is to eliminate every bit of setup friction between raw web source code and a live running preview. Drop a `.zip`, a local folder, loose files, or a static HTML bundle into FlashX—and it automatically heals dependencies, compiles production assets, hosts isolated localhost & mobile LAN QR previews, and deploys to Cloudflare Pages in one workflow without needing VS Code or manual CLI setup.

---

## ✨ What's New in `v1.4.0`

### UI & Dashboard Enhancements
- **Three-Theme System (Light / Midnight Dark / Matte Graphite):** Added a 3-way header theme cycle featuring a brand-new **Matte Graphite** theme (`#181818` canvas, `#212121` elevated cards/header/drawers, `#141414` terminal window) alongside Light Mode and Midnight Dark (`#0e0f12`).
- **Adaptive Build Stepper & 2×2 Pulse Grid:** Replaced static progress pills with a responsive vertical pipeline checklist (`4 steps` for npm projects, `2 steps` for Static HTML sites) featuring an animated **2×2 Pulse Grid**, smooth paused silver shimmer on the active step, hollow pending circles, checkmarks for completed steps, and a ~`0.6s` completion tick hold at `100%` before switching to preview.
- **Redesigned `Ask` Storage Dialog:** Replaced the old Ask popup with a clear storage prompt showing the project badge and two dedicated cards: **Save to Builds (Persistent)** and **Temporary Session (Auto-Clean)**.
- **Warm Amber Accents for Temporary Builds:** Temp Mode now visually signals ephemeral builds across the capsule-rounded `Keep | Temp | Ask` selector, drop-zone border/icon, circular build ring, terminal activity sweep line, selected terminal category filters (`All`, `Install`, `Build`, `Error`), and auto-scroll accent.
- **Folder & Loose-File Drag-and-Drop:** Drag uncompressed folders, nested directories, or loose project files directly into **Workspace Source**—FlashX packages them cleanly on the client side before building.
- **Layout, Scroll & Usability Refinements:**
  - Fixed flex-scroll clipping on shorter browser windows so vertical scrolling works smoothly top-to-bottom without locking upward scroll, and eliminated drag-over horizontal overflow.
  - Added a desktop **Mini / Max / Wide** margin toggle in the header (defaulting to **Mini Margin**), compact ~90% native UI density, and clean `FlashX` branding on narrow mobile screens.
  - Defaulted `Detailed Log` to `OFF` (and hid it on mobile screens `< 640px`), removed redundant `"Kept"` badges from saved projects (`Temp` shown only for ephemeral builds), added **`Enter`** to save / **`Escape`** to cancel inline project renames, added Cloudflare deployed-project search & URL copy buttons, replaced folder emojis with layered folder SVGs, and restyled `Cancel Build` as a rounded neutral pill.

### Backend & Installer Tweaks
- **Direct In-App Node.js Update & Install:** Added `POST /api/nodejs/install_update` and live download progress/error reporting on `GET /api/nodejs/status`, powering the new **Update & Install** button and progress bar inside **Settings → Node.js Runtime & Updates**.
- **Isolated Multi-App Preview Asset Routing:** Added CSS preview asset normalization (`process_css_for_preview`) and referer-first preview fallback ordering in `preview_server.py` / `main.py` so multiple hosted builds resolve styles and scripts cleanly without dashboard asset collisions.
- **Single Bundler Installer:** Compiled the updated Python service (`FlashXService.exe`) and React dashboard into `FlashX_npmBuilder_Setup_v1.4.0.exe` via PyInstaller + Inno Setup 6.

---

## 📦 Supported Frameworks & Packages

| Framework / Package | Detection | Build Output | Support | Notes |
| :--- | :--- | :--- | :---: | :--- |
| **Vite / React** | `vite`, `react` | `dist/` | Full | Full SPA routing; auto-removes conflicting `esbuild` pins |
| **Next.js** | `next` | `out/` or `.next/` | Partial | Static export & `_next/static` auto-normalized; SSR APIs/DBs require Node server |
| **Create React App** | `react-scripts` | `build/` | Full | Standard CRA production bundle with SPA fallback |
| **Astro / Vue / Svelte** | `astro`, `vue`, `svelte` | `dist/` | Full | Static production builds with multi-page & SPA routing |
| **Static HTML / CSS / JS** | `index.html` (no `package.json`) | Direct copy | Full | Zero-npm instant hosting with CORS-free localhost & LAN preview |
| **Backend Node / Python APIs** | Express, FastAPI, DB servers | N/A | Unsupported | Frontend bundler only — persistent API/DB servers are not hosted |

---

## ⚙️ Core Architecture & Capabilities

- **Self-Healing Build Engine:** Sanitizes broken `package.json` syntax, injects missing build scripts, and falls back gracefully through `--legacy-peer-deps` / `--force` on `ERESOLVE` errors.
- **Multi-App Dynamic Reverse Proxy:** Hosts multiple built apps simultaneously on localhost subpath URLs (`/preview/<id>/`) with dynamic `<base>` and CSS path normalization.
- **Mobile LAN Testing via QR Code:** Automatically detects your current local network IP across Wi-Fi / Ethernet changes and generates an instant mobile camera QR code for every build.
- **Dual-Port Isolation & Managed 16-Port Pool:** Separates dashboard/preview traffic (Port A) from interactive WebSocket terminals and Cloudflare Workers deployments (Port B), secured by mutual session handshake authentication (`X-FlashX-Auth`).
- **Windows Job Object Sandboxing & Process Control:** Cleanly tracks spawned build sub-processes and lets you terminate all active Node.js and background build jobs in one click.
- **1-Click Cloudflare Pages Deployment:** Connect via Cloudflare OAuth or API token, search deployed Cloudflare projects, copy live edge URLs, and publish directly from the dashboard.
- **Native Desktop Manager, Tray Daemon, CLI & MCP:** Includes fast-booting C# WPF `FlashXManager.exe`, background `pystray` daemon, global CLI (`flashx` / `skynode`), and Claude Desktop MCP integration.
- **Smart Build Caching:** Optionally caches dependency footprints locally for rapid re-builds of recurring project dependencies.

---

## 🛠️ Tech Stack & Development Languages

| Component | Languages & Frameworks |
| :--- | :--- |
| **Frontend Dashboard** | JavaScript / React 19, Tailwind CSS v4, Lucide Icons, JSZip, QRCode, Vite |
| **Backend Engine** | Python 3.12, FastAPI, Uvicorn, Pydantic, Psutil, Pystray, PyInstaller |
| **Desktop Manager** | C# / .NET WPF (`FlashXManager.exe`) & Tkinter fallback |
| **Packaging & Setup** | Inno Setup 6 (`FlashX_npmBuilder_Setup_v1.4.0.exe`) |

---

## 💻 Platform Support & Roadmap

| Platform | Status | Notes |
| :--- | :---: | :--- |
| **Windows 10 / 11 (64-bit)** | ✅ Available | Single-file setup installer + background tray daemon + WPF manager |
| **Linux (`.AppImage` / `.deb`)** | 🔜 Coming Very Soon | Cross-platform process manager & native package builds in progress |
| **macOS (Apple Silicon & Intel)** | 🔜 Coming Very Soon | Native `.dmg` / `.app` bundle support planned next |

> Cross-platform releases for **Linux** and **macOS** are upcoming very soon!

---

## 🚀 Quick Start (Windows)

1. Download **`FlashX_npmBuilder_Setup_v1.4.0.exe`** from the [Latest Release](https://github.com/TechRealtime/FlashX-npmBuilder/releases/latest).
2. Run the setup wizard and launch **FlashX npmBuilder** (or **FlashX npmBuilder Manager**) from your Desktop or Start Menu.
3. Choose **Keep**, **Temp**, or **Ask** mode, then drop any `.zip`, project folder, or static HTML bundle into **Workspace Source**.
4. Track the live build steps & logs, scan the **QR Code** to preview on your phone over Wi-Fi, or click **Deploy to CF** to publish to Cloudflare Pages.

### System Requirements
- **OS:** Windows 10 / 11 (64-bit) *(Linux & macOS coming soon)*
- **RAM:** 4 GB minimum (8 GB recommended for large Next.js projects)
- **Node.js:** `v18+` *(Auto-detected with direct download & install inside **Settings**)*

---

## 📥 Downloads

- **Repository:** https://github.com/TechRealtime/FlashX-npmBuilder
- **All Releases:** https://github.com/TechRealtime/FlashX-npmBuilder/releases
- **Direct Installer (`v1.4.0`):** https://github.com/TechRealtime/FlashX-npmBuilder/releases/download/v1.4.0/FlashX_npmBuilder_Setup_v1.4.0.exe

---

## 👨‍💻 Author & License

- **Developed by:** **Saqlain Mushtaq** ([Tech Realtime](https://github.com/TechRealtime))
- **License:** Distributed under the **MIT License** ([LICENSE](https://github.com/TechRealtime/FlashX-npmBuilder/blob/main/LICENSE))
