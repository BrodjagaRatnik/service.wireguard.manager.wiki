# Shortcuts & Logs

### Keyboard Shortcuts
* **F11**: Opens the VPN Manager menu.
* **Requirement**: You **must restart** your device after the first installation to activate this mapping.

### Monitoring Logs (SSH)
Since LibreELEC uses BusyBox, use `awk` to filter for addon-specific entries in real-time:

```bash
tail -f /storage/.kodi/temp/kodi.log | awk '/service.wireguard.manager/ {print; fflush()}'
```