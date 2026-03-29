# YOINK — Claude Code Project Specification
> Paste this document at the start of every Claude Code session as the project brief.

---

## Project Overview

**App Name:** Yoink  
**Tagline:** "Grab anything from the web."  
**Bundle ID:** `com.yoink.app`  
**Repo:** `yoink-app`  
**Type:** Cross-platform desktop app (macOS, Windows, Linux)  
**Monetization:** Free with banner ads  

Yoink is a GUI wrapper around yt-dlp that handles installation of yt-dlp and ffmpeg automatically, then exposes all major yt-dlp features through an intuitive interface. It targets two user tiers: non-technical users who just want a URL → file experience, and power users who want full yt-dlp control.

---

## Tech Stack (Decided — Do Not Change)

| Layer | Choice | Reason |
|---|---|---|
| Shell | Electron | Cross-platform, Node.js bridge, ad SDK compatible |
| UI Framework | React 18 | Component model fits tiered UI |
| Bundler | Vite | Fast dev iteration inside Electron |
| Styling | Tailwind CSS | Utility-first, consistent design tokens |
| State | Zustand | Lightweight, no boilerplate |
| Database | better-sqlite3 | Local persistence for queue + schedules |
| Scheduler | node-cron | Runs in Electron main process |
| Packaging | electron-builder | Cross-platform builds |
| Auto-update | electron-updater + GitHub Releases | Free release pipeline |
| Ads | Carbon Ads or Google AdSense web SDK | Banner only |

---

## Design System

**Aesthetic:** Dark-mode first. Clean, utilitarian, slightly playful — matches the "Yoink" personality.  
**Primary color:** Electric lime `#C8FF00` on near-black `#111112` backgrounds.  
**Accent:** Muted slate for secondary elements.  
**Typography:** `DM Mono` for data/URLs, `Syne` for headings, system sans for body.  
**Icon concept:** Downward-pointing cartoon claw/hand — works at 16px and 512px.  
**Window:** Frameless with custom titlebar. Min size: 900×620px.  

---

## Application Architecture

### Process Model (Electron)

```
Main Process (electron/main.js)
├── IPC handlers (download, install, schedule, settings)
├── Binary installer (installer.js)
├── Downloader engine (downloader.js) — spawns yt-dlp child processes
├── Scheduler (scheduler.js) — node-cron, fires scheduled downloads
├── SQLite connection (db.js)
└── Tray icon + system notifications

Renderer Process (React app)
├── Simple Mode UI
├── Advanced Mode UI
├── Queue view
├── Scheduler view
└── Settings view
```

### IPC Channel Map

| Channel | Direction | Purpose |
|---|---|---|
| `install:check` | renderer → main | Check if yt-dlp + ffmpeg installed |
| `install:run` | renderer → main | Trigger binary installation |
| `install:progress` | main → renderer | Stream install progress |
| `download:start` | renderer → main | Start a download job |
| `download:progress` | main → renderer | Stream progress updates |
| `download:cancel` | renderer → main | Cancel a running download |
| `queue:get` | renderer → main | Fetch queue from SQLite |
| `queue:clear` | renderer → main | Clear completed items |
| `schedule:add` | renderer → main | Add a scheduled download |
| `schedule:list` | renderer → main | Get all schedules |
| `schedule:delete` | renderer → main | Remove a schedule |
| `settings:get` | renderer → main | Read settings |
| `settings:set` | renderer → main | Write settings |

---

## Folder Structure

```
yoink-app/
├── electron/
│   ├── main.js              ← Electron entry point, window creation, IPC routing
│   ├── installer.js         ← Detects + downloads yt-dlp and ffmpeg binaries
│   ├── downloader.js        ← Spawns yt-dlp, parses progress output, manages jobs
│   ├── scheduler.js         ← node-cron scheduler, triggers downloads
│   ├── db.js                ← SQLite init, schema, query helpers
│   └── preload.js           ← Context bridge (exposes safe IPC to renderer)
├── src/
│   ├── App.jsx              ← Root, routing between views, mode toggle
│   ├── main.jsx             ← React entry
│   ├── store/
│   │   ├── useAppStore.js   ← Global state (mode, settings, ad visibility)
│   │   └── useQueueStore.js ← Download queue state
│   ├── components/
│   │   ├── Layout/
│   │   │   ├── Titlebar.jsx      ← Custom frameless titlebar + nav
│   │   │   ├── Sidebar.jsx       ← Navigation sidebar
│   │   │   └── AdBanner.jsx      ← Fixed bottom ad strip (60px)
│   │   ├── Setup/
│   │   │   └── SetupWizard.jsx   ← First-launch installer UI
│   │   ├── SimpleMode/
│   │   │   ├── URLInput.jsx      ← Main URL bar
│   │   │   ├── FormatPicker.jsx  ← Best / Audio only / Choose
│   │   │   └── OutputPicker.jsx  ← Folder selector
│   │   ├── AdvancedMode/
│   │   │   ├── AdvancedShell.jsx ← Tab container
│   │   │   ├── tabs/
│   │   │   │   ├── FormatTab.jsx       ← Quality matrix, codec, container
│   │   │   │   ├── SubtitlesTab.jsx    ← Language, embed, auto-generated
│   │   │   │   ├── PostProcessTab.jsx  ← Convert, trim, metadata, thumbnail
│   │   │   │   ├── AuthTab.jsx         ← Cookies, credentials, netrc
│   │   │   │   ├── NetworkTab.jsx      ← Rate limit, proxy, retries
│   │   │   │   └── RawFlagsTab.jsx     ← Escape hatch: raw yt-dlp flags input
│   │   ├── Queue/
│   │   │   ├── QueueView.jsx     ← Full queue list
│   │   │   ├── QueueItem.jsx     ← Single item: progress, status, actions
│   │   │   └── ActiveDownloads.jsx ← Floating active progress panel
│   │   ├── Scheduler/
│   │   │   ├── SchedulerView.jsx ← List of scheduled downloads
│   │   │   └── ScheduleForm.jsx  ← Add/edit schedule (URL + options + time)
│   │   └── Settings/
│   │       └── SettingsView.jsx  ← Binaries, output dir, concurrency, theme, mode
│   └── styles/
│       └── globals.css       ← Tailwind base + CSS variables
├── public/
│   └── icons/               ← App icons all sizes (generated from master SVG)
├── electron-builder.yml     ← Build config for all 3 platforms
├── vite.config.js
├── tailwind.config.js
└── package.json
```

