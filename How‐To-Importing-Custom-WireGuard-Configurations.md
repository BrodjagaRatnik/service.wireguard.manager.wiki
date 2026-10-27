## Automatic conversion

Any `.conf` or `.config` file placed in the selected import folder is inspected before import. Two layouts are recognised:

- **Standard WireGuard layout** — contains `[Interface]` and/or `[Peer]`. The add-on translates it into the ConnMan layout automatically. This is what ProtonVPN, Mullvad, IVPN, Windscribe and most other providers distribute.
- **ConnMan layout** — contains `[provider_wireguard]`. The file is imported unchanged, apart from the usual `Name =` handling.

Because both layouts are accepted, the manual conversion described further down this page is only needed on older add-on versions, or when you want to inspect and adjust the fields yourself before importing.

## Using the Custom Import feature

1. Prepare your WireGuard configuration files (either single files or a folder containing multiple files).
2. Open the **WireGuard Manager** add-on in Kodi.
3. Navigate to **Settings → Import**.
4. Choose either:
   - **Import Single File** — browse to a single `.conf` or `.config` file.
   - **Import Whole Folder** — browse to a folder containing multiple WireGuard configs for bulk import.
5. Select your target and confirm. The add-on displays a progress bar during the import.
6. When complete, the imported profiles appear in the Custom connection list.

### Field coverage

Copied through unchanged: `PrivateKey`, `Address`, `DNS`, `AllowedIPs`, `PublicKey`, `Endpoint`, `PersistentKeepalive`, plus `ListenPort` and `MTU` when the provider states them.

Added only when absent: `WireGuard.ListenPort = 51820`, `WireGuard.MTU = 1420`.

Not translated: `PresharedKey`, `Table`, `PostUp`, `PreDown`, `FwMark`, comment and metadata lines, and any `[Peer]` block after the first.

> [!Important]
> *IPv6 leakage prevention.* If your provider includes IPv6 addresses or DNS servers and 
> you do not want IPv6 enabled, delete the IPv6 portion from the WireGuard.Address and 
> WireGuard.DNS lines manually after import.

## Manual import procedure (old versions or manual adjustments)

If you prefer to prepare the file yourself before importing:

### Standard WireGuard layout (most providers)

The add-on expects the following structure for ConnMan:

```
[provider_wireguard]
Type = WireGuard
Name = Custom_<CountryOrServer>
Host = <IP_address_only_from_Endpoint>
WireGuard.Address = <client_address_from_interface>
WireGuard.ListenPort = 51820
WireGuard.MTU = 1420
WireGuard.PrivateKey = <private_key_from_interface>
WireGuard.PublicKey = <public_key_from_peer>
WireGuard.DNS = <dns_servers_from_interface>
WireGuard.AllowedIPs = <allowed_ips_from_peer>
WireGuard.EndpointPort = <port_from_endpoint>
WireGuard.PersistentKeepalive = <keepalive_value_if_present>
```

Derivation rules:

- From `Endpoint = <ip>:<port>`, split into `Host = <ip>` and `WireGuard.EndpointPort = <port>`.
- Map all keys with the `WireGuard.` prefix to the corresponding provider values.

### Already ConnMan-formatted profiles

A file starting with `[provider_wireguard]` requires no transformation. You may place it directly into the import folder or import it via the add-on. The `Name =` field is injected or corrected if missing.

## Troubleshooting

### Import says "No valid WireGuard profiles found"

- Ensure the file ends in `.conf` or `.config`.
- Verify the file contains either `[Interface]`/`[Peer]` or `[provider_wireguard]`.
- Check for encoding issues — save as plain UTF-8 text.

### Connection fails immediately

- Confirm the `Host` field contains an IP address, not a hostname.
- Verify the private key matches your account.

### Profiles disappear after restart

- Save settings before exiting the add-on — profiles are not persisted without saving.
- If profiles vanish after Kodi restarts, check that the import folder path remains accessible.
