[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подготовка-MikroTik) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Prepare your MikroTik for UvpnC 0.8b

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Automatic installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation) · [Manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation)

This checklist covers a **fresh installation** on RouterOS 7.25.x. If you have stock 0.77b, first review the [in-place upgrade options](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade). Use WinBox from a trusted LAN and make sure you have physical access to the router.

## 1. Save your settings

1. In **WinBox → Files → Backup**, choose a filename and encryption password. Download the `.backup` file to your computer. Record the RouterOS version. [MikroTik backup guide](https://manual.mikrotik.com/docs/getting-started/configuration-management/backup/).
2. If replacing UvpnC, save a [portable panel backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) with its password stored separately. Keep the old image, scripts and details of your subscriptions, DNS and client policies.
3. Before replacing an older installation, check compatibility below. Only remove the old version with **its own uninstaller** if you have chosen a fresh installation. Use a new empty directory and do not attach the previous `/etc/mihomo` volume.

## 2. Check hardware and disk space

Run these read-only commands in **New Terminal**.

```routeros
/system/resource/print
/system/package/print where name=container
/system/device-mode/print
/disk/print detail
```

Check `version`, `architecture-name`, `free-memory` and `free-hdd-space`. For a removable disk, check its mount point, free space and writable ext4 filesystem. Confirm it appears under **Files**.

| RouterOS architecture | Standard, free disk before download | UPX, free disk and RAM before download |
|---|---:|---|
| `arm` (ARMv7) | 256 MiB | 48 MiB disk and 96 MiB RAM |
| `arm64` | 320 MiB | 81 MiB disk and 192 MiB RAM |

Both ARM64 images require a **4 KiB kernel page size**. The architecture name alone does not establish page size. Standard images are preferable where disk space permits. UPX saves storage and may use more RAM at runtime. Allow extra headroom for traffic, lists and subscriptions.

## 3. Enable container support

Use **System → Packages → Check For Updates** to install or enable the matching `container` package. Apply the changes and reboot if requested. Verify it is enabled. [RouterOS packages](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/packages/).

If either `container` or `fetch` is disabled in device mode, run the following command and follow the physical confirmation prompt within its time limit. A regular software reboot cancels the request. Verify the result after startup. [Device mode instructions](https://manual.mikrotik.com/docs/system-information-and-utilities/device-mode/).

```routeros
/system/device-mode/update container=yes fetch=yes
```

## 4. Check network settings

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

[Install from GitHub](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation) · [Choose a disk manually](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation)
