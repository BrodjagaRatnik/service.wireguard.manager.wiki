# WireGuard Provider Architecture & Video Mapping Constraints

This page documents the technical and architectural differences between **NordVPN / Custom configurations** and **Private Internet Access (PIA)** regarding ConnMan data layers, network routing, and automated add-on video mapping constraints.

---

## 📡 NordVPN & Custom Configurations: Static and Decoupled

When generating or syncing Custom and NordVPN configuration files, the architecture utilizes a hardcoded, immutable layout.

*   **Fixed Invariants:** The `Host = IP` endpoint is static and remains fixed. Public/private key pairs are generated once and remain completely permanent within the file metadata.
*   **ConnMan Behavior:** The Linux system network manager treats these profiles exactly like standard, rock-solid physical hardware interfaces (such as an Ethernet port link layer). 
*   **Video Mapping Impact:** When the background manager requests an automated location map swap to a Nord/Custom target, ConnMan pins and provisions the virtual interface (`wg0`) instantly. There is zero processing overhead or remote API validation delays, resulting in flawless automated routing.

---

## ⚡ Private Internet Access (PIA): Volatile, Shared-Infrastructure API

PIA strictly forbids the use of permanent, static WireGuard configuration file structures. The server architecture demands a live, stateful cryptographic authorization exchange **every single time a connection is initialized**.

### 1. The Shared-Protocol Trap
PIA pools its virtual WireGuard endpoints directly onto the exact same core infrastructure server IP blocks that handle legacy OpenVPN (TCP/UDP) and iKEv2 servers. This layout requires strict port and protocol isolation during the live routing phase.

### 2. The Dynamic Handshake Delay
When a connection request is fired, the add-on cannot simply open a socket to pass traffic. It must execute a sequential network chain:
1. Trigger internal functions to request local server configurations.
2. Query the endpoint to fetch a dynamic 15-minute API token.
3. Parse the dynamic server payload and strip out the RSA cryptographic signature lines.
4. Execute mathematical length boundary adjustments to correct character padding on user passwords.
5. Securely broadcast and register the public key over an active HTTPS web request to the cluster's gateway.
6. Hand control over to ConnMan *only* after the remote gateway authorizes the link.

---

## 🛑 Why Video Mapping Broke for PIA

Attempting to dynamically route media addon links to PIA nodes created a critical background timing race condition under the hood.

```text
[Video Launch Alert] -> [Instant Route Swap Requested]
  ├──> [Nord & Custom Profiles] ──> Links instantly (Static Local Mapping) ──> SUCCESS 🏁
  └──> [PIA Infrastructure] ─────> Executes Live HTTPS Handshake API Loop ─┐
                                    ▲                                      │
                                    │ (Watchdog interrupts mid-handshake)  ▼
                                    └──── [watchdog loop (service.py)] ◄── TIMEOUT 💥
```

*   **The Settle Bottleneck:** Because the live PIA key-registration web handshake takes a few seconds to fully initialize and pass gateway validation checks, it creates an inevitable timing bottleneck.
*   **The Heartbeat Collision:** When a video add-on launches, it demands an instant route swap. While PIA processes the remote web requests, the high-speed 1-second watchdog thread checks the link layer.
*   **The Throttling Trap:** Seeing that `wg0` isn't fully active yet, the watchdog assumes the connection failed, flushes routes, and forcefully spams a secondary connection command right over the top of the active thread. This rapid-fire collision floods the provider's firewalls, instantly triggering aggressive 60-second lockout rules: `PIA Throttling: Handshake blocked`.

---

## 🛠️ Operational Solution

To protect the core codebase and prevent infinite loop crashes, **the automated video mapping framework has been isolated strictly to NordVPN and Custom profiles.** PIA remains highly stable for manual user routing cycles, while static profiles execute map rules at full line speeds with zero background interference.

---

## 🧭 Why Round-Robin Failed for Dynamic Countries

Attempting to cycle through multiple server IPs within a single region broke the protocol boundaries enforced by the server arrays:

*   **▀■▄ Crypto Key Disconnect:** WireGuard binds generated encryption keys to **one specific IP**. Shifting data paths to a second IP without running a brand-new authentication handshake means that the new target server instantly blackholes the traffic.
*   **▀■▄ Session Guard Lock:** Load balancers temporarily link an active API token to a single cluster node. Rapidly hopping to alternative nodes inside the same region mimics a session hijacking attempt, causing the cluster to reject the tunnel.
*   **▀■▄ Firewall Throttle Trap:** Fast-cycling through a pool of IPs triggers the provider's central anti-DoS security systems. This instantly activates the aggressive 60-second cluster-wide firewall lockout rule (`PIA Throttling: Handshake blocked`).

**CONCLUSION:** Utilizing a **clean, static, single-target architecture** completely bypasses these security walls across all providers.

---

## 🇩🇪 Why Dynamic Regions Fail to Route Data

Dynamic, load-balanced auto-regions frequently establish a local connection link but fail to route internet traffic due to two infrastructure conflicts:

*   **▀■▄ Virtual IP Assignment Conflict:** These regions often enforce a static fallback placeholder (**`WireGuard.Address = 10.0.0.1/32`**). When ConnMan mounts this address locally, it conflicts directly with the remote server's internal gateway path. This confuses local routing tables and locks traffic into an infinite loop.
*   **▀■▄ Un-Synchronized Gateway Balancers:** Front-end balancers accept the cryptographic public key handshake and report a valid interface link status. However, they fail to instantly sync the authentication session down to the backend nodes handling live traffic. The local system brings up the `wg0` interface, but the backend server drops data packets, resulting in an instant network timeout.
