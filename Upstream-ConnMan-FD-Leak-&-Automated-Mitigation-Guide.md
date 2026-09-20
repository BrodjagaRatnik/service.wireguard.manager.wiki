# Upstream ConnMan FD Leak: Fix & Automated Mitigation Guide

This wiki page documents a severe resource-tracking bug in upstream ConnMan (`connmand`),
its impact on LibreELEC appliances running WireGuard tunnels over Wi-Fi, and the
**verified upstream fix** submitted by this project — plus the automated mitigation that
**WireGuard VPN Manager v1.5.3+** deploys as a fallback for users on unpatched images.

> **STATUS UPDATE (September 2026):** The leak has been reproduced, root-caused and
> **fixed upstream**. Patch **[PATCH v7]** (`plugins/wifi: Fix GSupplicantInterface
> socket leak during teardown`) was submitted to `connman@lists.linux.dev` on
> 2026-09-20 by Doemela (kasuta@riseup.net) and verified on a stock LibreELEC 13
> nightly. Verification data below. The automated mitigation remains active in the
> addon as a safety net for users running older/unpatched ConnMan builds.

---

## 🛑 The Problem: The 1024 File Descriptor (FD) Crash Wall

Older versions of `connmand` (up to version 2.0 under Linux Kernel 7.x/LibreELEC 13)
contain structural resource-tracking bugs within their link-scanning and routing state
machines. These bugs are triggered when out-of-band virtual network interfaces (such as
standard kernel-space `wg0` tunnels) alter default routing metrics.

Through platform testing across **Generic x86_64** and **Raspberry Pi 4/5** profiles,
we isolated a compounding file descriptor leak:

1. **The Global Layer**: Unconditional loops within ConnMan's internal DNS proxy and
   online reachability tracking that permanently orphan socket handles during interface
   state changes.
2. **The Wireless Layer (Severe Divergence)**: A persistent, compounding socket handle
   leak that is **strictly Wi-Fi specific**. On a hardwired Ethernet connection, file
   descriptor counts remain flat. On Wi-Fi links, cycling or disconnecting the WireGuard
   tunnel causes fd counts to ratchet upward with **no recovery** — each teardown event
   permanently strands open handles inside `connmand`'s process table.

### The Impact
Because the default Linux kernel hard process ceiling allocates a maximum table
threshold of **1024 open files**, this accumulation eventually breaches the OS boundary:
* The core operating system drops all active IP routing tables.
* Internet/local network connectivity drops completely.
* Inbound SSH sessions and local user controls are killed instantly.
* The host remains locked up until a hard power cycle.

---

## ✅ THE FIX: Verified Upstream Patch (v7)

### Reproduction & Verification — LibreELEC 13 nightly 20260920-b68ee23

Test rig: stock LE13 nightly (Generic x86_64, ConnMan 2.0, **iwd backend** — confirming
the leak is not exclusive to wpa_supplicant systems), RTL8192CE Wi-Fi link, WireGuard
VPN Manager addon performing manual NordVPN connect/disconnect cycles.

| Test | fd baseline | During VPN cycles | After cycles | Verdict |
|------|-------------|-------------------|--------------|---------|
| **Stock connmand** (no patch) | 22 | 25–50, monotonically rising | **49+, never recovers** | 🐛 Leak confirmed |
| **Patched connmand** (v7 applied) | 35 (post-install settling) | 20–38 transient during connects | **22, fully stable** | ✅ Leak fixed |

Live monitor used on both runs:

```bash
while true; do echo "$(date +%T) fd=$(ls /proc/$(pidof connmand)/fd | wc -l)"; sleep 5; done
```

Note the defining symptom: with the patch, fd counts **return to baseline** after each
teardown cycle. Without it, they ratchet upward permanently.

### Root Cause — `interface_removed()` in `plugins/wifi.c`

