# Private Tool

A portable Windows optimisation app for technicians. One signed `.exe`, no install — run it on a client PC, work through the steps, and every change can be undone.

Built for Windows 11 (works on Windows 10), focused on gaming and responsiveness. French and English UI.

> **Status:** v0.1.4 beta

---

## Download

Grab the latest `Private Tool.exe` from the [**Releases**](https://github.com/idea37/pvt-tool/releases/latest) page.

- Portable: nothing is installed, no dependencies to add.
- Run it as **administrator** (it asks for elevation on its own).
- Run it next to its `Opti` data folder to use the folder's files directly, or send the `.exe` alone — it unpacks the files it needs on first run.

The app checks GitHub for a newer release at launch and shows an update banner; one click downloads it and restarts on the new version. You can also force a check from the sidebar (**Check for updates**).

---

## What it does

Everything is organised into pages in the left menu:

| Page | What it covers |
| --- | --- |
| **Overview** | The PC at a glance: recommended order of steps, system info, and an attention banner that flags what to fix — missing drivers, hot CPU, failing/full disk, RAM below its rated speed (XMP/EXPO off), Resizable BAR, Secure Boot, TPM, CPU virtualization and VBS. Plus a post-restart check that confirms the tweaks you applied are actually active. |
| **Sensors** | Live temperatures, clocks, power and usage read from HWiNFO, updated every second. |
| **NVIDIA** | Clean driver install with DDU, the Profile Inspector profile that matches the card, driver tweaks, and a one-click reset back to NVIDIA defaults. |
| **AMD** | Radeon clean-install tools (DDU, Radeon Software Slimmer) and registry tweaks, each with an exact undo. |
| **Windows** | Privacy and telemetry, useless services, Game DVR, Game Mode, mouse acceleration, svchost grouping, Delivery Optimization, WPBT, hardware-accelerated GPU scheduling, fast startup and more. One-click presets: **Safe / Recommended / Competitive / None**. |
| **Debloat** | A checklist of the preinstalled Microsoft apps actually present on the PC (Copilot, Teams, built-in games, OEM clutter...). Removes the selected ones for every account; Undo reinstalls them. System apps and the ones people keep (Photos, Store, Xbox...) are never listed. |
| **Power plan** | Windows, Ryzen and the BOHRV2 gaming plan — the one made for this CPU is marked. |
| **Network** | Connection check, ping test, a **bufferbloat test** (latency under load, graded A–F) and a **DNS benchmark** (finds and applies the fastest resolver), plus DNS and adapter tweaks — each with an undo. |
| **Profiles** | Save a whole setup (tweaks + power plan + DNS) to one file and apply it on every PC. |
| **Apps** | Install the usual apps in one go with winget — official sources, latest versions, no toolbars or extras. |
| **Tools** | Timer resolution tuning, cleanup, LatencyMon, GoInterruptPolicy, Autoruns, Everything, Eraser, DefenderControl, O&O ShutUp10++, Spicetify, and quick access to the UNDO and Backups folders. |

---

## Everything is reversible

Safety is built in — nothing is a one-way door:

- **Restore point + registry backup** made before the first change (and on demand from the Overview).
- **UNDO folder** — one undo file per tweak; *Undo everything active* rolls back every tweak that is on right now, newest first.
- **Registry backups** of every key the tool changes, kept in the Backups folder.
- Downloaded helper tools are **signature-checked** against their expected publisher before they are used.

---

## Bundled & on-demand tools

Some tools ship with the app; others are downloaded from their official source on first use (so the `.exe` stays small and antivirus-friendly) and kept for next time:

Display Driver Uninstaller (Wagnardsoft) · NVIDIA Profile Inspector (Orbmu2k) · HWiNFO · LatencyMon (Resplendence) · GoInterruptPolicy (spddl) · Autoruns (Sysinternals) · Everything (voidtools) · Eraser · DefenderControl (Sordum) · O&O ShutUp10++ (O&O Software) · Spicetify · SetTimerResolution / MeasureSleep.

All credit goes to their respective authors.

---

## Build from source

The tool targets **C# 5** and compiles with the `csc.exe` that ships with Windows — no Visual Studio, no NuGet, no .NET SDK to install.

```bat
build.bat
```

`build.bat` runs `make_payload.ps1` (which zips the `Opti` data folder into `payload.zip`), then compiles the sources into `Private Tool.exe` with the embedded payload. The render helper `Private Tool.exe --render <folder>` saves every page as a PNG and lists any untranslated strings — it changes nothing on the PC.

To cut a release: bump `AssemblyVersion` in `Core.cs`, run `build.bat`, then publish a GitHub Release tagged `vX.Y.Z` with the new `Private Tool.exe` attached. Clients on an older version pick it up automatically.

---

## Requirements

- Windows 10 or 11 (Windows 11 recommended; a few tweaks are 11-only).
- Administrator rights.
- An internet connection for the on-demand tools and updates.

---

## Disclaimer

Private Tool changes Windows settings, drivers and the registry. It makes a restore point and keeps an undo for every change, but you use it at your own risk. Not affiliated with Microsoft, NVIDIA, AMD or any of the third-party tools listed above.

Made by **static**.