---

## SQLite Schema

```sql
-- Download history + active queue
CREATE TABLE downloads (
  id          TEXT PRIMARY KEY,       -- uuid
  url         TEXT NOT NULL,
  title       TEXT,                   -- populated after yt-dlp fetch
  status      TEXT NOT NULL,          -- pending | running | completed | failed | cancelled
  options     TEXT,                   -- JSON blob of yt-dlp options
  output_path TEXT,
  progress    REAL DEFAULT 0,         -- 0.0 to 1.0
  error       TEXT,
  created_at  INTEGER NOT NULL,       -- unix timestamp
  completed_at INTEGER
);

-- Scheduled downloads
CREATE TABLE schedules (
  id         TEXT PRIMARY KEY,
  url        TEXT NOT NULL,
  options    TEXT,                    -- JSON blob
  cron_expr  TEXT NOT NULL,           -- e.g. "0 8 * * 1"
  label      TEXT,
  enabled    INTEGER DEFAULT 1,
  last_run   INTEGER,
  created_at INTEGER NOT NULL
);

-- App settings (key-value)
CREATE TABLE settings (
  key   TEXT PRIMARY KEY,
  value TEXT
);
```

---

## Binary Installer Logic (`installer.js`)

1. Check for yt-dlp binary in `app.getPath('userData')/bin/`
2. Check for ffmpeg binary in same location
3. If missing, fetch latest release URLs from:
   - yt-dlp: `https://github.com/yt-dlp/yt-dlp/releases/latest`
   - ffmpeg: platform-specific static build (gyan.dev for Windows, evermeet.cx for macOS, johnvansickle.com for Linux)
4. Download with progress streaming → IPC `install:progress`
5. Set executable permissions (chmod on macOS/Linux)
6. Store binary paths in settings table
7. On every app launch: re-verify binaries exist and are executable

**Critical:** Never require system PATH. Always use absolute path to local binary when spawning yt-dlp.

---

## Downloader Engine Logic (`downloader.js`)

- Spawn yt-dlp as child process with `--newline` and `--progress-template` flags for parseable output
- Parse stdout lines: extract percentage, speed, ETA, filename
- Emit progress via IPC `download:progress` with structured object: `{ id, percent, speed, eta, filename }`
- On process exit: update SQLite status to `completed` or `failed`
- Support cancellation via `child.kill()`
- Concurrency: maintain a job pool, queue pending jobs, start new ones when slots open (default: 2 concurrent, configurable in settings)

---

## Feature Scope by Phase

### Phase 1 — Foundation ✅ Build first
- [ ] Electron shell with custom frameless window + sidebar nav
- [ ] First-launch Setup Wizard (install yt-dlp + ffmpeg)
- [ ] Simple Mode: URL input → format picker → download → progress bar
- [ ] SQLite init + download history
- [ ] Settings: output folder, binary paths, concurrent download limit

### Phase 2 — Queue + Advanced Mode
- [ ] Download queue view (pending, active, completed, failed)
- [ ] Retry / cancel / re-download actions
- [ ] Advanced Mode tab shell with Format tab
- [ ] Subtitles tab
- [ ] Playlist/channel detection + batch enqueue

### Phase 3 — Full Advanced Mode
- [ ] Post-processing tab (requires ffmpeg)
- [ ] Auth tab (cookies, credentials)
- [ ] Network tab (rate limit, proxy)
- [ ] Raw flags tab (escape hatch)

### Phase 4 — Scheduler + Tray
- [ ] Schedule form + scheduler view
- [ ] node-cron integration in main process
- [ ] System tray icon + minimize-to-tray
- [ ] System notifications on download complete

### Phase 5 — Distribution
- [ ] Ad banner integration (Carbon Ads)
- [ ] electron-updater + GitHub Releases pipeline
- [ ] Code signing setup (macOS notarization, Windows SmartScreen)
- [ ] electron-builder configs for all 3 platforms
- [ ] App icon final production assets

---

## Deferred Decisions (Resolve Before Phase 5)

| Decision | Options | Notes |
|---|---|---|
| Ad provider | Carbon Ads vs Google AdSense | Carbon is dev-friendly, lower CPM but cleaner |
| Code signing | Apple Developer ($99/yr) + Windows EV cert | Required for clean installs on both platforms |
| Auto-update server | GitHub Releases (free) vs S3 | GitHub Releases sufficient to start |
| App Store distribution | Direct download only vs Mac App Store | App Store has sandboxing restrictions that may conflict with binary spawning |

---

## Claude Code Session Instructions

When starting a new Claude Code session with this spec:

1. Paste this entire document as your first message
2. Say: **"Start with Phase 1. Initialize the project structure, install dependencies, and get a working Electron + React + Vite shell running with the custom titlebar and sidebar. Then implement the Setup Wizard."**
3. Keep this doc open — reference it when Claude Code asks clarifying questions
4. At the start of each new phase, paste this doc again with the note: **"Phase X is complete. Begin Phase X+1."**

---

*Spec version 1.0 — Generated during pre-build planning session*
