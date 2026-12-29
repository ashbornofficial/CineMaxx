<div align="center">

<img src="./assets/readme/hero-banner.svg" alt="CineMaxx — Every Story. Every Screen. One Theater." width="100%" />

<br />

[![React](https://img.shields.io/badge/React-19.1-61DAFB?style=for-the-badge&logo=react&logoColor=0B0B0F)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6.3-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Electron](https://img.shields.io/badge/Electron-35-47848F?style=for-the-badge&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![HLS.js](https://img.shields.io/badge/HLS.js-Adaptive-FF3246?style=for-the-badge)](https://github.com/video-dev/hls.js)
[![WebRTC](https://img.shields.io/badge/PeerJS-Encrypted_P2P-38D975?style=for-the-badge&logo=webrtc&logoColor=0B0B0F)](https://peerjs.com/)
[![Tests](https://img.shields.io/badge/Vitest-41%2F41_Passing-2EA043?style=for-the-badge&logo=vitest&logoColor=white)](./tests)

<p>
  <strong>A futuristic movie, series, and anime streaming experience for the Web, PWA, and Windows Desktop.</strong><br />
  Zero trackers · Server-side secret protection · Custom dark Windows installer · Encrypted Watch Together rooms.
</p>

<p>
  <a href="#-showcase">Showcase</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-windows-desktop-app">Windows App</a> ·
  <a href="#-pro-video-player">Video Player</a> ·
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-security--privacy">Security</a>
</p>

> ⚠️ **Rights Notice:** Only connect video sources and streaming endpoints you have the legal rights to access and stream. CineMaxx ships in **demo mode** with sample data and a public test stream.

</div>

<img src="./assets/readme/divider.svg" width="100%" alt="" />

## ✨ Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./media-kit/pics/02-home-billboard-16x9.png" alt="CineMaxx Home & Glass UI" /><br />
      <sub><b>Cinema Glass UI</b> — Hero spotlight, Top 10 trends & instant shelves</sub>
    </td>
    <td width="50%" align="center">
      <img src="./media-kit/pics/03-player-cinema-16x9.png" alt="CineMaxx Pro Video Player" /><br />
      <sub><b>Pro Video Player</b> — Thumbnail scrubbing, Night Mode & Stats for Nerds</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./media-kit/pics/04-watch-together-16x9.png" alt="Watch Together Theater Mode" /><br />
      <sub><b>Watch Together</b> — Encrypted P2P rooms, voice chat & live reactions</sub>
    </td>
    <td width="50%" align="center">
      <img src="./media-kit/pics/05-windows-installer-16x9.png" alt="Custom Dark Windows Installer" /><br />
      <sub><b>Windows Desktop &amp; Installer</b> — Custom WPF wizard + NSIS backend</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./media-kit/pics/06-poster-wall-16x9.png" alt="CineMaxx Limitless Cinema" width="100%" />
</p>

<img src="./assets/readme/divider.svg" width="100%" alt="" />

## 🚀 Features

<table>
  <tr>
    <td width="50%" valign="top">

### 🎬 Discovery & Personalization
- **Weighted Taste Profile:** Ranks *"Top picks for you"* using loved (`+4`), liked (`+2`), saved (`+1.5`), watched (`+1`), and disliked (`-3`) signals.
- **Mood / Vibe Picker:** Instant shelves for *Quick laugh*, *Mind-bending*, *Rainy night*, *Edge of seat*, *Weekend binge*, *Feel-good*, and *Dark & gritty*.
- **TMDB Collections:** *"Part of the collection"* franchise view on movie pages in release order.
- **Watchlist Roulette:** *"Pick for me"* in My List & *"Surprise me"* matching active Explore filters.
- **India-First Platform Filtering:** Netflix, Prime Video, JioHotstar, ZEE5, SonyLIV, Apple TV+, Crunchyroll, MX Player, aha, Hoichoi & Lionsgate Play.
- **TV Remote / Smart-TV Navigation:** Arrow-key spatial focus navigation + Back key support.

    </td>
    <td width="50%" valign="top">

### 🛡️ Profiles, Privacy & Sync
- **Multi-Profile System:** Up to 5 profiles (including Kids mode), custom avatars, accent colors & AMOLED pure-black theme.
- **Parental Controls:** Salted SHA-256 Parent PIN, per-profile maturity ratings (`U` → `A`), profile locking, and PIN-protected profile deletion.
- **Local Backup & Restore:** Portable `.json` export/import with strict sanitization and **Merge vs Replace** prompts.
- **Encrypted Device-to-Device Sync:** Transfer data between devices via **PeerJS + AES-256-GCM (PBKDF2 100k iterations)** — zero server storage.
- **Your Year in Movies (`/stats`):** Hours watched, streaks, top genres, monthly chart, viewing persona, and downloadable PNG share card.
- **Zero Trackers:** All personal lists, history, ratings, and preferences stay strictly in the browser.

    </td>
  </tr>
</table>

<img src="./assets/readme/divider.svg" width="100%" alt="" />

## 🎛 Pro Video Player

Built for smooth adaptive streaming on both desktop and mobile:

| Capability | Description |
| :--- | :--- |
| **Multi-Server & Auto-Fallback** | Configure multiple licensed sources (`VITE_SERVERS` or in-app Settings) with manual switcher and automatic fallback on fatal direct errors. |
| **Subtitles & Styling** | Embedded HLS tracks, external `.vtt`, **local `.srt`/`.vtt` upload** (in-browser `.srt` → `.vtt`), live **±0.5s sync offset**, text size (`S/M/L`), color & background opacity. |
| **Seekbar Thumbnail Preview** | Hover scrubbing storyboard support via optional WebVTT sprite sheets (`#xywh=x,y,w,h`). |
| **Night Mode (Clear Dialogue)** | Lazy Web Audio `DynamicsCompressorNode` + `2.5 kHz` speech boost toggle (`N` key). |
| **Mobile Gestures & Lock** | Double-tap left/right `±10s` seek, vertical swipe brightness/volume HUD, **press-and-hold `2x` speed**, and **touch screen Lock**. |
| **Episode Drawer & Auto-Next** | Switch seasons/episodes without leaving the player, Skip Intro, 10s Up-Next countdown, and *"Resumed from… Start over"* toast. |
| **Casting, PiP & Diagnostics** | Chromecast, AirPlay, Picture-in-Picture (`P`), always-on-top **Mini Player** (Windows), and **Stats for Nerds** (`I`). |

<details>
<summary><b>⌨️ Keyboard Shortcuts (click to expand)</b></summary>

<br />

| Keys | Action |
| :--- | :--- |
| `Space` / `K` | Play / Pause |
| `←` / `→` or `J` / `L` | Seek back / forward 10s |
| `↑` / `↓` | Volume up / down |
| `M` | Mute / unmute |
| `F` | Toggle fullscreen |
| `P` | Picture-in-Picture |
| `C` | Subtitles & audio menu |
| `N` | Night mode (clear dialogue) |
| `I` | Stats for nerds overlay |
| `Shift + L` | Lock / unlock screen |
| `Hold video` | Temporary `2x` speed |
| `?` | Show shortcuts cheat-sheet |
| `Esc` | Close overlay / go back |

</details>

<img src="./assets/readme/divider.svg" width="100%" alt="" />

## 🍿 Watch Together (Theater Mode)

Host a synchronized movie night with friends over **PeerJS / WebRTC** — no backend database required:

- **6-character crypto-random room codes** & invite links
- **Suggest → Select → Ready Check → 3-2-1 Countdown**
- **Host-only playback control lock** (*Host only* vs *Everyone can control*)
- **Server-confirmed suggestion acknowledgements**
- **Live chat, floating emoji reactions & mesh voice chat**
- **Automatic host migration** if the host leaves mid-stream
- **Configurable custom PeerJS / STUN / TURN servers** for strict mobile carrier NATs (CGNAT)

<img src="./assets/readme/divider.svg" width="100%" alt="" />

## 🪟 Windows Desktop App

CineMaxx ships as a full-featured **Electron 35 (x64)** desktop application with a **completely custom dark installer wizard** (native WPF UI + real NSIS backend, zero extra runtime dependencies!).

### Desktop Features
- **In-App Configuration (Zero `.env`):** Configure TMDB key (**encrypted via Windows DPAPI**), video servers, subtitles, thumbnails, PeerJS/TURN, Discord RPC, and updates directly inside **Settings → App configuration**.
- **Custom Frameless Dark Titlebar & System Tray:** Minimize-to-tray, quick reopen, and tray playback controls.
- **Global Media Keys & Taskbar Controls:** `Play/Pause`, `Next`, `Previous` work globally, plus Windows **Taskbar Thumbnail Toolbar** and live playback progress bar.
- **Jump List & Deep Links:** Right-click taskbar shortcuts (*Search*, *My List*, *Watch Together*, *Settings*) and `cinemaxx://` protocol links.
- **Always-on-Top Mini Player:** Compact `420×236` floating corner window directly from the video player.
- **Native Release Notifications:** Desktop toast alerts when saved upcoming reminders release.
- **Hardware Acceleration Toggle & GPU Crash Fallback:** Safe software-mode restart prompt on repeated GPU crashes.
- **Discord Rich Presence:** Zero-dependency native Windows named-pipe IPC (optional Client ID in Settings).
- **Auto-Updater & First-Run Setup Wizard:** Powered by `electron-updater` (configure your GitHub repo in `electron-builder.yml`).

### Build Windows `.exe` & Custom Installer

```bash
npm install
npm run check            # ESLint + Vitest (41 tests) + Vite production build
npm run desktop:dev      # Build & launch Electron locally
npm run desktop:build    # Builds release/CineMaxx-Setup-0.1.0.exe (custom dark wizard)
npm run desktop:portable # Builds release/CineMaxx-Portable-0.1.0.exe
```

To customize the installer theme (colors, tagline, requirements, license text), edit [`installer/theme.json`](./installer/theme.json) and [`installer/assets/LICENSE.txt`](./installer/assets/LICENSE.txt), then run:

```bash
npm run desktop:installer
```

<details>
<summary><b>🔐 Windows Code Signing (optional)</b></summary>

<br />

To avoid Windows SmartScreen *"Unknown publisher"* warnings when distributing publicly, set your `.pfx` certificate environment variables before building:

```powershell
$env:CSC_LINK="C:\path\to\certificate.pfx"
$env:CSC_KEY_PASSWORD="your-cert-password"
npm run desktop:build
```

</details>

<img src="./assets/readme/divider.svg" width="100%" alt="" />

## 🏗 Architecture

<p align="center">
  <img src="./assets/readme/architecture.svg" alt="CineMaxx Architecture" width="100%" />
</p>

<details>
<summary><b>📁 Project Structure (click to expand)</b></summary>

```text
api/                        Vercel serverless functions (TMDB proxy, OG previews, sitemap, robots)
assets/readme/              Animated SVGs for GitHub README
electron/                   Electron main process, DPAPI config store, preload, tray, Discord IPC, updater
installer/                  Custom dark WPF wizard + real NSIS backend + theme.json + build script
media-kit/                  Rendered promotional MP4 ads (15s vertical & 45s widescreen) & cinematic shots
scripts/                    build-icons.mjs (Tabler subsetter), build-win-icon.mjs (.ico generator)
src/
  ├── api/                  TMDB client, offline demo catalog, row definitions, multi-server source resolver
  ├── components/           Hero, Card, Row, Rail, VideoPlayer, PlayerOverlays, BackupSyncCard, DesktopConfigCard…
  ├── context/              UserContext, TheaterContext (WebRTC), HoverContext
  ├── lib/                  backup (AES-256-GCM), recs, parental, safe, stats, subs, spatial, peerConfig…
  └── pages/                Route pages (Browse, Explore, Search, TitlePage, Person, Watch, Stats, Settings…)
tests/                      Vitest unit tests (API proxy, catalog, crypto backup, player, recs, parental, stats)
```

</details>

<img src="./assets/readme/divider.svg" width="100%" alt="" />

## ⚡ Quick Start (Web)

Requires **Node.js 18+** (tested on Node 22 LTS).

```bash
npm ci
npm run dev      # http://localhost:5173 (runs in 100% offline demo mode without .env)
```

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite dev server with local `/api/tmdb` proxy |
| `npm run lint` | Run ESLint 9 checks |
| `npm test` | Run all 41 Vitest unit tests |
| `npm run build` | Production build into `dist/` with PWA & `_headers` |
| `npm run preview` | Serve production build locally with security headers |
| `npm run check` | Run `lint` → `test` → `build` |

<details>
<summary><b>⚙️ Environment Variables (Web / Vercel — click to expand)</b></summary>

<br />

Copy [`.env.example`](./.env.example) to `.env` for web deployments (Windows desktop configures these directly inside Settings):

| Variable | Purpose |
| :--- | :--- |
| `TMDB_KEY` | Server-side TMDB API key or Read Access Token (never shipped to browsers) |
| `VITE_TMDB_PROXY` | Set to `/api/tmdb` to route calls through the serverless proxy |
| `VITE_SERVERS` | Optional JSON array of multiple servers (`[{ name, kind, movie, tv }]`) |
| `VITE_EMBED_MOVIE_URL` / `VITE_EMBED_TV_URL` | Fallback iframe player URL templates |
| `VITE_DIRECT_MOVIE_URL` / `VITE_DIRECT_TV_URL` | Fallback direct `.m3u8` / `.mp4` URL templates |
| `VITE_SUBS_URL` / `VITE_SUBS_LANGS` | External `.vtt` subtitle template & languages |
| `VITE_THUMBS_URL` | Optional WebVTT storyboard thumbnails URL template |
| `VITE_PEER_HOST` / `PORT` / `PATH` / `VITE_ICE_SERVERS` | Optional custom PeerJS signaling & STUN/TURN servers |
| `VITE_SITE_URL` / `SITE_URL` | Public URL for Open Graph share previews & `sitemap.xml` |

</details>

### Deploy on Vercel
1. Push this repository to GitHub (`.env`, `release/`, and `node_modules/` are git-ignored).
2. Import the project on [Vercel](https://vercel.com) (Vite is auto-detected).
3. Add your environment variables under **Settings → Environment Variables**.
4. Deploy — HTTPS, `/api/tmdb`, `/api/page` rich link previews, `/sitemap.xml`, and security headers are pre-configured in [`vercel.json`](./vercel.json).

<img src="./assets/readme/divider.svg" width="100%" alt="" />

## 🔒 Security & Privacy

- **Strict Content-Security-Policy** generated from configured origins (dynamically rewritten per-user in the Windows app!).
- **Hardened Headers:** `HSTS`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, `COOP`, and `CORP`.
- **Server-Side TMDB Secret:** Key stays on the server/Electron main process; read-only path allowlist + `sec-fetch-site`/`origin` checks prevent quota abuse.
- **DPAPI Secret Storage:** On Windows, `TMDB_KEY` is encrypted at rest via Electron `safeStorage`.
- **Hostile-Input P2P Validation:** Every Theater message is field-sanitized, image-host allowlisted, size-capped, and token-bucket rate limited.
- **Encrypted Device Sync:** Web Crypto **PBKDF2 (100k SHA-256) + AES-256-GCM** — signaling servers only see ciphertext.
- **No Source Maps, No Analytics, No Cloud Tracking.**

---

<div align="center">

<sub>
  This product uses the TMDB API but is not endorsed or certified by TMDB.<br />
  Demo artwork &amp; platform wordmarks belong to their respective owners (see <a href="./ARTWORK.md">ARTWORK.md</a>).
</sub>

<br /><br />

<img src="./assets/readme/divider.svg" width="100%" alt="" />

**Made with ❤️ for cinema lovers.**

</div>
