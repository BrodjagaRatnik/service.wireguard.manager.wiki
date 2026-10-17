## 🚀 Features

*   **Multi-Provider Architecture**: Native, integrated routing support across NordVPN, Private Internet Access (PIA), Mullvad, and Custom manual profile frameworks.
*   **Dynamic PIA WireGuard Handshake**: Features an authenticated API endpoint handshake layer that automatically registers keys and parses split PGP signature tokens live.
*   **Native WireGuard Integration**: Interfaces directly with LibreELEC's network stack via `connmanctl` for maximum speed and minimal routing overhead.
*   **Automated Upstream ConnMan FD Leak Mitigation**: Automatically deploys a system-level optimization on initialization (disabling `EnableOnlineCheck` and applying the `--nodnsproxy` flag via a systemd drop-in override) to flatline upstream file descriptor memory leaks without user intervention.
*   **Zero-Leak Killswitch**: Kernel-level firewall enforcement via `connmanctl` blocks all WAN traffic instantly if the VPN tunnel drops.
*   **LAN Whitelisting**: Maintains local network accessibility (SSH, Samba, local Kodi remotes) even when the killswitch is active.
*   **Lazy-Loaded, Architecture-Agnostic Engine**: Pure Python core imports modules only when needed. Operates with a near-zero idle RAM footprint, running flawlessly on everything from legacy **Raspberry Pi 2 / 3b** hardware to modern **Raspberry Pi 4 / 5** and **x86 HTPC** systems.
*   **Full Raspberry Pi Ecosystem Optimization**: Features hardware-adaptive timing matrices that automatically scale latency profiles from legacy **Raspberry Pi 2 / 3b** hardware up to high-performance **Raspberry Pi 4 / 5** environments to minimize VPN switching overhead and recovery delays.
*   **Universal Latency Ranking**: A shared ICMP-first endpoint probe measures real-world response times for every server candidate across NordVPN, PIA and Mullvad. The fastest measured endpoint is always placed at failover index zero, so the optimal node is tried first — automatically.
*   **Provider-Aware Probe Strategy**: WireGuard-only endpoints (NordVPN, Mullvad) are measured via ICMP echo for true UDP-path latency, while TLS-style endpoints (PIA port 443) use TCP handshake timing. Unreachable servers rank lowest instead of being dropped — zero data loss on degraded regions.
*   **Infrastructure Pre-Flight Check**: Before routing is established, a generic diagnostic validates the default gateway, physical interface, kernel MTU and system nameservers. Purely informational: updates and connections proceed gracefully even on degraded networks.
*   **Dynamic Country-Based Profile Matching**: Slot mappings match stored profile names to regenerated configs by country — "NordVPN Germany Hamburg 1501" resolves to the current fastest German endpoint without user intervention or hardcoded country tables. New countries are adopted automatically on every config update.
*   **Kernel-Adaptive MTU Selection**: WireGuard MTU is derived at runtime from the physical interface's kernel-reported MTU, eliminating fragmentation-related throughput penalties on mixed Ethernet/Wi-Fi setups.
*   **Live API Country Selector**: Replaced manual configuration ID inputs with a live, provider-driven multi-select context menu interface.
*   **Space-Safe Service Matching**: Space-to-underscore string normalization ensures 100% accurate tracking searches against complex ConnMan network names.
*   **Automated Credential Ingest**: Separate, validated import loops read plaintext `.txt` or `.key` data files, execute instant Base64 encryption processing, and run auto-updates.
*   **Asynchronous State Shield**: Centralized tracking flags inside `userdata/addon_data/` prevent racing conditions and separate automated video plugin mapping sessions from manual menu overrides...
*   **Smart Auto-Mappings**: Dynamically switches VPN locations based on the specific Kodi add-on or folder currently being browsed.
*   **1Hz Physical Watchdog**: A standalone `systemd` service monitors hardware carrier status every second for near-instant detection of cable pulls or link loss.
*   **Auto-Healing Failover**: Detects physical interface changes (Ethernet ⇆ Wi-Fi) and automatically resets retry budgets to ensure seamless recovery.
*   **Stabilized Watchdog Settle**: Fine-tuned delay metrics stop infinite connection loops during profile switches by allowing the interface routing table to normalize.
*   **Silent Transition Engine**: Seamless background profile switching handles link changes quietly to prevent stream stuttering or player window failures.
*   **Aggressive Stream Recovery**: Automatically kills "frozen" video players during network blackouts to prevent UI hangs and provide immediate error feedback.
*   **Intelligent Throttling**: Implements a "Safety Fuse" logic that stands down after 10 failed reconnection attempts to preserve system resources and API provider query limits.
*   **High-Visibility Alerts**: Enhanced Kodi notifications featuring art assets, ARGB color formatting, custom audio cues (`networkerror.wav`), and persistent on-screen menu saving reminders.
*   **IPv6 Leak Protection**: Kernel-level hardening and dynamic DNS management prevent data leaks during VPN transitions.
*   **Remote Optimized**: Automatically maps **F11** and the **Blue button** on CEC-enabled TV remotes to trigger the VPN menu instantly from anywhere inside Kodi.

## Performance Validation (v1.5.6)

*   101 Mullvad relays ranked in under 3 seconds (average ~27ms per probe, ICMP-first strategy).
*   NordVPN: 25 configs across 5 countries generated with live latency ranking in a single update cycle.
*   Failover chain traverses candidates strictly fastest-to-slowest per ranking order.

## System Compatibility

| Hardware Platform | LibreELEC Version | Status | Notes |
| :--- | :--- | :--- | :--- |
| **Raspberry Pi 4 / 5** | 11.x, 12.x, 13+ | **Fully Supported** | Optimal performance, near-instant tunnel handshakes, latency-ranked failover validated. |
| **Raspberry Pi 2 / 3b** | 11.x, 12.x | **Fully Supported** | Highly efficient; verified leak-free on constrained RAM. |
| **Generic x86_64 HTPC** | 11.x, 12.x, 13+ | **Fully Supported** | Works natively with all standard Intel/AMD-based builds. |
| **ARM Boxes (Odroid/Orange Pi)** | 11.x, 12.x, 13+ | **Fully Supported** | Compatible with any LibreELEC image utilizing ConnMan. |

## Requirements

* **OS**: LibreELEC 11.0 or higher (built-in WireGuard kernel module support required).
* **Network**: Active network connection managed via default LibreELEC networking (`connman`).