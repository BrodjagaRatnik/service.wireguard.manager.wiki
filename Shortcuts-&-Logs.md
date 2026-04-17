# Shortcuts & Logs

### Keyboard Shortcuts
* **F11**: Opens the VPN Manager menu.
* **Requirement**: You **must restart** your device after the first installation to activate this mapping.

### 🖥 Monitoring Logs (SSH)
Since LibreELEC uses BusyBox, use `awk` to filter for addon-specific entries in real-time:
```bash
tail -f /storage/.kodi/temp/kodi.log | awk '/service.wireguard.manager/ {print; fflush()}'
```
To monitor the VPN life-cycle and UI performance in real-time (With logging on DEBUG):
```bash
tail -f /storage/.kodi/temp/kodi.log | grep -iE "WAIT_START|WAIT_END|PURPOSE"
```

## Watchdog Service Logs
To check the status of the background system service (useful for testing cable pulls):
```bash
journalctl -u vpn-watchdog.service -f
```