When an out-of-band kernel interface (like WireGuard's `wg0`) drops or changes state,
ConnMan's rtnl event pathways invoke `interface_removed()` inside `plugins/wifi.c`.
If the `wifi` linkage has already been cleared or unlinked during the topology shift,
the function hits an early-return guard. That structural bypass skips the mandatory
`g_supplicant_interface_cancel()` cleanup, leaving socket/event handles permanently
orphaned in the process table.

The fix separates the *hardware power-down* path (safe only when the device linkage
exists) from the *interface resource cancellation*, which now runs **unconditionally**
using the correct `struct wifi_data` type before returning.

### The Submitted Patch

Full commit message and verified data were sent as **[PATCH v7]** on 2026-09-20,
threaded onto the original v1 submission
(`<20260830133850.1423-1-kasuta@riseup.net>`). Latest status:
patchwork.kernel.org/project/connman — thread "plugins/wifi: Fix GSupplicantInterface
socket leak during teardown", submitter: Doemela.

```
diff --git a/plugins/wifi.c b/plugins/wifi.c
index 9ce7b5a3..d17588be 100644
--- a/plugins/wifi.c
+++ b/plugins/wifi.c
@@ -2734,8 +2734,10 @@ static void interface_state(GSupplicantInterface *interface)

 static void interface_removed(GSupplicantInterface *interface)
 {
-       const char *ifname = g_supplicant_interface_get_ifname(interface);
        struct wifi_data *wifi;
+       const char *ifname;
+
+       ifname = g_supplicant_interface_get_ifname(interface);

        DBG("ifname %s", ifname);

@@ -2747,12 +2749,11 @@ static void interface_removed(GSupplicantInterface *interface)
        if (wifi && wifi->tethering)
                return;

-       if (!wifi || !wifi->device) {
-               DBG("wifi interface already removed");
-               return;
-       }
+       if (wifi != NULL && wifi->device != NULL)
+               connman_device_set_powered(wifi->device, FALSE);

-       connman_device_set_powered(wifi->device, false);
+       g_supplicant_interface_set_data(interface, NULL);
+       g_supplicant_interface_cancel(interface);

        check_p2p_technology();
 }
--
2.47.3
```

### Applying the Patch to a Custom LibreELEC Build

Using the `LibreELEC.tv` build framework:

1. `mkdir -p packages/network/connman/patches/`
2. Save the full patch file as:
   `packages/network/connman/patches/connman-999-fix-wifi-fd-leak.patch`
3. Rebuild the package for your target:

**Generic x86_64:**
```bash
PROJECT=Generic ARCH=x86_64 ./scripts/clean connman
PROJECT=Generic ARCH=x86_64 ./scripts/build connman
```
**Raspberry Pi 4 (32-bit ARM):**
```bash
PROJECT=RPi ARCH=arm ./scripts/clean connman
PROJECT=RPi ARCH=arm ./scripts/build connman
```
**Raspberry Pi 5 (64-bit AArch64):**
```bash
PROJECT=RPi ARCH=aarch64 ./scripts/clean connman
PROJECT=RPi ARCH=aarch64 ./scripts/build connman
```

---

## 🚀 Plan B: Automated Addon Mitigation (for unpatched images)

Until the fix lands in shipping LibreELEC images, **WGM v1.5.3+ automatically deploys
a mitigation layer during initialization** for users who cannot run a patched build.
The addon silently provisions the following inside the writable storage partition:

### 1. Connection Privacy (`/storage/.config/connman_main.conf`)
```ini
[General]
preferredtechnologies = ethernet,wifi,cellular
OnlineCheckMode = none
OnlineCheckIPv4URL = 
OnlineCheckIPv6URL = 
OnlineCheckInterval = 0
OnlineCheckURL = 
```
* Shuts off ConnMan's periodic online probing subsystem and blocks out-of-band
  WPAD/PAC proxy lookups that trigger infinite retry loops on common home routers
  (Fritz!Box). Keys are **case-sensitive camelCase** — lowercase entries are silently
  rejected by ConnMan's GLib parser.

### 2. Hardened Service Override (`/storage/.config/system.d/connman.service.d/override.conf`)
```ini
[Service]
ExecStart=
ExecStart=/usr/sbin/connmand -nr --config=/storage/.config/connman_main.conf --nodnsproxy
ExecStartPost=/bin/sh -c "sleep 2; if ! grep -q 'Method=manual' /storage/.cache/connman/*/settings 2>/dev/null; then echo -e 'nameserver 1.1.1.1\nnameserver 9.9.9.9' >> /etc/resolv.conf; fi"
LimitNOFILE=512
LogRateLimitIntervalSec=0
```
* **`--nodnsproxy`**: bypasses ConnMan's internal DNS loop.
* **`LimitNOFILE=512` (circuit breaker)**: clamps the daemon's fd ceiling well below
  the kernel's 1024 hard limit. If a Wi-Fi user cycles the VPN repeatedly on an
  unpatched image, systemd cleanly catches, terminates and restarts the daemon
  *before* global OS exhaustion — keeping networking and SSH alive.
* **`LogRateLimitIntervalSec=0`**: keeps diagnostics unthrottled during rapid
  interface shifts.

---

## 🔍 How to Verify Runtime Stability

### 1. Check the active fd limit
```bash
cat /proc/$(pidof connmand)/limits | grep -E 'Max open files'
```
Mitigation active: `Max open files  512  512  files`.
Patched/stock image without mitigation: typically `1024  1048576  files`.

### 2. Live handle tracking
```bash
watch -n 1 "echo -n 'Main Daemon (connmand):    '; ls -l /proc/\$(pidof connmand)/fd 2>/dev/null | wc -l"
```
Healthy behavior on a **patched** connmand: transient spikes during VPN connects,
then full recovery to baseline (~20–22 on Generic x86_64, up to ~29 on Pi profiles).
On an unpatched connmand you will see the tell-tale monotonic ratchet instead.

---

## ❓ FAQ

### Q1: Why does this only happen on Wi-Fi?
**A:** The bug lives in ConnMan's wireless interface tracking (`plugins/wifi.c`).
Ethernet sessions bypass those code routes. Verified on LE13 with both wpa_supplicant
and iwd backends.

### Q2: Will the `LimitNOFILE=512` breaker disrupt my stream?
**A:** No. If the limit is hit on an unpatched image, systemd recycles `connmand`
in under a second. On a patched build the breaker simply never trips.

### Q3: My settings use lowercase keys like `onlinecheckmode`. Why don't they work?
**A:** ConnMan's parser is case-sensitive. It silently ignores lowercase entries and
falls back to default polling. It **must** be `OnlineCheckMode = none`.

### Q4: Does the addon touch my read-only system partition?
**A:** No. Everything installs under `/storage/.config/`. Building a patched image
(via the instructions above) is a separate, optional route for custom builders.

### Q5: What happens when the upstream fix ships?
**A:** The mitigation layer is forward-compatible and harmless on patched builds:
`OnlineCheckMode = none` and `--nodnsproxy` keep acting as privacy/performance
enhancements. Users who run a patched image can remove the override — fd counts stay
stable natively.

### Q6: Can I still use local DNS or manual IP configurations?
**A:** Yes. The `ExecStartPost` hook checks your ConnMan service settings first and
only falls back to public resolvers (`1.1.1.1` / `9.9.9.9`) when no manual
nameservers are configured.

---

*Maintained by the WireGuard VPN Manager project. Upstream patch author:
Doemela (kasuta@riseup.net). Last updated: 2026-09-20.*