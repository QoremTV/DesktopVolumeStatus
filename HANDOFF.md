# HANDOFF — for a desktop Claude taking over

**Written:** 2026-07-22T23:26Z by Claude on the web (cloud session, model `claude-opus-4-8`).
**For:** a Claude running on QoremTV's Windows desktop, which can actually run
PowerShell and touch the audio hardware — something the cloud session cannot.

This file is a complete context dump so you can finish and verify the setup
without re-deriving anything. Read it top to bottom before acting.

---

## 1. The goal (in the user's words)

> "can you confirm that my desktop computer is muted since I'm away"

Refined through follow-ups:
- **OS:** Windows.
- **What to check:** **system output** (speakers/headphones) mute state — NOT
  the microphone.
- **Desired UX:** the user doesn't want a visual/OBS overlay. They just want to
  **ask a Claude "is my desktop muted?" while away and get a truthful answer.**

## 2. Why the architecture is what it is

The web/cloud Claude runs in an **isolated Linux cloud container** with no path
to the desktop's audio hardware. It *can* read GitHub repos. So the design is:

```
[Windows desktop]  --reads mute state-->  mute-status.json
       |                                        |
       | (Scheduled Task, every 2 min)          | git push --force-with-lease
       v                                        v
   Report-MuteStatus.ps1  ------------>  branch "desktop-status" on GitHub
                                                |
                                                | reads file
                                                v
                                     [Claude on the web answers the user]
```

The status file carries a UTC timestamp (`checkedUtc`) so any reader can tell a
**fresh** reading from a **stale** one (PC asleep/off/task stopped). This is the
key safety property: never falsely report "muted."

## 3. What already exists (do NOT redo)

### This repo — `QoremTV/DesktopVolumeStatus` (the standalone home for the tool)
Started empty. The cloud session populated it on branch `main`:
- `Report-MuteStatus.ps1` — self-contained Core Audio reader + publisher.
- `Install-MuteStatus.ps1` — one-time installer (branch + worktree + scheduled task).
- `README.md` — user-facing docs.
- `HANDOFF.md` — this file.

### The overlays repo — `QoremTV/overlays` (earlier attempt, still open)
The same tool was first added there under `tools/desktop-mute/` on branch
`claude/desktop-mute-status-jr1jx2`, as **draft PR #1**
(https://github.com/QoremTV/overlays/pull/1). It is functionally identical.
**Decision needed from the user:** keep the tool here in DesktopVolumeStatus and
close overlays PR #1, or vice-versa. Don't run both installers — they share the
same Scheduled Task name (`QoremTV-MuteStatus`) and would fight. Recommend: use
**this** dedicated repo, close PR #1.

## 4. What has NOT been done yet (your job)

Nothing has actually run on Windows. The cloud session could only write code
(it's on Linux). You need to:

1. **Clone this repo** on the desktop (if not already):
   `git clone https://github.com/QoremTV/DesktopVolumeStatus`
2. **Run the installer** from PowerShell in that clone:
   `powershell -ExecutionPolicy Bypass -File .\Install-MuteStatus.ps1`
3. **Verify the reader works** — run once standalone and inspect the JSON:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Report-MuteStatus.ps1 -OutFile $env:TEMP\mute-test.json
   Get-Content $env:TEMP\mute-test.json
   ```
   Toggle system mute (Win volume flyout) and re-run to confirm `muted` flips
   between `true`/`false`. This is the one thing the cloud session could not
   validate — **please confirm the Core Audio interop actually reads correctly
   on this machine.**
4. **Verify publishing** — after the installer's initial push, confirm the
   `desktop-status` branch on GitHub has a `mute-status.json` with a recent
   `checkedUtc`, and that it refreshes ~every 2 min.
5. **Confirm credentials cache** — the scheduled task pushes unattended; make
   sure Git Credential Manager cached the HTTPS credential during the initial
   push (or that an SSH agent/keyless key is set up). If unattended pushes fail,
   this is the most likely cause.

## 5. Gotchas / things I could not test from the cloud

- **Core Audio vtable order.** `Report-MuteStatus.ps1` declares the
  `IAudioEndpointVolume` COM interface by hand; the methods must be in exact
  vtable order up through `GetMute` (they are, per MSDN). If `GetMute` ever
  returns garbage, suspect a vtable/order mismatch first.
- **Scheduled Task logon type.** Registered with `-User $env:USERNAME
  -RunLevel Limited`, runs "while logged in." Reading audio needs a live user
  session — **a locked screen is fine, a full log-off stops it.** If the user
  logs off regularly, revisit this.
- **`--force-with-lease` on the status branch.** Safe because there's a single
  writer (this desktop). The reporter self-heals a diverged lease by
  `fetch` + `reset --hard origin/desktop-status`. If you ever add a second
  publisher, this assumption breaks.
- **History bloat.** The reporter `--amend`s a single commit on `desktop-status`
  instead of appending, so the branch stays at one ever-updating commit. Don't
  "fix" this into normal commits or you'll get ~720 commits/day.

## 6. How the user actually uses it (the payoff)

While away, the user asks any Claude with access to this repo: **"is my desktop
muted?"** The reader:
1. Fetches `mute-status.json` from branch `desktop-status`.
2. Reports `muted` **and** the age of `checkedUtc`.
3. If the reading is older than ~a few minutes, flags it as stale (PC likely
   asleep/off) instead of trusting it.

## 7. Open decisions to raise with the user

1. Consolidate on this repo and close overlays PR #1? (recommended)
2. Keep the 2-minute cadence, or change it?
3. System output only, or also add microphone mute later? (separate endpoint —
   `eCapture` instead of `eRender` in the interop.)
