# Shortcuts & Logs

### Keyboard Shortcuts
* **F11**: Opens the VPN Manager menu.

### 🖥 Monitoring Logs (SSH)
Since LibreELEC uses BusyBox, use `awk` to filter for addon-specific entries in real-time:
```bash
tail -f /storage/.kodi/temp/kodi.log | awk '/service.wireguard.manager/ {print; fflush()}'
```

## Watchdog Service Logs
To check the status of the background system service (useful for testing cable pulls):
```bash
journalctl -u vpn-watchdog.service -f
```
