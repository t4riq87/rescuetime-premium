<h1 align="center">Rescuetime Premium - Automatic Time Tracking and Focus Enforcement for Windows 10/11</h1>

<p align="center"><i>Rescuetime Premium is the paid tier of RescueTime for Windows 10/11, adding distraction blocking, real-time alerts, and weekly productivity reports on top of automatic app and website tracking. This page covers deployment requirements, configuration paths, focus-mode behavior, CLI flags, and common Windows fixes for admins and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1f6feb?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Rescuetime Premium on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://t4riq87.github.io/rescuetime-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

RescueTime Premium extends the free desktop agent with enforcement and reporting tools. The Windows client runs as a background process, samples the foreground window and browser URLs, scores each activity from Very Distracting to Very Productive, and uploads sessions to the RescueTime account on a short sync interval.

### What It Does

The agent records active-window titles and browser domains, classifies them against a built-in and user-editable category list, and stores rollups locally before syncing. Premium unlocks FocusTime sessions, which block a user-defined denylist of sites and apps for a fixed duration, plus real-time alerts that fire when a distraction threshold is crossed.

### Who It Is For

Knowledge workers, contractors billing hourly, and IT admins managing small teams of Windows 10/11 machines. Useful where you need measurable output reporting without an MDM, and where per-machine blocking rules must survive reboots and standard-user accounts.

### What Ships in the Build

The installer deploys the tray agent, a lightweight helper binary (`rtw.exe`) for scripted control, the offline categorizer database, and the browser extension stub for Chrome and Edge URL capture. Offline mode queues sessions locally when the network is unavailable.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 1809 (x64) | Windows 11 23H2 or later |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz |
| RAM | 2 GB | 8 GB |
| Display | 1024x768 | 1920x1080 |
| Storage | 350 MB free | 1 GB free (local rollup cache) |
| Network | 1 Mbps, intermittent | Always-on 5 Mbps for live sync |
| Account | RescueTime Free login | RescueTime Premium subscription |

## Key Features

* **Automatic Tracking** , samples foreground app titles and browser URLs every few seconds without manual timers.
* **FocusTime Blocking** , blocks a denylist of domains and executables for a set session length.
* **Real-Time Alerts** , fires a desktop notification when distracting minutes cross a configured threshold.
* **Weekly Reports** , generates a per-category breakdown each Sunday and emails or syncs it to the dashboard.
* **Offline Queue** , buffers sessions locally and replays them when connectivity returns.
* **Category Overrides** , lets you reclassify any app or domain and propagate the rule across the account.
* **Goal Tracking** , records daily productive-hour targets and surfaces progress in the tray tooltip.
* **Helper CLI** , exposes session control and sync commands for Task Scheduler and login scripts.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\RescueTime\config.json` | Primary agent settings (sync interval, blocking rules) |
| `%LOCALAPPDATA%\RescueTime\logs\` | Rotating agent and helper logs |
| `%APPDATA%\RescueTime\cache\` | Offline session queue and category cache |
| `%PROGRAMDATA%\RescueTime\policy.json` | Machine-wide policy overrides (admin-managed) |
| `%PROGRAMDATA%\RescueTime\blocklist.db` | Compiled FocusTime denylist database |
| `%LOCALAPPDATA%\RescueTime\updater\` | Update channel metadata and staged packages |

| Setting | Default | Notes |
|---|---|---|
| `syncIntervalSeconds` | `120` | Range 30 to 3600; higher values reduce bandwidth |
| `startWithWindows` | `true` | Toggle via tray menu or `rtw.exe --autostart off` |
| `updateChannel` | `stable` | Accepts `stable`, `beta`, `pinned` |
| `logLevel` | `info` | Accepts `error`, `warn`, `info`, `debug` |
| `focusBlockApps` | `true` | Enables executable-level blocking during FocusTime |
| `alertThresholdMinutes` | `25` | Distraction minutes before an alert fires |
| `telemetryEnabled` | `true` | Anonymous crash and usage stats only |

## Mode Comparison

| Mode | Blocking | Sync Interval | CPU (idle) | Local Storage | Best For |
|---|---|---|---|---|---|
| Free Tracking | None | 300 s | <1% | ~80 MB | Passive time logging |
| Premium Standard | Site denylist | 120 s | 1-2% | ~200 MB | Everyday deep work |
| FocusTime Session | Site + app denylist | 30 s (live) | 2-3% | ~250 MB | Timed sprint blocks |
| Offline Queue | Cached rules | Disabled | <1% | Up to 1 GB | Travel and metered links |
| Policy-Managed | Admin denylist | 120 s | 1-2% | ~200 MB | Shared workstations |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Open tray menu | `Ctrl+Alt+R` |
| Start 25-minute FocusTime | `Ctrl+Alt+F` |
| End current FocusTime | `Ctrl+Alt+Shift+F` |
| Pause tracking for 15 minutes | `Ctrl+Alt+P` |
| Resume tracking | `Ctrl+Alt+Shift+P` |
| Mark current activity productive | `Ctrl+Alt+Up` |
| Mark current activity distracting | `Ctrl+Alt+Down` |
| Open weekly dashboard | `Ctrl+Alt+D` |
| Force sync now | `Ctrl+Alt+S` |
| Toggle block overlay silence | `Ctrl+Alt+M` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--start-focus` | `minutes` | Starts a FocusTime session for the given duration |
| `--stop-focus` | none | Ends the active FocusTime session immediately |
| `--pause` | `minutes` | Suspends tracking for the specified window |
| `--sync` | none | Forces an immediate upload of queued sessions |
| `--categorize` | `app-or-domain` | Sets a category override for the target |
| `--autostart` | `on`/`off` | Enables or disables launch at login |
| `--log-level` | `error`/`warn`/`info`/`debug` | Sets runtime verbosity |
| `--status` | none | Prints tracking state and queue depth as JSON |

