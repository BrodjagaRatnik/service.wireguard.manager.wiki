### Watchdog Status: "Initializing"
The service is waiting for an IP address from your router. It will switch to **"Active"** automatically once the network is ready.

### F11 Key Not Working
* **Restart**: Ensure a full reboot has occurred since setup.
* **Check File**: Verify the keymap exists at:
  `/storage/.kodi/userdata/keymaps/wireguard_manager_key.xml`

### Manual OS Cleanup (SSH)
If you uninstalled without a Factory Reset, run these via SSH:

```bash
# Stop and remove Watchdog service
systemctl stop vpn-watchdog.service
systemctl disable vpn-watchdog.service
rm /storage/.config/system.d/vpn-watchdog.service

# Remove ConnMan network priority config (New)
rm /storage/.config/connman_main.conf
systemctl restart connman

# Remove keymaps and WireGuard configs
rm /storage/.kodi/userdata/keymaps/wireguard_manager_key.xml
rm /storage/.config/wireguard/nord_*.config
rm /storage/.config/wireguard/template.config

# Refresh system services
systemctl daemon-reload

```