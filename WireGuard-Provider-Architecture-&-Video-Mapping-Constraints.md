# WireGuard Provider Architecture & Video Mapping Constraints

This page documents the technical and architectural differences between **NordVPN / Custom configurations** and **Private Internet Access (PIA)** regarding ConnMan data layers, network routing, and automated add-on video mapping constraints.

---

## 📡 NordVPN & Custom Configurations: Static and Decoupled

When generating or syncing Custom and NordVPN configuration files, the architecture utilizes a hardcoded, immutable layout.

*   **Fixed Invariants:** The `Host = IP` endpoint is static and remains fixed. Public/private key pairs are generated once and remain completely permanent within the file metadata.
*   **ConnMan Behavior:** The Linux system network manager treats these profiles exactly like standard, rock-solid physical hardware interfaces (such as an Ethernet port link layer). 
*   **Video Mapping Impact:** When the background manager requests an automated location map swap to a Nord/PIA/Custom target, ConnMan pins and provisions the virtual interface (`wg0`) instantly. There is zero processing overhead or remote API validation delays, resulting in flawless automated routing.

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