```
rtw.exe --start-focus 50 --log-level info
```

| Exit Code | Meaning |
|---|---|
| `0` | Command completed successfully |
| `1` | Invalid argument or malformed duration |
| `2` | Agent service not running |
| `3` | FocusTime session already active |
| `4` | Sync failed, session queued locally |

## Troubleshooting

### Tray Icon Missing After Login

Agent failed to start on a cold boot, often after a Fast Startup resume.

1. Open Task Manager and check for `RescueTimeAgent.exe` under Details.
2. If absent, run `rtw.exe --status` from `%LOCALAPPDATA%\RescueTime\`.
3. Confirm `startWithWindows` is `true` in `config.json`.
4. Disable Fast Startup in Control Panel, Power Options, Choose what the power buttons do.
5. Sign out and back in, then verify the tray icon appears.

### FocusTime Blocks Not Applying

Sites load normally during an active session, usually because the browser bypasses the local proxy.

1. Verify a session is active via `rtw.exe --status`.
2. Check the browser is using system proxy settings, not a VPN or DoH resolver that skips the loopback filter.
3. Confirm the target domain is in `blocklist.db` with `rtw.exe --categorize example.com`.
4. Restart the agent from the tray menu, then retest.

### Offline Queue Fails to Upload

Queue depth grows and the dashboard stops updating, typically after a long disconnect.

1. Run `rtw.exe --sync` and note the exit code.
2. Inspect `%LOCALAPPDATA%\RescueTime\logs\sync.log` for HTTP errors.
3. If queue exceeds 1 GB, reduce `syncIntervalSeconds` after connectivity returns.
4. Confirm Windows Firewall is not blocking `RescueTimeAgent.exe`.
5. Re-run `--sync` once and check dashboard timestamps.

### Alerts Fire Too Often

Notification floods during meetings or video calls.

1. Raise `alertThresholdMinutes` in `config.json` to 30 or higher.
2. Open the tray menu and mute alerts for the current session.
3. Reclassify the offending app with `--categorize` so it stops counting as distracting.
4. Restart the agent to apply changes.

## FAQ

### Does FocusTime block sites at the browser level or the network level?

FocusTime enforces blocking through a local loopback filter plus per-executable rules, so it applies to all installed browsers and to native apps that load remote content. Changes to `blocklist.db` require an agent restart to take effect.

### Can admins push blocking policy to multiple machines without an MDM?

Yes. A machine-wide `policy.json` under `%PROGRAMDATA%\RescueTime\` overrides per-user settings and is honored at agent start. Distribute it via Group Policy file preference or a login script calling `rtw.exe`.

### What happens to sessions recorded while offline?

Sessions are written to the local queue under `%APPDATA%\RescueTime\cache\` and replayed on the next successful sync. The queue caps at roughly 1 GB, after which the oldest rollups are compacted rather than dropped.

## Notes

RescueTime and Rescuetime Premium are trademarks of RescueTime, Inc. This page documents the Windows 10/11 client for administrative reference. Feature availability and paths may differ between releases; verify against your installed build.