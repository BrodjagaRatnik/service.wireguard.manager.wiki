## 🛠 1. General Settings


| Setting | Description |
| :--- | :--- |
| **Access Token** | Your private NordVPN security token used to create connections. |
| **Import Token from File** | Select a `.txt` file on your device to import your token without typing. |
| **Disconnect VPN on kodi restart** | **[Toggle]** When turned ON, the addon automatically cleans up any old VPN connections when you turn on your device. This ensures you always start with a "fresh" internet connection. |

# 🔄 Restart & Reboot Logic

The **"Disconnect VPN on kodi restart"** setting ensures your device starts with a clean network state.

> **Important:** Only those VPN's that are not mapped will be affected, otherwise the VPN will disconnect on restart kodi. This setting triggers whenever the Kodi service restarts, ensuring no unmanaged connections remain active from a previous session.

### 📍 How it works
*   **Total Wipe**: When this toggle is **ON**, the manager kills **ANY** active VPN tunnel it finds when Kodi starts. 
*   **Manual Sessions**: This includes VPNs connected via the **Manual Menu**. Because Kodi wipes its memory (Properties) and the system clears the `/tmp/` folder during a restart, the "Manual" status is lost.
*   **The Result**: The manager treats all existing connections as "Old" or "Unmanaged" and pulls the plug immediately for a fresh start.

### 💡 User Impact
*   **Mapped Addons**: Your automation rules are unaffected. If you open a mapped addon after startup, the VPN will connect as normal.
*   **Manual Users**: If you want your manual connection to stay active even after restarting Kodi, you must keep this toggle **OFF**.

*Note: This behavior is designed to prevent "zombie" connections from blocking your local network or interfering with your automated mapping rules.*

## 🗺 2. VPN Mapping (The "Priority System")
This is the smartest part of the addon. It allows you to link specific countries to specific apps (like Netflix or YouTube).

### **How to Set Up Mapping:**
1. Click **▐ Step 1 ▐ Assign VPN Profiles**.
2. Pick a **VPN Country** and the **Addon** you want to link it to.
3. The addon will automatically fill the **Slots (1 through 8)** for you. 
   * *Note: You cannot type in the slots manually; the "Step 1" button does all the work.*

### **How it behaves:**
*   **Manual Mode:** If you connect to a VPN yourself from the main menu, the addon stays connected. It will **NOT** turn off when you go back to the Home screen.
*   **Automatic Mode:** If the VPN turns on because you opened a "Mapped" app, it is smart. It will **automatically turn off** 5 seconds after you go back to the Home screen to save resources.


## ⚙️ 3. VPN Management


| Action | Description |
| :--- | :--- |
| **Country IDs** | Enter numeric codes (like `21` for Belgium or `81` for Germany) to choose your locations. |
| **View Country Codes** | Click these buttons to find the right numbers for your favorite countries. |
| **Update/Regenerate** | This creates the actual connection files based on your token and chosen countries. |
| **Clear All Configs** | Deletes all VPN connection files from your device. |


## 🆘 4. Maintenance & Legal


| Action | Description |
| :--- | :--- |
| **Check Service Status** | A quick test to see if the addon's "brain" is running correctly. |
| **Restart Service** | Use this if the automatic switching stops working. |
| **Factory Reset** | **[Warning]** This wipes everything and returns the addon to its original "just installed" state. |
| **Legal Notice** | View the official disclaimer. Remember: this is an independent project and is not an official NordVPN product. |
