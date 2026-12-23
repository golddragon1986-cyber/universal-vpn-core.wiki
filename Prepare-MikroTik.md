**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подготовка-MikroTik)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Check your MikroTik before installing

**[Open the step-by-step installation guide](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation)** for the full setup. Use this checklist when reviewing an existing RouterOS configuration.

Keep a separate WinBox connection over a trusted LAN and make sure you can physically reach the router.

## 1. Save your settings

1. In **WinBox → Files → Backup**, choose a filename and encryption password. Download the `.backup` file to your computer. Keep the router details with the backup. [MikroTik backup guide](https://manual.mikrotik.com/docs/getting-started/configuration-management/backup/).
2. If replacing UvpnC, save a [portable panel backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) with its password stored separately. Keep the old image, scripts and details of your subscriptions, DNS and client policies.
3. Before replacing an older installation, check compatibility below. Only remove the existing container with **its own uninstaller** if you have chosen a fresh installation. Use a new empty directory and do not attach the previous `/etc/mihomo` volume.

## 2. Verify the package and device mode

Run this read-only block in **WinBox → New Terminal**. It returns five lines. [Example and field descriptions](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#preflight).

```routeros
{
  :local yn do={ :if ($1 = true) do={ :return "yes" } else={ :return "no" } }
  :local pkgOK ([:len [/system package find where name="container" and disabled=no]] > 0)
  :local ctOK [/system device-mode get container]
  :local ftOK [/system device-mode get fetch]
  :put ("architecture-name: " . [/system resource get architecture-name])
  :put ("free-hdd-space: " . ([/system resource get free-hdd-space] / 1048576) . " MiB")
  :put ("free-memory: " . ([/system resource get free-memory] / 1048576) . " MiB / total-memory: " . ([/system resource get total-memory] / 1048576) . " MiB")
  :put ("package.container: " . [$yn $pkgOK])
  :put ("device-mode: container=" . [$yn $ctOK] . " fetch=" . [$yn $ftOK])
}
```

- For `package.container: no`, [install or enable the package](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#package).
- For `container=no` or `fetch=no` on the last line, [enable the permission](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#mode). Check again after the reboot.

<a name="access"></a>

## 3. Check network settings

```routeros
/system/clock/print
/interface/list/member/print
/ip/address/print
/ip/dns/print
/ip/service/print detail where name=www-ssl
/ip/route/print where dst-address="172.31.41.0/24" or dst-address="198.18.0.0/16"
```

- **LAN and WAN.** The LAN list must contain the trusted interface with the router's IPv4 address, often the bridge. Put the internet-facing interface in WAN. Keep guests out of the management network.
- **DNS and time.** Use a working external IPv4 resolver independent of the router and container. Check the clock and HTTPS access to GitHub.
- **Networks.** Reserve `198.18.0.0/16` for FakeIP. If `172.31.41.0/24` overlaps another network, [choose a different VETH subnet](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install).
- **Management.** TCP 19091 and 8443 must be free. Keep `www-ssl` disabled on port 443 with certificate `none`. An existing `available-from` list is supported. Setup saves the list and restricts HTTPS REST on port 8443 to the container IP. Use the installed copy of `04-uninstall.rsc` to restore the original list when removing UvpnC. Keep existing administrative access intact if there is a conflict.

The panel uses HTTP on the LAN. Do not expose port 19091 to the internet. The RouterOS scheduler is optional.

## 4. Read the available resources

Use the first three lines of the [short check](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#preflight). For external storage only, check `free` in `/disk/print detail`.

For RAM, check both the [fresh installation measurements](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#ram) and the [estimate by scenario and number of active devices](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#ram-load). Compare each with `free-memory`.

On either architecture, the installer requires **100 MiB for Full** or **50 MiB for UPX** on disk. Before downloading Full, allow 48 MiB of free RAM on ARMv7 or 60 MiB on ARM64. For UPX, allow 100 MiB or 120 MiB respectively. [Requirements](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#choose) · [Additional clients](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#extra-clients).

> **Using external storage?** Use a writable ext4 drive with stable power. A reconnect can change the mount point. Verify the volume ID (`fs-uuid`) and original path before starting the container. [Storage checks](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#storage).

[Use the installation menu](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#command) · [Manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation)

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Install from GitHub →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#command)
