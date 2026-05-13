# Live Terminal Diagnostics (`wgm-stats.sh`)
For power users and developers, the WireGuard Manager includes a high-performance terminal dashboard (`wgm-stats.sh`). This script provides zero-overhead, real-time tracking of network throughput, active ISP geolocation routing, and synchronized log auditing directly inside an SSH terminal session.

---

## 💾 1. Installation & Setup

To deploy the diagnostics dashboard permanently onto your LibreELEC filesystem, run these commands inside your SSH terminal shell:

```bash
# 1. Create a dedicated scripts directory
mkdir -p /storage/.config/scripts

# 2. Copy the utility from the addon repository installation path
cp /storage/.kodi/addons/service.wireguard.manager/resources/data/wgm-stats.sh.txt /storage/.config/scripts/wgm-stats.sh

# 3. Elevate execution privileges
chmod +x /storage/.config/scripts/wgm-stats.sh
```

### 🚀 How to Launch:
Execute this command at any time to initialize the live dashboard display loop:
```bash
bash /storage/.config/scripts/wgm-stats.sh
```
*   **To Stop**: Press **`[Ctrl+C]`** on your keyboard to terminate the diagnostics interface loop and return cleanly to the bash prompt.

---

## 📊 2. Dashboard Sections Explained

### 🟦 Header & Version Metadata
Displays operating system runtime data blocks extracted dynamically from `os-release` and binary environment flags:
*   **LibreELEC OS Release Version**
*   **Kodi Binary Version**

### 🟩 VPN Network Telemetry Engine
When an interface tunnel link turns active (`CONNECTED`), the console triggers an background loop every 30 cycles to fetch external routing details via an integrated API hook:
*   **VPN Status**: Shows the live virtual interface adapter identity (e.g., `wg0`).
*   **Real-time Throughput**: Displays active bandwidth metrics mapped as continuous `↓ Mbps` (Download) and `↑ Mbps` (Upload) network streams.
*   **Total Session Volume**: Accumulates and prints the total data bytes consumed across the current tunnel lifespan in `GiB` formats.
*   **VPN Geolocation Block**: Displays the mapped network target details: **Active Country** ➔ **Hosting ISP/Network Node** ➔ **Handshake Server Endpoint Endpoint IP**.

> If the link is severed or dropped, the telemetric console updates to show a high-visibility `DISCONNECTED` warning alert and freezes data collection counters to save hardware system resources.

### 🟨 Intelligent System Journal Auditing
The dashboard interacts with `journalctl` to dynamically filter system messages into three adaptive context views:
1.  **Watchdog Active View**: If your background hardware watchdog daemon service (`vpn-watchdog.service`) is running cleanly, the console displays its core system state.
2.  **System Error Interceptor**: If the watchdog service is offline but the OS kernel throws critical flags (LogLevels 0 through 3), the interface changes to show a high-visibility `!! ERRORS DETECTED !!` alert and details the problem.
3.  **Clean State Fallback**: If no critical errors or watchdog faults are found within a 5-minute (300-second) window, the interface returns to a standard summary showing recent system activity rows.

### 🟪 WireGuard Manager Addon Logs
The console tracks your active Kodi log file (`/storage/.kodi/temp/kodi.log`), isolates statements with the `service.wireguard.manager` tag identifier, and splits output states dynamically:
*   **Alert Matrix Interceptor**: If structural strings containing `error` or `warning` occur within a rolling 5-minute window, the script prints a high-visibility warning tracking list.
*   **Activity Monitor Tracker**: If everything is stable, it prints a clean trace list of the latest 8 system commands.

---

## 🧹 3. Custom Error Filtering (Optional Configuration)

If specific system actions or repeating warnings fill up your screen, you can mute them by adding their keywords directly into the script filter strings. 

Open `/storage/.config/scripts/wgm-stats.sh` and add your keywords into the dedicated ignore match strings on lines 47 and 60:
*   `IGNORE_SYS="your_system_errors_to_mute"`
*   `IGNORE_WG="your_addon_warnings_to_mute"`
