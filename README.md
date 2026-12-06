# FlashX npmBuilder ⚡

> **Tired of `npm error code ERESOLVE` and broken `package.json` files every time you download a project from Claude, AI Studio, or v0?**

**FlashX npmBuilder (`v1.4.0`)** is a lightweight Windows desktop utility and local build engine that turns any raw React, Vite, Next.js, or static web project into a live preview and production-ready build in seconds — without touching the terminal.

---

## ✨ What's New in `v1.4.0`

### UI & Dashboard Enhancements
- **Three-Theme System (Light / Midnight / Matte Graphite):** Toggle seamlessly between Light Mode, Midnight Dark (`#0e0f12`), and a new **Matte Graphite** theme (`#181818` canvas, `#212121` elevated cards/header/drawers, `#141414` terminal console).
- **Adaptive Build Pipeline Stepper:** Replaced static pills with an adaptive step checklist (`4 steps` for npm projects, `2 steps` for Static HTML sites) featuring an animated **2×2 Pulse Grid**, seamless paused silver shimmer on the active step, hollow pending circles, checkmarks for finished steps, and a ~`0.6s` completion hold at `100%` so the final checkmark tick renders cleanly before opening the preview view.
- **Redesigned `Ask` Storage Prompt:** Updated `AskModeModal` into a high-clarity selector displaying the project badge alongside **Save to Builds (Persistent)** and **Temporary Session (Auto-Clean)** option cards.
- **Amber / Yellow Accents for Temporary Builds:** Updated Temp Mode accents across the capsule-rounded `Keep | Temp | Ask` selector, drop-zone highlight, circular progress stroke, terminal activity sweep line, selected terminal category filters (`All`, `Install`, `Build`, `Error`), and auto-scroll accent.
- **Folder & Multi-File Drag-and-Drop:** Drop uncompressed project folders, nested directories, or loose files directly onto the Workspace Source card — FlashX packages them client-side before building.
- **Scroll, Density & Controls Polish:**
  - Fixed flex-scroll clipping so shorter Chrome windows scroll cleanly top-to-bottom and drag-over highlights never trigger horizontal scrollbars.
  - Added a desktop **Mini / Max / Wide** margin toggle in the header (defaulting to **Mini Margin**), compact native UI spacing, and shortened mobile header branding (`FlashX`).
  - Defaulted `Detailed Log` to `OFF` (hidden on mobile screens `< 640px`), removed the redundant `"Kept"` badge from saved builds (showing `"Temp"` only on ephemeral builds), added `Enter` to save / `Escape` to cancel inline project renames, added Cloudflare deployed-project search + URL copy buttons, replaced folder emojis with layered folder icons, and refined `Cancel Build` as a neutral pill.

### Backend & Runtime Tweaks
- **Direct In-App Node.js Update & Install:** Added `POST /api/nodejs/install_update` and live download progress / error fields on `GET /api/nodejs/status`, wired to a direct **Update & Install** button with live progress bar inside **Settings → Node.js Runtime & Updates**.
- **Isolated Multi-App Preview Routing:** Added CSS preview asset path normalization (`process_css_for_preview`) and referer-first preview fallback ordering so multi-app previews resolve assets cleanly without colliding with the dashboard bundle.
- **Version `v1.4.0` Single Installer:** Compiled with PyInstaller + Inno Setup 6 (`FlashX_npmBuilder_Setup_v1.4.0.exe`).

---

## 💡 Why FlashX npmBuilder Exists

If you've been coding with AI tools like Google AI Studio, Claude Artifacts, v0, Bolt, or Lovable, you know the drill: you download a fresh ZIP or export a repo, run `npm install`, and immediately hit a wall of red text:

- `npm error code ERESOLVE` — conflicting peer dependencies (React 19 vs. libraries expecting React 18).
- `peerOptional` `esbuild` mismatches in Vite projects.
- Trailing commas or missing `"build"` scripts in AI-generated `package.json` files.
- Running out of RAM when multiple builds spin up in the background.

**FlashX npmBuilder** handles these automatically in isolated local workspaces and spins up localhost + LAN mobile QR previews on the spot.

---

## ⚙️ What It Does Under the Hood

### 1. Smart Self-Healing Build Engine
Whenever you drop a ZIP, folder, or static site into FlashX:
- **JSON Sanitizer:** Cleans syntax quirks common in AI exports (trailing commas, inline comments, markdown fences).
- **Missing Script Injector:** Detects the framework and fills in `"build"` scripts when omitted.
- **Tiered Dependency Resolution:** Runs standard install first and automatically falls back through `--legacy-peer-deps` / `--force` on peer conflicts.

### 2. Instant Localhost & Mobile LAN Previews
- Live preview URLs and an inline mobile **QR Code** appear immediately upon build completion.
- Production ZIP packaging runs without blocking your live preview workflow.

### 3. Multi-Browser & Port Pool Isolation
- Operates across a managed **16-port pool** with dual-port separation (Dashboard/Preview vs. Interactive Terminal & Cloudflare Deployments) and session handshake token security.

### 4. Native Windows Desktop Manager & Tray Daemon
- **Instant Startup:** Native WPF desktop companion (`FlashXManager.exe`) opens with single-instance focus restoration and auto-starts the background tray daemon when needed.
- **Node.js Guardian:** Detects local vs. latest Node.js releases and lets you download and launch the official Windows installer straight from **Settings**.
- **Process Control:** One-click **End All Tasks** button to terminate lingering Node.js and background build jobs cleanly via Windows Job Objects.

---

## 🚀 Quick Start (`v1.4.0`)

1. Download **`FlashX_npmBuilder_Setup_v1.4.0.exe`** from the [Latest Release](https://github.com/TechRealtime/FlashX-npmBuilder-Details/releases/latest).
2. Run the setup wizard and launch **FlashX npmBuilder** (or **FlashX npmBuilder Manager**) from your Desktop or Start Menu.
3. Drag and drop any `.zip`, project folder, or static site into **Workspace Source** (`Keep`, `Temp`, or `Ask` mode).
4. Watch the live pipeline progress and logs, then open your **Localhost**, **LAN QR**, or **Cloudflare Pages** preview.

---

## 💻 System Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **RAM:** 4 GB minimum (8 GB recommended for larger Next.js builds)
- **Node.js:** `v18+` *(Detectable, checkable, and directly installable from inside Settings)*

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend Engine** | Python 3.12, FastAPI, Uvicorn *(Dual-port architecture with Windows Job Objects)* |
| **Desktop Manager** | C# .NET WPF (`FlashXManager.exe`) & System Tray Daemon |
| **Frontend Dashboard** | React 19, Tailwind CSS v4, Lucide Icons, Vite |
| **Installer** | Inno Setup 6 *(Single-file setup `FlashX_npmBuilder_Setup_v1.4.0.exe`)* |

---

## 📥 Download Latest Release

- **Releases Page:** https://github.com/TechRealtime/FlashX-npmBuilder-Details/releases/latest
- **Direct Installer (`v1.4.0`):** https://github.com/TechRealtime/FlashX-npmBuilder-Details/releases/download/v1.4.0/FlashX_npmBuilder_Setup_v1.4.0.exe

---

## 🤝 Feedback & Contributions

If you run into an AI-generated package format that FlashX didn't catch, or have ideas for future builds, feel free to open an **Issue**!
