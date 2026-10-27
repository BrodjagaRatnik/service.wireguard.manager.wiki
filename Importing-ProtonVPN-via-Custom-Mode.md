### 🇨🇭 Example:
ProtonVPN works with this add-on through the Custom import feature. ProtonVPN distributes its WireGuard profiles in the standard `[Interface]` / `[Peer]` layout, which ConnMan cannot consume directly. The add-on performs that translation automatically, so no manual reformatting is required.

### Steps

1. Sign in to your Proton VPN account and download a WireGuard configuration for the server you want to use.
2. Place the `.conf` file in a folder of your choice.
3. In Kodi, open the **WireGuard Manager** add-on.
4. Go to **Settings → Import → Browse** and select the folder containing your `.conf` file.
5. Run the Custom import from the add-on.
6. Select the resulting `Custom_<Server>` profile from the connection list.

### What the add-on writes

| Standard WireGuard field | ConnMan field |
|---|---|
| `[Interface]` section marker | `[provider_wireguard]` + `Type = WireGuard` |
| `PrivateKey` | `WireGuard.PrivateKey` |
| `Address` | `WireGuard.Address` |
| `DNS` | `WireGuard.DNS` |
| `ListenPort` (if present) | `WireGuard.ListenPort` |
| `MTU` (if present) | `WireGuard.MTU` |
| `[Peer]` `PublicKey` | `WireGuard.PublicKey` |
| `[Peer]` `AllowedIPs` | `WireGuard.AllowedIPs` |
| `[Peer]` `Endpoint` | `Host` (address only) + `WireGuard.EndpointPort` (port only) |
| `[Peer]` `PersistentKeepalive` | `WireGuard.PersistentKeepalive` |

### Values supplied when the provider omits them

ProtonVPN profiles do not carry `ListenPort` or `MTU`. The add-on adds `WireGuard.ListenPort = 51820` and `WireGuard.MTU = 1420` in that case. If your profile states its own values, those are kept as-is and the defaults are not applied.

### What is not carried over

Comment lines and provider metadata such as `# Key for`, `# Bouncing`, `# NetShield`, `# Moderate NAT`, `# NAT-PMP` and `# VPN Accelerator` are discarded. `PresharedKey`, `Table`, `PostUp`, `PreDown` and `FwMark` are not translated. Only the first `[Peer]` block is read; profiles containing several peers are reduced to the first one.

### Known limitations

- **FQDN endpoints are not resolved.** If a provider ships a hostname instead of an IP address, the hostname is copied through unchanged and ConnMan may reject it. Replace it with the resolved IP address in that case.
- **Already-ConnMan profiles are never rewritten.** A file that already starts with `[provider_wireguard]` is imported byte-for-byte, so existing hand-made profiles keep working exactly as before.
> [!Important]
> *IPv6 leakage prevention.* If your provider includes IPv6 addresses or DNS servers and 
> you do not want IPv6 enabled, delete the IPv6 portion from the WireGuard.Address and 
> WireGuard.DNS lines manually after import.

### Manual method (older add-on versions)

Convert the downloaded profile by hand into the ConnMan layout:

```
[provider_wireguard]
Type = WireGuard
Name = Custom_Proton_NL
Host = 185.159.157.43
WireGuard.Address = 10.2.0.2/32
WireGuard.ListenPort = 51820
WireGuard.MTU = 1420
WireGuard.PrivateKey = YOUR_PROTON_PRIVATE_KEY_===================
WireGuard.PublicKey = YOUR_PROTON_SERVER_PUBLIC_KEY_==============
WireGuard.DNS = 10.2.0.1
WireGuard.AllowedIPs = 0.0.0.0/0, ::/0
WireGuard.EndpointPort = 51820
WireGuard.PersistentKeepalive = 25
```

Take `Host` from the address part of the provider's `Endpoint` line and `WireGuard.EndpointPort` from the port part.