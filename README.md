# DesktopVolumeStatus

Publishes a Windows desktop's **system-output** (speakers/headphones) mute state
to a dedicated `desktop-status` branch of this repo, so it can be checked
remotely — including by Claude on the web — while you're away from your desk.

## Why it works this way

Claude running on the web lives in an isolated cloud container with **no
connection to your PC's audio hardware**. It *can* read this GitHub repo. So the
desktop publishes its own mute state to the repo on a schedule, and any remote
reader just reads the published file. Every reading carries a UTC timestamp, so
a stale reading (PC asleep, off, or the task stopped) is always detectable — you
never get a false "it's muted."

## Contents

| File | Purpose |
|------|---------|
| `Report-MuteStatus.ps1` | Reads the default playback device's mute state via the Windows Core Audio API (no external modules) and writes `mute-status.json`. With `-Commit`, publishes it to the status branch. |
| `Install-MuteStatus.ps1` | One-time setup: status branch + dedicated git worktree + Scheduled Task (every 2 min). |
| `HANDOFF.md` | Full context for a desktop Claude to finish and verify the setup. |

## Setup (run once on the desktop)

```powershell
cd path\to\DesktopVolumeStatus
powershell -ExecutionPolicy Bypass -File .\Install-MuteStatus.ps1
```

You may get a one-time GitHub credential prompt on the initial push; after that,
Git Credential Manager caches it and scheduled pushes run unattended.

Requirements:
- **Stay logged in** (a locked screen is fine; a full log-off is not) — reading
  audio needs your Windows session.
- **HTTPS remote recommended** so credentials are cached. With an SSH remote,
  use a passphrase-less key or a running agent.

## The published file — `mute-status.json` (on branch `desktop-status`)

```json
{
  "muted": true,
  "volumePercent": 0,
  "target": "system-output",
  "machine": "QORE-DESKTOP",
  "checkedUtc": "2026-07-22T23:26:00Z",
  "ok": true,
  "error": null
}
```

## Checking it while away

Ask Claude on the web **"is my desktop muted?"** It reads `mute-status.json`
from the `desktop-status` branch and reports the state plus how fresh the
reading is. A reading older than a few minutes is flagged as stale rather than
trusted.

## Stop / remove

```powershell
Unregister-ScheduledTask -TaskName QoremTV-MuteStatus -Confirm:$false
git worktree remove ..\DesktopVolumeStatus-status
git branch -D desktop-status   # optional
```

## Limits

- Reports the **default playback device**; follows device switches automatically.
- `volumePercent` is informational; `muted` is the authoritative flag.
- System output only. Microphone is a separate endpoint and isn't covered here.
