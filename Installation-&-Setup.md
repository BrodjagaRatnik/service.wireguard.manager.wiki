# Installation & Setup

### 1. Install the Repository
To receive automatic updates, install our official repository first.
* **Download**: [**Download Doemela Repo ZIP**](https://github.com/BrodjagaRatnik/doemela-kodi-repo/tree/main/zips/repository.doemela).
* **Action**: In Kodi, go to **Add-ons** > **Install from zip file** and select the ZIP.
* **Final Step**: Go to **Install from repository** > **Doemela Repo** > **Program Add-ons** > **WireGuard VPN Manager**.

### 2. Configure NordVPN
1. Open the **Addon Settings**.
2. Enter your **NordVPN Token**.
   * *Tip: You can generate this in your NordVPN dashboard under "Access Tokens".*
3. Run **Update/Regenerate VPN Configs** to sync servers.

### 3. Critical: Uninstallation
⚠️ **IMPORTANT**: Because the background watchdog runs at the OS level (Systemd), Kodi cannot remove it automatically.
* **You must use the "Factory Reset" button** in the addon settings **before** uninstalling to fully remove system files and keymaps.
