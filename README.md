# Roblox Network Tuner

> **⚠️ ARCHIVED UNTIL FURTHER NOTICE — PLEASE USE AT YOUR OWN RISK.**
>
> This project **unknowingly breaks Windows Update** and **can break other core Windows system components**, services, and network configurations. Automatic restore and rollback features are **not** guaranteed to recover a broken system.

A lightweight Windows tool originally designed to reduce ping spikes, jitter, and input delay in Roblox by temporarily adjusting system and adapter settings during play.

<p align="center">
  <img src="2026-09-20-19-26-a135.png" alt="Interface" width="560" />
</p>

<p align="center">
  <a href="https://getsentrix.github.io/RBLX-Network-Tuner/"><strong>🌐 Live Showcase Website</strong></a> • 
  <a href="https://github.com/getsentrix/RBLX-Network-Tuner/releases/latest"><strong>📦 Releases (v2.5.1)</strong></a>
</p>

---

## Archive & Risk Notice

- **Status:** Archived until further notice; no active maintenance, bug fixes, or compatibility updates are planned.
- **System Impact:** Registry edits, timer overrides, service toggles, and adapter changes can interfere with Windows Update and core OS behavior.
- **Recovery:** Create a full system backup or restore point before running anything from this repository.

---

## Background: Why Roblox Lags on Windows

Even on fast connections, Roblox can experience rubberbanding and spikes due to OS-level defaults:

- **Background Wi-Fi Scans:** Periodic scans can interrupt game traffic for 100–300 ms.
- **System Timer Resolution:** Default Windows scheduling (~15.6 ms) can add dispatch latency.
- **Windows 11 CPU Throttling (EcoQoS):** Background or worker threads may be pushed onto efficiency cores.
- **Socket Buffering & Power States:** Winsock AFD batching and Energy Efficient Ethernet (EEE) can add wake latency.

---

## Features (Historical Reference)

- **Route & Telemetry Diagnostics:** Reads active Roblox client transport logs for server IP/port, ping, RFC 3550 jitter, and hop-by-hop probes (Gateway, ISP Edge, Roblox Edge).
- **Wi-Fi Lag Spike Killer:** Suppresses background Wi-Fi scans with signal/loss/jitter roaming guards and exit hooks; bypasses Wi-Fi tweaks on Ethernet.
- **Kernel Timer Request:** Requests a 0.50 ms (2000 Hz) timer resolution via `NtSetTimerResolution`.
- **UDP Fast Path:** Adjusts Winsock AFD datagram/copy thresholds (`1500`).
- **Priority & Power Tweaks:** Raises process/IO priority, disables EcoQoS, and toggles EEE during active sessions.
- **Contention Watchdog:** Flags competing transfers (OneDrive, Steam, Epic, torrents, Windows Update).
- **Bufferbloat Test:** Compares loaded vs. idle latency (`--bufferbloat`).
- **Snapshot Rollback:** Saves `tuner_state.json` and attempts to revert changes on exit, crash recovery, or `--verify-restore`.

---

## Downloads & CLI (Use at Your Own Risk)

Releases remain available on the **[Releases Page](https://github.com/getsentrix/RBLX-Network-Tuner/releases/latest)**:

| File | Type | Notes |
| :--- | :--- | :--- |
| `RobloxNetworkTunerSetup.exe` | Installer | Creates shortcuts and uninstaller; more likely to trigger AV heuristics. |
| `RobloxNetworkTuner.exe` | Portable | Standalone binary; runs directly as Administrator. |

```cmd
winget install getsentrix.RobloxNetworkTuner
```

```cmd
# Dashboard & Diagnostics
RobloxNetworkTuner.exe
RobloxNetworkTuner.exe --status
RobloxNetworkTuner.exe --bufferbloat
RobloxNetworkTuner.exe --benchmark
RobloxNetworkTuner.exe --check-update
RobloxNetworkTuner.exe --update
RobloxNetworkTuner.exe --verify-restore
RobloxNetworkTuner.exe --restore
RobloxNetworkTuner.exe --help

# Silent Setup Options
RobloxNetworkTunerSetup.exe -s
RobloxNetworkTunerSetup.exe -u
```

---

## How It Was Used

1. Run **Roblox Network Tuner** as Administrator.
2. Wait for the active adapter status.
3. Join a Roblox experience to attach to the session.
4. Close Roblox or click **[Reset & Exit]** (or **[Minimize to Tray]**) to attempt restoration.

---

## Antivirus False Positives

Unsigned builds and self-extracting installers (`RobloxNetworkTuner.pkg`) can trigger heuristic flags such as McAfee `Ti!62A3A5E62541`. The C# source is in this repository for inspection; if needed, the portable `.exe` avoids installer extraction.

---

<details>
<summary><b>🔧 Technical Reference (Modified Parameters)</b></summary>

- **Winsock AFD (`HKLM\SYSTEM\CurrentControlSet\Services\AFD\Parameters`):** `FastSendDatagramThreshold=1500`, `FastCopyReceiveThreshold=1500`, `DoNotDisableReceiveBuffering=1`, `DoNotDisableSendBuffering=1`, `NonBlockingSendLimits=16`
- **Kernel Timers:** `ntdll.dll!NtSetTimerResolution(5000, true)`, `winmm.dll!timeBeginPeriod(1)`, `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\kernel\GlobalTimerResolutionRequests=1`
- **Process / Power:** `HIGH_PRIORITY_CLASS`, `IoPriorityHigh`, disables `PROCESS_POWER_THROTTLING_EXECUTION_SPEED`
- **TCP/IP (Active GUID):** `TcpAckFrequency=1`, `TCPNoDelay=1`, `TcpDelAckTicks=0`
- **QoS:** DSCP 46 policy targeting `RobloxPlayerBeta.exe` (auto-reverts on severe loss/latency regressions)
- **Adapter Power:** Toggles `*EEE` / Green Ethernet
- **MMCSS (`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile`):** `NetworkThrottlingIndex=0xFFFFFFFF`, `SystemResponsiveness=0`

State tracking is stored in `tuner_state.json`.
</details>

---

## Building from Source

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build_installer.ps1 -SkipSigning
```

Outputs in `release\`: `RobloxNetworkTuner.exe`, `RobloxNetworkTunerSetup.exe`, and `SHA256SUMS.txt`.
