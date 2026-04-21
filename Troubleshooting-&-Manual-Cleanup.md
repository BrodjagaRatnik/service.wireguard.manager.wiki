# ❓ Troubleshooting & Manual Cleanup

### VPN Disconnects on Stop
Ensure **Manual Session** mode is active (this is automatically set when connecting via the VPN Menu). Note that Smart Auto-Mappings (Triggers) will override a manual session if a specific addon mapping is matched.

### Watchdog not starting
Run `systemctl status vpn-watchdog.service` via SSH to check for errors. The service is standalone and does not require Kodi to be running. If it shows "failed", check the logs using `journalctl`.

### DNS Leaks
The addon forces a hardened `resolv.conf`. If you lose internet connectivity after a system crash, the addon will automatically restore defaults upon the next successful startup.

### Watchdog Status: "Initializing"
This status means the service is waiting for a valid IP address from your router. It will switch to **"Active"** automatically once the physical network interface is ready.

### F11 Key Not Working
* **Restart**: Ensure a full reboot has occurred since the initial setup.
* **Check File**: Verify the keymap exists at: `/storage/.kodi/userdata/keymaps/wireguard_manager_key.xml`

---

## 🛠️ Manual Commands (SSH)

If you need to manage the service or troubleshoot via terminal, use these commands:

### Service Management

**Check the status of the background watchdog**
```bash
systemctl status vpn-watchdog.service
```
Restart the watchdog:
```bash
systemctl restart vpn-watchdog.service
```
Monitor watchdog logs in real-time:
```bash
journalctl -u vpn-watchdog.service -f
```

---

## 🧹 Manual OS Cleanup (SSH)

If you uninstalled the addon without performing a Factory Reset from the settings menu, run these commands via SSH to completely clean your system:
```bash
# 1. Stop and remove Watchdog service
systemctl stop vpn-watchdog.service
systemctl disable vpn-watchdog.service
rm /storage/.config/system.d/vpn-watchdog.service

# 2. Remove ConnMan network priority config (New)
rm /storage/.config/connman_main.conf
systemctl restart connman

# 3. Remove keymaps and WireGuard configs
rm /storage/.kodi/userdata/keymaps/wireguard_manager_key.xml
rm /storage/.config/wireguard/nord_*.config
rm /storage/.config/wireguard/template.config

# 4. Refresh system services
systemctl daemon-reload
```
---
<img src="https://github.com/BrodjagaRatnik/service.wireguard.manager/blob/main/resources/media/screenshot00001.jpg" alt="screenshot00001.jpg" width="800">
