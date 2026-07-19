# 📖 WireGuard Manager: Settings Guide

This guide explains what each setting in the interface does and how it affects your VPN connection.

---

## 🛠 1. General Settings

This section handles the basic setup, disclaimers, and your chosen VPN provider.

*   **Short Warning:** Opens a window showing the setup disclaimers, usage terms, and project rules.
*   **Disconnect VPN on Kodi Restart:** 
    *   **ON:** Clears and closes all active VPN connections when Kodi starts up for a fresh connection path.
    *   **OFF:** Leaves active connections running untouched.
*   **Choice VPN Provider:** Choose your VPN engine here: **None**, **NordVPN**, **Private Internet Access (PIA)**, or **Custom**.

### 🔑 Provider Details
Depending on your provider, different options will appear:

*   **NordVPN Mode:**
    *   **Import Token from File:** Lets you select a `.txt` or `.key` file from your device containing your Nord Token.
    *   **Nord Token:** A text field where you can view or paste your active NordVPN token.
*   **Private Internet Access (PIA) Mode:**
    *   **Import Credentials:** Lets you choose a `.txt` file containing your login details (Username on line 1, Password on line 2).
    *   **PIA Username / PIA Password:** Fields to view or enter your PIA account details. Your password stays safely hidden behind asterisks.
*   **Custom Mode:**
    *   **Import Custom Config:** Opens a local file browser to let you import your own standalone `.config` connection profiles directly.

---

## ⏳ 2. Provider Specific Settings

These settings control how your connection maps stay updated and how long connections last.

*   **Update Interval (Hours):** Sets how often (between 1 and 168 hours) the app should download fresh, updated server lists from NordVPN or PIA.
*   **Check Tunnel:** When turned on, the app regularly checks if your active VPN link is still working and healthy.
*   **Enable VPN Killswitch** 🔒 Advanced Security: Zero-Leak Killswitch a robust, **kernel-level network Killswitch**. If your WireGuard tunnel unexpectedly drops, fails to handshake, or gets disconnected by the provider, all public outbound traffic is instantly blocked at the firewall level to prevent unencrypted data leaks.
    1. **Zero-Leak Design**: Uses `iptables` hooks injected directly at position 1 of the Linux `OUTPUT` kernel chain. This guarantees packets are evaluated before leaving your Raspberry Pi or x86 device.
    2. **Smart LAN Bypass**: Automatically reads your active `connmanctl` state at connection runtime to whitelist your exact home network segment (e.g., `192.168.1.0/24`). Your local storage (Samba, NFS), SSH sessions, and Kodi remote apps **will never drop connectivity**.
    3. **Zero Configuration**: Fully dynamic. You do not need to hardcode IP subnets or server endpoints. The addon extracts the exact target endpoint from the active connection profile on the fly.
    4. **IPv6 Protected**: Fully compatible with existing IPv6 leak mitigation strategies.
When you manually select *Disconnect* inside the addon menu, the manager executes an atomic flush and completely deletes the custom sub-chain, instantly restoring your standard LibreELEC network parameters safely.
*   **Home Timeout Delay (Seconds):** Automatically disconnects your active automated VPN mapping link when your system stays idle on the Kodi home screen for a set amount of time (between 3 and 30 seconds). This prevents using up unnecessary internet bandwidth in the background.

---

## ⚙️ 3. VPN Management

This section handles selecting locations and managing server files.

### 🌐 Location Pickers
*   **Choose Countries:** Opens a menu to let you select which country servers you want to use.
*   **Selected Countries (NordVPN):** Shows your chosen NordVPN country codes. You can use the helper buttons below it (**View Europe Codes**, **View Americas Codes**, and **View MEA Codes**) to open tables with the correct location numbers.
*   **Selected Countries (PIA):** Shows your chosen lowercase PIA location names (like `uk` or `uk_manchester`).

### 🛠 System Operations
*   **Update/Regenerate Configs:** Builds and writes fresh profile configuration blocks onto your device storage based on your settings.
*   **Clear All Configs:** Deletes all generated provider server files from your device storage instantly.

---

## 🗺 4. VPN Mapping (The Priority System)

This automated tool pairs specific VPN locations directly to individual Kodi video add-ons.

### How to use Mapping:
1. Click on **▐ Step 1 ▐ Assign VPN Profiles**.
2. A wizard will guide you to pair your chosen add-on app to a specific server location.
3. The app fills **Slots 1 through 8** for you automatically. You cannot type into these slots manually to prevent errors.

### Connection Behavior:
*   **Manual Override:** If you connect to a VPN manually from the main menu, it stays on forever. Going back to the Home screen will **NOT** disconnect you.
*   **Automated Triggers:** If a VPN connects because you started a mapped add-on app, it is temporary. It will automatically and silently close **5 seconds** after you return to the Home screen.

⚠️ **Important Tip for UK Streaming:** 
> When configuring automated app maps for the United Kingdom slot, wait a second until the VPN is fully connected before starting your stream. This prevents apps like the BBC from blocking your handshake.

---

## 🧹 5. Maintenance

Advanced tools to help you troubleshoot, fix issues, and restart services.

*   **Check Service Status:** Checks the system to see if the background VPN monitoring loop and timers are active.
*   **Restart Service:** Restarts the background listener engine if your automatic connection switching ever freezes up.
*   **Force Reinstall:** Overwrites and repairs broken system settings, background services, and remote control buttons.
*   **DNS Leak Test:** Runs a quick network test to check that your internet company cannot see what you are doing and that your data is fully secure inside the WireGuard link.
*   **Clear VPN Profiles:** Closes the active network connection, purges saved profile data from device storage without wiping menu choices, and atomically clears the firewall killswitch to prevent network isolation.
*   **Factory Reset:** Complete reset. Erases all tokens, database settings, and logs.
    *   *Note:* You must uninstall the add-on immediately after clicking this. This forces Kodi to empty its memory cache, otherwise your old settings will return when you reboot! Read the warning on your screen carefully.

---

## ⚖️ 6. Legal

*   **Terms Of Service:** Shows the legal usage rules and terms. This is an open-source project and is not officially connected to NordVPN or PIA.
*   **Legal Notice:** Displays the full liability disclaimer regarding tunnel security and data safety.
