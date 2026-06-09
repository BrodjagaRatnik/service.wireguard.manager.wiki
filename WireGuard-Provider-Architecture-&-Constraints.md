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

## 🧭 Why Round-Robin Failed for Dynamic Countries

Attempting to cycle through multiple server IPs within a single region broke the protocol boundaries enforced by the server arrays:

*   **▀■▄ Crypto Key Disconnect:** WireGuard binds generated encryption keys to **one specific IP**. Shifting data paths to a second IP without running a brand-new authentication handshake means that the new target server instantly blackholes the traffic.
*   **▀■▄ Session Guard Lock:** Load balancers temporarily link an active API token to a single cluster node. Rapidly hopping to alternative nodes inside the same region mimics a session hijacking attempt, causing the cluster to reject the tunnel.
*   **▀■▄ Firewall Throttle Trap:** Fast-cycling through a pool of IPs triggers the provider's central anti-DoS security systems. This instantly activates the aggressive 60-second cluster-wide firewall lockout rule (`PIA Throttling: Handshake blocked`).

**CONCLUSION:** Utilizing a **clean, static, single-target architecture** completely bypasses these security walls across all providers.

---

### ⚠️ Known Broken & Degraded Provider Server Nodes (Private Internet Access)

When debugging routing failures or continuous reconnection loops with this manager under LibreELEC, please note that the following Private Internet Access (PIA) geographic servers are confirmed to be currently dead, misconfigured, or non-functional on their infrastructure side. 

The addon successfully compiles profiles, resolves handshakes, and locks local configurations, but these endpoints will output a complete traffic blackout (`HostNotFoundException`) or fail data transfers entirely due to upstream routing breakdowns.

| Server Node Profile Name | API System ID | Infrastructure Failure Symptoms |
| :--- | :--- | :--- |
| **PIA US Las Vegas** | `us_las_vegas` | Handshakes successfully, but drops all inbound/outbound traffic frames. Speedtests freeze permanently at "Testing Ping" due to local endpoint routing blockades. |
| **PIA US Silicon Valley** | `us_silicon_valley` | Returns complete destination deadlocks and socket resolution failures (`HostNotFoundException`). Server nodes are persistently offline or drop authentication routing tables. |
| **PIA Belgium** | `belgium` | Complete dead zone. Fails to pass payload data entirely or persistently rejects active handshake sync configurations. Avoid using for baseline validation. |

---

# The 1337 Chronicles: How PIA’s NextGen Infrastructure Makes You Feel Like a Hax0r (By Breaking Your Network)

Welcome to the official documentation for the **WireGuard AllowedIPs & DNS Bypass Matrix**. This wiki entry is dedicated to the absolute *elite* network engineering occurring on Private Internet Access (PIA) server clusters—most notably on their high-traffic nodes like **US Las Vegas, Silicon Valley, and Belgium**.

If you've ever wanted your cutting-edge LibreELEC device to experience the nostalgic thrill of a complete dial-up era connection blackout, you are in luck. 

---

## The "Leet" Port 1337 Paradox

PIA configures its NextGen WireGuard transport layer exclusively on port **1337** (`hax0r` status implicitly achieved). Sadly, the "elite" status ends precisely at the port definition. 

Behind the scenes, the network architecture regularly practices an aggressive form of digital meditation: **The Asymmetric Black Hole**. 

### How It "Works"
1. Your client performs a flawless cryptographic handshake with a server like Belgium (`158.173.67.186`).
2. ConnMan sees the successful handshake, cheers, activates `wg0`, and tears down your standard internet routing paths.
3. The remote backend firewall node decides that actually routing your public payload packets is against its personal philosophy. 
4. The connection remains proudly **"Connected"** while your effective data throughput drops to exactly **0 bytes per second**. *Pure efficiency.*

---

## The Intergalactic Internal DNS Trap

By default, the 1337 protocol dictates that your device must strictly rely on PIA's internal virtual DNS nodes:
* `10.0.0.243`
* `10.0.0.241`

This is a beautiful trap. These internal `10.x.x.x` addresses are only reachable if the WireGuard tunnel is functioning flawlessly. The moment a regional server cluster undergoes a minor existential crisis, the internal DNS servers vanish into thin air. 

Because your Linux system can no longer translate simple text domains into IP addresses, **your entire network infrastructure suffers a fatal blackout**. Kodi freezes, your streams explode, and local network daemons start throwing catastrophic socket errors.

---

## The WireGuard Manager Intervention

To prevent your system from falling into a permanent routing coma caused by upstream infrastructure choices, **WireGuard Manager** implements an authoritarian override:

```ini
WireGuard.DNS = 10.0.0.243, 10.0.0.241, 1.1.1.1, 9.9.9.9
```

### Why This Rescues Your System
By forcibly injecting public anchors (`1.1.1.1` and `9.9.9.9`) into the ConnMan profile mapping, the manager ensures that your system maintains a lifeline back to reality. 

Even when the elite 1337 server nodes refuse to forward data packets, ConnMan can still resolve hostnames. This keeps your local network stack sane and prevents a total system freeze while you wait for the server-side infrastructure to fix itself.

---

## Summary for Users
If your connection to a specific location suddenly works perfectly and then drops dead 30 minutes later while using standard `0.0.0.0/0` routing: **Do not touch your device.** Your code is not broken. The manager logic is not broken. 

You are simply experiencing a genuine, unfiltered taste of upstream **NextGen Server Balancing**. Flip your manager settings toggle to your chosen fallback option, sigh loudly, and move on with your day.
---
_Marshal Meow, original 1337 expert in Hax0ring, international sucking, so pretty, dirty rotten, much vacant and there's no point in asking, orthodoxies of Anarchism, videogames, and Anonymous criticism, is offended by the lame hipsters on his block._