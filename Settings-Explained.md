# Wiki: Settings Explained

## 🛠 1. General Settings



| Setting | Type / Provider | Description |
| :--- | :--- | :--- |
| **First Run Handled** | `Internal Flag` | Tracks if the initial post-installation setup wizard has executed. |
| **Short Warning** | `Action Button` | Displays initial setup disclaimers, usage terms, and independent project limitations. |
| **Disconnect VPN on kodi restart** | `Toggle Switch` | **[ON]**: Wipes ALL active (manual or mapped) sessions at startup for a clean network path. **[OFF]**: Leaves active connections intact unmanaged. |
| **Home Timeout Delay (Seconds)** | `Slider` | Automatically disconnects the active "VPN Mapping" tunnel when the system remains idle on the home screen for a customizable duration, preventing unnecessary background bandwidth consumption. |
| **Choice VPN Provider** | `Selection List` | Core engine toggle: **None** (`-1`), **NordVPN** (`0`), **Private Internet Access (PIA)** (`1`), or **Custom** (`99`). |

### 🔑 Provider Credentials & Ingestion Actions
*   **NordVPN Mode (`0`)**: Displays the **Nord Token** text field alongside **Import Token from File** (`import_token` action). Imports `.txt` or `.key` data formats file must have 1 line with **TOKEN**.
*   **Private Internet Access (PIA) Mode (`1`)**: Displays text fields for **PIA Username** and **PIA Password** fields alongside **Import Credentials** (`import_creds` action). Splits user and pass data across separate rows. Imports .txt data formats file must have 2 lines:
1. Username
1. Password
*   **Custom Mode (`99`)**: Activates a local file manager script to import standalone `.config` connection profiles directly.

---

## 🗺 2. VPN Mapping (The Priority System)

This automated tracking engine dynamically pairs active WireGuard endpoints directly to specific Kodi video player add-ons.

### **How to Set Up Mapping:**
1. Navigate to the **VPN Mapping** tab and click **▐ Step 1 ▐ Assign VPN Profiles**.
2. This runs the `list_assets.py` companion wizard to bind your target app to a specific server entry.
3. The interface dynamically populates **Slots 1 through 8** internally. Manual text entry inside slots is completely blocked.

### **The Automation Slots (1 through 8):**
Your settings layout provides 8 independent profile assignment groups:
*   **Slot 1 to 5 (`vpn_1_name` to `vpn_5_name`)**
*   **Slot 6 to 8 (`vpn_6_name` to `vpn_8_name`)**

Each slot displays two locked string values: the **Assigned VPN Name** and the **Trigger Addon ID**. They use a hidden dependency flag (`visible="false"`) to lock the settings window, preventing accidental manual typing.

### **Behavior Profiles:**
*   **Manual Override**: Connections fired directly by the user from the main menu remain active indefinitely. Returning to Home will **NOT** drop the link.
*   **Automated Triggers**: Connections fired because a mapped addon was started are transient. They will execute a **Silent Transition** and automatically teardown **5 seconds** after returning to Home.

⚠️ **CRITICAL INSTRUCTION FOR UK STREAMING:** 
> "If you configure automated app maps for the United Kingdom slot, wait until the VPN is fully connected (wait a second). Doing so will ensure the BBC does not detect and block the active handshake chain."

---

## ⚙️ 3. VPN Management

### 🌐 Location Pickers
*   **NordVPN Selector**: Opens the API multi-select dialog and maps numeric country codes (e.g., `21` for Belgium, `81` for Germany) to the saved array string. Custom menu toggles quickly display regional helper tables: **View Europe Codes**, **View Americas Codes**, and **View MEA Codes**.
*   **PIA Selector**: Bypasses numeric tables to dynamically save lowercase alphanumeric location strings (e.g., `uk`, `uk_manchester`, `uk_southampton`, `uk_2`) generated directly from the live master API server.

### 🛠 System Operations
*   **Update/Regenerate Configs**: Fires the `regen` function inside `main.py` to authenticate dynamic keys and write profile blocks into `/storage/.config/wireguard/`.
*   **Clear All Configs**: Instantly deletes all generated provider files from the device filesystem storage layer.

---

## 🧹 4. Maintenance

| Action | Execution Script | Description |
| :--- | :--- | :--- |
| **Check Service Status** | `main.py, status` | Queries the system to verify if the background monitor loop and timings are active. |
| **Restart Service** | `main.py, restart` | Restarts the background listener engine if automated link switching locks up. |
| **Force Reinstall** | `main.py, reinstall` | Overwrites and fixes broken local configurations, `systemd` services, and remote control button maps. |
| **Clear VPN Profiles** | `main.py, clear` | Disconnects the network interface and purges all processed `.config` profile files from the backend OS storage path. Does not wipe GUI selections. |
| **Factory Reset** | `setup_helper.py, cleanup` | **[Warning]** Erases all internal database tokens, settings schemas, and operational lock files. **NOTE for Simpletons:** You MUST uninstall the add-on immediately after running this to force Kodi to release its locked memory RAM cache, or your settings will reappear on reboot! Read the prompt on your screen! |

---

## ⚖️ 5. Legal

*   **Terms Of Service**: Displays the legal usage constraints via `show_terms_of_service.py`. This is an independent open-source project and maintains no official association with NordVPN or Private Internet Access.
*   **Legal Notice**: Full liability disclaimer regarding secure tunnel management and data transit security states via `show_disclaimer.py`.
