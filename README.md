# **GaNgBaNg 2.0: Auto Discord Quest Completer**

> **by aricxoo**

A standalone, self-contained Windows desktop application ([`GaNgBaNg.exe`](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest)) with the **GaNgBaNg** Liquid Glass Quest Dashboard built in.  
It automatically scans your PC for all installed Discord clients, launches and injects the quest engine without restarting your running sessions, verifies that the tool actually started inside Discord, and tracks live quest progress in real time.

> [!TIP]
> **Download:** Grab the latest release from the [**Releases Page**](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest) or [**Direct Download `GaNgBaNg.exe`**](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest/download/GaNgBaNg.exe).

> [!NOTE]
> **What's New in `v2.0.0`:**
> - **1-Click `Fix & Relaunch (CDP)` Button:** Cleanly restarts running non-CDP / vanilla Discord clients with CDP enabled so injection and live quest stats work even if Discord was opened beforehand with DevTools disabled.
> - **Auto-Enable DevTools & Docked Support:** Automatically sets `DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING` in Discord's `settings.json` and fixes docked DevTools Console injection.
> - **100% Self-Contained EXE:** `gangbang.js` and the `G` icon are built directly into [`GaNgBaNg.exe`](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest) (no external files or source code needed).

> [!WARNING]
> **Disclaimer:** Using automation scripts in Discord may violate Discord's Terms of Service and can lead to account restrictions or enrollment blocks. Use at your own risk.

---

## Key Features

### Desktop Launcher ([`GaNgBaNg.exe`](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest))
- **Multi-Client Auto-Scan**: Automatically detects all installed and currently running Discord clients on Windows:
  - **Discord Stable** (`Discord.exe`)
  - **Discord PTB** (`DiscordPTB.exe`)
  - **Discord Canary** (`DiscordCanary.exe`)
  - **Discord Development** (`DiscordDevelopment.exe`)
  - **Vesktop** (`Vesktop.exe`)
- **No-Restart Guarantee + 1-Click `Fix & Relaunch (CDP)`**: Already-running Discord clients are **never** restarted when clicking `Launch & Inject`.
  - If a client has a Chrome DevTools Protocol (CDP) debug port open, [`GaNgBaNg.exe`](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest) injects silently via WebSocket (`Runtime.evaluate`).
  - If a client is running without a CDP port, [`GaNgBaNg.exe`](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest) automatically enables DevTools in Discord's `settings.json` (`DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING`), wakes the window if minimized, and injects via DevTools Console (supporting docked DevTools).
  - Need full CDP live stats or using vanilla Discord where DevTools was disabled before launch? Click **`Fix & Relaunch (CDP)`** in the UI to cleanly restart running non-CDP clients with CDP enabled in 1 click.
- **Potato-PC Safe Boot (Up to 5 Minutes)**:
  - Waits up to **300 seconds (5 minutes)** with a live elapsed timer (`Waiting (1m 15s)...`) for stopped clients to finish updating, logging in, and loading.
  - Checks that Discord's internal `QuestStore` has finished syncing before injecting, and retries up to 3 times if `0` quests appear prematurely right after startup.
- **Verified Injection & Failure Detection**:
  - Confirms `#gangbang-ui` / `#gangbang-consent` mounted and `window.gangbangLock === true` (with a post-inject stability check).
  - If the tool fails to start or closes immediately, the launcher detects it and marks that client in red (`Not active (...)`) instead of falsely reporting success.
- **Instant Live Sync (`250ms`) & Hover Quest Tooltip**:
  - Hover over any CDP-connected client row to view live in-place stats:
    - **Tool state**: `GaNgBaNg ON` or `OFF`
    - **Quests to do**: Incomplete, non-expired quests remaining
    - **Completed (to claim)**: Finished quests waiting to be claimed
    - **Already claimed**: Rewards already claimed
  - Each active CDP row also displays a live inline summary (`Active • X todo / Y claim`) and automatically updates when clients are started, stopped, or stopped inside Discord.

