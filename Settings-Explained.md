## 🛠 1. General Settings
| Setting | Description |
| :--- | :--- |
| **Access Token** | Your private NordVPN security token used to create connections. |
| **Import Token from File** | Select a `.txt` file on your device to import your token without typing. |
| **Disconnect VPN on kodi restart** | **[Toggle]** When turned ON, the add-on automatically cleans up any old VPN connections when you turn on your device. This ensures you always start with a "fresh" internet connection. |

# 🔄 Disconnect on Kodi Start
The **"Disconnect VPN on restart kodi."** setting determines if your VPN connection survives a Kodi restart.

### 📍 How it works
*   **When ON (Enabled: True)**: Kodi will perform a **Total Wipe**. It kills ANY active VPN it finds during startup—including manual connections—to ensure you start with a fresh, direct internet connection.
*   **When OFF (Enabled: False)**: Kodi will leave existing connections alone. If you were connected to a VPN manually before restarting, it will stay active and remain "unmanaged" until you change it.

### 💡 Summary
> "When enabled, this setting forces a disconnect of **all** active VPN sessions (Manual or Mapped) whenever the Kodi service starts or restarts. Use this to ensure no leftover connections remain active from a previous session."

## 🗺 2. VPN Mapping (The "Priority System")
This is the smartest part of the add-on. It allows you to link specific countries to specific apps (like Netflix or YouTube).

### **How to Set Up Mapping:**
1. Click **▐ Step 1 ▐ Assign VPN Profiles**.
2. Pick a **VPN Country** and the **Add-on** you want to link it to.
3. The add-on will automatically fill the **Slots (1 through 8)** for you. 
   * *Note: You cannot type in the slots manually; the "Step 1" button does all the work.*

### **How it behaves:**
*   **Manual Mode:** If you connect to a VPN yourself from the main menu, the add-on stays connected. It will **NOT** turn off when you go back to the Home screen.
*   **Automatic Mode:** If the VPN turns on because you opened a "Mapped" app, it is smart. It will **automatically turn off** 5 seconds after you go back to the Home screen to save resources.

> "Note: Do not **_Set Up Mapping_** for the United Kingdom the BBC will block the vpn just connect manualy to the United Kingdom vpn and than go to the Add-on:IPlayer WWW."

## ⚙️ 3. VPN Management
| Action | Description |
| :--- | :--- |
| **Country IDs** | Enter numeric codes (like `21` for Belgium or `81` for Germany) to choose your locations. |
| **View Country Codes** | Click these buttons to find the right numbers for your favourite countries. |
| **Update/Regenerate** | This creates the actual connection files based on your token and chosen countries. |
| **Clear All Configs** | Deletes all VPN connection files from your device. |


## 🧹 4. Maintenance
| Action | Description |
| :--- | :--- |
| **Check Service Status** | A quick test to see if the add-on's "brain" is running correctly. |
| **Restart Service** | Use this if the automatic switching stops working. |
| **Factory Reset** | **[Warning]** This wipes everything and returns the add-on to its original "just installed" state. |

## ⚖️ 5. Legal
| Action | Description |
| :--- | :--- |
| **Terms Of Service** | View the official TOS. Remember: this is an independent project and is not an official NordVPN product. |
| **Legal Notice** | View the official disclaimer. Remember: this is an independent project and is not an official NordVPN product. |
