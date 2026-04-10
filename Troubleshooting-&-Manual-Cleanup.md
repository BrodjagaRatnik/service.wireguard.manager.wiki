Solutions for common issues and manual removal if the "Factory Reset" was missed.

```markdown
# Troubleshooting

### Watchdog Status: "Initializing"
The service is waiting for an IP address from your router. It will switch to **"Active"** automatically once the network is ready.

### F11 Key Not Working
* **Restart**: Ensure a full reboot has occurred since setup.
* **Check File**: Verify the keymap exists at:
  `/storage/.kodi/userdata/keymaps/wireguard_manager_key.xml`

### Manual OS Cleanup (SSH)
If you uninstalled without a Factory Reset, run these via SSH:

```bash
systemctl stop vpn-watchdog.service
systemctl disable vpn-watchdog.service
rm /storage/.config/system.d/vpn-watchdog.service
rm /storage/.kodi/userdata/keymaps/wireguard_manager_key.xml
rm /storage/.config/wireguard/nord_*.config
systemctl daemon-reload
```