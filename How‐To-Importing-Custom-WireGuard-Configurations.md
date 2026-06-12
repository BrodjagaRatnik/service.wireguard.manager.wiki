If you want to use a VPN provider that is not built into the addon by default, you can easily use the **Custom** mode. This allows you to import any existing `.config` file directly into the addon.

---

### Step 1: Set up the Addon Menu

1. Open the addon settings.
2. Under the **VPN Provider** list, select `Custom (Import .config file)`.
3. An import button will appear directly below it. Click on it to browse your local storage and select your `.config` file.

---

### Step 2: Preparing your Custom `.config` file

Before importing your file, make sure it is saved with a `.config` extension (for example: `belgium.config`) and matches the official ConnMan platform layout.

#### 💡 The LibreELEC Speed & Freeze Fix
To prevent your custom connection from freezing, dropping out, or lagging during network speed tests, **do not use** the standard `0.0.0.0/0` range. 

Instead, split the internet traffic in half by using `0.0.0.0/1, 128.0.0.0/1`. This tells the system that the VPN has absolute priority, eliminating all freezes while keeping your local network shares (Samba/SMB) working perfectly.

#### Example: `belgium.config`
You can use this exact template for your custom profile. Just swap out the IP addresses and your keys:

```text
[provider_wireguard]
Type = WireGuard
Name = Custom_Belgium
Host = 146.70.55.43
WireGuard.Address = 10.5.0.2/32
WireGuard.ListenPort = 51820
WireGuard.MTU = 1420
WireGuard.PrivateKey = YOUR_PRIVATE_KEY_HERE_======================
WireGuard.PublicKey = VSa6XYcD279ahd3IuEiUH6VpXn0+h+kWrD4OcN1ExUs=
WireGuard.DNS = 103.86.96.100, 103.86.99.100
WireGuard.AllowedIPs = 0.0.0.0/1, 128.0.0.0/1
WireGuard.EndpointPort = 51820
WireGuard.PersistentKeepalive = 25
```

### Step 3: Import and Run
Once you select and import this file through the addon settings, click **OK** to save your settings menu. Open the addon launcher, select your newly imported custom profile, and you are ready to roll!
