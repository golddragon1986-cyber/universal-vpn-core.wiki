**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подготовка-MikroTik)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Check your MikroTik before installing

**[Open the step-by-step installation guide](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation)** for the full setup. Use this checklist when reviewing an existing RouterOS configuration.

Keep a separate WinBox connection over a trusted LAN and make sure you can physically reach the router.

## 1. Save your settings

1. In **WinBox → Files → Backup**, choose a filename and encryption password. Download the `.backup` file to your computer. Keep the router details with the backup. [MikroTik backup guide](https://manual.mikrotik.com/docs/getting-started/configuration-management/backup/).
2. If replacing UvpnC, save a [portable panel backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) with its password stored separately. Keep the old image, scripts and details of your subscriptions, DNS and client policies.
3. Before replacing an older installation, check compatibility below. Only remove the existing container with **its own uninstaller** if you have chosen a fresh installation. Use a new empty directory and do not attach the previous `/etc/mihomo` volume.

## 2. Verify the package and device mode

Run these commands in **WinBox → New Terminal**.

```routeros
/system/package/print where name="container"
/system/device-mode/print
```

- The installed `container` package must be enabled. If missing or disabled, [install or enable it](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#package).
- Both `container` and `fetch` must read `yes`. Otherwise [enable the features and confirm physically](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#mode). Recheck them after the reboot.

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
- **Management.** TCP 19091 and 8443 must be free. The installer expects `www-ssl` disabled on its default port 443, with no certificate or address restrictions. Keep existing administrative access intact if there is a conflict. The installer configures HTTPS REST on 8443 for the container IP only.

The panel uses HTTP on the LAN. Do not expose port 19091 to the internet. The RouterOS scheduler is optional.

## 4. Read the available resources

```routeros
/system/resource/print
/disk/print detail
```

Read `architecture-name`, `free-hdd-space` and `free-memory`. Use the [image selection table](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#choose). With more than 80 MiB free internally and more than 200 MiB free RAM, consider UPX. ARM64 needs at least 81 MiB of free disk space. If no suitable image fits internally, use a writable external ext4 drive.

> **Using external storage?** Use a writable ext4 drive with stable power. A reconnect can change the mount point. Verify the volume ID (`fs-uuid`) and original path before starting the container. [Storage checks](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#storage).

[Continue to installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#command) · [Install from the latest release](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Install from GitHub →](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)