### Built-In Quest Engine (Liquid Glass UI)
Inside each injected Discord client, **GaNgBaNg** renders a floating translucent HUD:
- **Liquid Glass UI**: Frosted translucent glass panel (`backdrop-filter`), draggable header, double-click collapse, and glossy pill controls.
- **Quest Picker & Filters**: Select or deselect quests and filter by reward type (`IN-GAME`, `AVATAR DECORATION`, `ORBS`, `OTHER`) or task type (`VIDEO`, `GAME`, `STREAM`, `ACTIVITY`, `ACHIEVEMENT`).
- **Supported Quest Types**:
  - **Video (`WATCH_VIDEO`)**: Reports video watch progress at Discord's native cadence.
  - **Game (`PLAY_ON_DESKTOP`)**: Temporarily patches `RunningGameStore` on Discord Desktop/PTB/Canary.
  - **Stream (`STREAM_ON_DESKTOP`)**: Spoofs active stream metadata via `ApplicationStreamingStore`.
  - **Activity (`PLAY_ACTIVITY`)**: Sends activity heartbeats using an available DM or guild voice channel.
  - **Launch / Achievement Quests (`ACHIEVEMENT_IN_ACTIVITY`)**: Cannot be auto-completed by **GaNgBaNg**; launch-type quests must be launched and completed manually.
- **Auto-Claim + Manual Claim Markdown Tracker**:
  - When **Auto-claim rewards** is enabled, rewards without CAPTCHA are claimed automatically.
  - Any reward that requires **CAPTCHA** or fails auto-claim is marked in the **Manual Claim** drawer with interactive checkboxes, a **`Copy MD`** button (`- [ ] Quest Name (CAPTCHA)`), and an **`Open Quests`** shortcut.
- **Safe Re-Inject (`RUN_ID` Isolation)**: Re-injecting cleanly shuts down any previous instance before starting a fresh one.
- **Rate-Limit Aware Queue**: Serializes `POST` requests with retry/backoff on `HTTP 429` and `5xx`.

---

## How to Use

1. Download [**`GaNgBaNg.exe`**](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest) from the [**Releases page**](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest).
2. Double-click [**`GaNgBaNg.exe`**](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest). It automatically scans your PC for Discord clients.
3. Click any client row to include or exclude it from the run, then click **`Launch & Inject`** (or **`Fix & Relaunch (CDP)`** if a running client has no CDP / DevTools disabled).
4. Inside each Discord window, select your quests in the **GaNgBaNg** panel and click **`START`**.

### In-Discord Controls

| Control | What it does |
| --- | --- |
| **Drag Header** | Move the floating panel anywhere on screen. |
| **Double-click Header** | Collapse or expand the panel. |
| **`STOP`** | Stops all running tasks, restores patched Discord stores, removes the UI, and clears `window.gangbangLock`. |
| **`HIDE`** (or **`Shift + .`**) | Hides or shows the panel without stopping running quests. |
| **`⚙` (Settings Icon)** | Opens filters and runtime options (works both before and after clicking `START`). |
| **Options Toggles** | `Auto-enroll in quests`, `Auto-claim rewards`, `Sound on completion`, `Random 1-30min delay between cycles`. |

---

## Troubleshooting / FAQ

- **Running client shows `Online (Console)` instead of live quest counts:**
  - Windows/Electron only exposes internal quest counts over CDP (`--remote-debugging-port`). Click **`Fix & Relaunch (CDP)`** in [`GaNgBaNg.exe`](https://github.com/aricxooo/GaNgBaNg-2.0-Auto-Discord-Quest-Completer-App/releases/latest) to cleanly relaunch it with CDP enabled and unlock live hover stats.
- **Quests stay in `QUEUE` and Console shows `HTTP 429 (Too Many Requests)`:**
  - Discord rate-limits `POST /quests/{id}/enroll` when many quests are auto-enrolled back-to-back. Manually click **Accept Quest** on 2 to 3 quests inside Discord's Quests UI, then click `START` (or turn `Auto-enroll in quests` off).
- **`Achievement` quest aborted / `127.0.0.1:43210 ERR_CONNECTION_REFUSED`:**
  - Discord's Content Security Policy (CSP) blocks scripts from calling `*.discordsays.com` directly, so `ACHIEVEMENT_IN_ACTIVITY` quests are skipped unless a Vencord native helper or local relay is running.
- **`Game` / `Stream` quests require Desktop app:**
  - Browser Discord (`discord.com/app`) cannot spoof desktop game/stream processes; use Discord Stable, PTB, or Canary.

---

## License

[MIT](LICENSE)
