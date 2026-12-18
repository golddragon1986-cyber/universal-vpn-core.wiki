**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Отключение-и-удаление)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Restore internet access or remove UvpnC

To restore the ISP connection, start with **Direct**. To take the container offline for maintenance, also disable DNS redirection. Only uninstall if you want to delete the installation and its data.

> **Use scripts for the image shown under Overview → System.** If the panel is 0.8b but the image is 0.77b or 0.77b-upx, use [the 0.77b scripts](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.8b/version/0.77b/universal-vpn/README.md). To revert just the components, see [rollback](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade#rollback).

If connectivity failed during a VETH change, [check the existing request](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#recovery). Wait for it to finish or cancel an unstarted manual request. Use an independent LAN connection and replace `usb1-part1/universal-vpn` with the directory from your installer report.

| Goal | Procedure |
|---|---|
| Test the ISP exit | [Restore direct access](#direct) |
| Remove installed DNS and FakeIP routing | [Disable interception](#disable) |
| Resume service | [Enable routing](#enable) |
| Remove the 0.8b image and data | [Uninstall](#uninstall) |
| Switch versions | [Migration](#migration) |

<a name="direct"></a>

## Restore direct access

1. Save a [backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore), record the current route, scenario and exceptions and pause any automated failover task.
2. On Overview select the neutral scenario and **Direct** as the main route.
3. In **Clients**, remove personal assignments by selecting the default scenario. For a fixed channel, select **Use scenario rules**. DHCP **Disable** and **Release** affect the lease itself.
4. Disable custom VPN or blocking rules and turn off route export to RouterOS. Review and apply the entire draft. Check for remaining routes through the container.
5. Test a new client connection. Ordinary DNS can still depend on the container while DIRECT is selected.

<a name="disable"></a>

## Disable interception without removing data

Once direct access is restored, import the matching script from your installation.

```routeros
/import file-name="usb1-part1/universal-vpn/03-disable-routing.rsc"
```

Look for `Installer DNS and Fake-IP routing disabled.` The installed activation filters, DNS mappings and FakeIP route are removed. The container, autostart and data remain.

```routeros
/ip/firewall/nat/print where comment="uvpn-main: routing"
/ip/route/print where dst-address="198.18.0.0/16"
```

Verify that the installer entries are gone. Check independently imported client policies separately. Restore the original DNS on devices that pointed directly at the container. On Windows, run `ipconfig /flushdns` and `nslookup example.com`, then reopen applications.

### If the panel is unreachable

1. Open WinBox over the LAN. If available, use Neighbors and MAC access. Check the disk and container.
2. Script 03 can run on a stopped installation if there are no overrides, general capture or exported routes. If it requests DIRECT, restore panel access and [clear remaining policies](#direct).
3. If a marker is missing, verify the disk and script version. Never fabricate a marker or remove rules by a broad prefix.

<a name="enable"></a>

## Enable routing again

If the verified container is stopped, start it. Skip this command if it is already running.

```routeros
/container start [find where name="universal-vpn-core" and interface="uvpn-main-veth"]
```

After script 03, run script 02 on the running container.

```routeros
/import file-name="usb1-part1/universal-vpn/02-enable-routing.rsc"
```

[Check the result](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#check), restore the intended route, scenario, personal policies and tasks, then test new connections.

<a name="uninstall"></a>

## Permanently remove the 0.8b image

> **This permanently deletes the container and its working data, including subscriptions and settings.** The line below already contains confirmation. There is no second prompt. Save both backups on your computer first.

[Disable interception](#disable) and verify the installation path and marker. The contents of `universal-vpn.install-marker` must be `uvpnc-0.8b`. For another version use its own uninstaller instead.

```routeros
{ :global uvpnRemove08 "DELETE-0.8b"; /import file-name="usb1-part1/universal-vpn/04-uninstall.rsc" }
```

The script verifies ownership, stops the container and removes its managed resources, data and static DHCP leases pinned by this installation. The RouterOS container package and device mode remain. Wait for `Universal VPN Core 0.8b removed, including user data.` The directory and release files remain. Inspect and move them out of the installation path before a new automatic installation.

<a name="migration"></a>

## Switch versions

**Stock 0.77b.** Use [Components or full image migration](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade) without uninstalling first. Choose one method before starting.

**Older or custom images.** Save the previous TAR, scripts, both backups and provider details. Remove the installation with its own scripts. Check that the ordinary internet connection works. [Install into a fresh directory](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) with no previous data volume attached, then [restore a compatible backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore).

Remove personal policies and apply the draft before returning to older software. Keep a separate copy of the current data. Restoring a complete RouterOS backup also affects unrelated router settings and requires a reboot.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Router checklist →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik)
