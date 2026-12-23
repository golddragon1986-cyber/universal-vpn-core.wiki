**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Отключение-и-удаление)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Restore internet access or remove UvpnC

To restore the ISP connection, start with **Direct**. To take the container offline for maintenance, also disable DNS redirection. Only uninstall if you want to delete the installation and its data.

> **Use scripts from the installed image.** Check **Overview → System → Image** and open its [release notes](https://github.com/golddragon1986-cyber/universal-vpn-core/releases). Updating the panel or Mihomo can leave the image unchanged. For a component-only [rollback](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade#rollback), keep the container installed.

If connectivity failed during a VETH change, [check the existing request](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#recovery). Wait for it to finish or cancel an unstarted manual request. Use an independent LAN connection and replace `usb1-part1/universal-vpn` with the directory from your installer report.

| Goal | Procedure |
|---|---|
| Test the ISP exit | [Restore direct access](#direct) |
| Remove installed DNS and FakeIP routing | [Disable interception](#disable) |
| Resume service | [Enable routing](#enable) |
| Delete the image and working data | [Uninstall](#uninstall) |
| Replace the installation | [Migration](#migration) |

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
3. If a marker is missing, check the disk and make sure the scripts match the installed image. Never fabricate a marker or remove rules by a broad prefix.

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

## Remove the installed container

> **This permanently deletes the container and its working data, including subscriptions and settings.** The line below already contains confirmation. There is no second prompt. Save both backups on your computer first.

1. [Disable interception](#disable). Locate the installation directory and read `universal-vpn.install-marker`. Match it to the **Image** entry on Overview.
2. Use `04-uninstall.rsc` from the installation directory. Obtain the one-time confirmation from the instructions for your [installed image](https://github.com/golddragon1986-cyber/universal-vpn-core/releases). Replace only the example directory with your actual path.
3. Stop if the marker, scripts or directory do not match. Do not copy the removal command from a newer release.
4. After the success message, check the router and client DNS. The script removes managed objects, data and leases pinned by this installation. The installation folder and release files may remain. Inspect them before reusing the path.

If the disabled service had an address list, keep `www-ssl-before.json` in the installation directory. Script 04 checks the file before stopping the container, disables `www-ssl` and restores the list. If the file is missing or its checksum fails, restore it from a backup of this router.

<a name="migration"></a>

## Move to another image

Check the [latest release](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest) for a supported [update path](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade). If a compatible update exists, do not uninstall first.

**Older or custom images.** Save the previous TAR, scripts, both backups and provider details. Remove the installation with its own scripts. Check that the ordinary internet connection works. [Install into a fresh directory](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) with no previous data volume attached, then [restore a compatible backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore).

Remove personal policies and apply the draft before returning to older software. Keep a separate copy of the current data. Restoring a complete RouterOS backup also affects unrelated router settings and requires a reboot.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Router checklist →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik)
