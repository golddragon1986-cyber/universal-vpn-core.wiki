**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Install UvpnC on MikroTik

Prepare RouterOS first, then check the router's free resources and select an image. If UvpnC is already running, follow the [update guide](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade).

[Quick check](#preflight) · [Container package](#package) · [Device mode](#mode) · [Network](#network) · [Image selection](#choose) · [External storage](#storage) · [Installation](#command) · [Verification](#check)

<a name="start"></a>

## 1. Prepare access to the router

1. Connect to the MikroTik with **WinBox** over a trusted LAN. Keep an independent management connection in case traffic is interrupted.
2. Open **Files → Backup**, choose a filename and password, and download the `.backup` file to your computer. When replacing an existing installation, also save a [panel backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore).
3. Make sure you can reach the router physically. Installing a package and enabling restricted features may require a reboot and physical confirmation.

<a name="preflight"></a>

### Check the router in five lines

Paste this **entire block, including the braces**, into **WinBox → New Terminal**. It reads the router settings without changing them.

```routeros
{
  :local yn do={ :if ($1 = true) do={ :return "yes" } else={ :return "no" } }
  :local pkgOK ([:len [/system package find where name="container" and disabled=no]] > 0)
  :local ctOK [/system device-mode get container]
  :local ftOK [/system device-mode get fetch]
  :put ("architecture-name: " . [/system resource get architecture-name])
  :put ("free-hdd-space: " . ([/system resource get free-hdd-space] / 1048576) . " MiB")
  :put ("free-memory: " . ([/system resource get free-memory] / 1048576) . " MiB")
  :put ("package.container: " . [$yn $pkgOK])
  :put ("device-mode: container=" . [$yn $ctOK] . " fetch=" . [$yn $ftOK])
}
```

**Example output**

```text
architecture-name: arm64
free-hdd-space: 112 MiB
free-memory: 240 MiB
package.container: yes
device-mode: container=yes fetch=yes
```

| Field | What to check |
|---|---|
| `architecture-name` | `arm` means ARMv7, `arm64` means ARM64. Stop if your architecture differs. |
| `free-hdd-space` | Free internal storage for the image and data. External disks are checked separately. |
| `free-memory` | Available RAM at the time of the check. UPX uses RAM to stage the archive. |
| `package.container` | `yes` means the container package is installed and enabled. For `no`, follow [step 2](#package). |
| `device-mode: container` | Permission to run containers. If `no`, follow [step 3](#mode). |
| `device-mode: fetch` | Permission to download files and check readiness. Required for manual installation too. If `no`, follow [step 3](#mode). |

Disk and RAM are rounded down to whole MiB. Both permissions appear on the last line. If all three checks show `yes`, continue to [network checks](#network).

<a name="package"></a>

## 2. Install the Container package

Open **System → Packages** and check the `container` entry.

| Package state | Action |
|---|---|
| Installed and enabled | Continue to [step 3](#mode). |
| Installed but disabled, with the `X` flag | Select the package, choose **Enable → Apply Changes** and confirm the reboot. |
| Missing | Select **Check For Updates**, wait for the package list, select `container` and choose **Enable → Apply Changes**. Confirm download and reboot. |

If the router cannot download it, open [MikroTik Downloads](https://mikrotik.com/download) on your computer. Select **Extra packages** matching the installed RouterOS build and CPU architecture. Extract the `container-…npk` file, upload it to the root of **Files** and use **System → Reboot**.

Reconnect and [repeat the check](#preflight). Expect `package.container: yes`. Otherwise check the router log, NPK compatibility and free space. [MikroTik package guide](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/packages/).

<a name="mode"></a>

## 3. Allow Container and Fetch in device mode

Check the last line. If both permissions read `yes`, continue to [step 4](#network). If either is `no`, run the following command once.

```routeros
/system/device-mode/update container=yes fetch=yes
```

1. Read the router's prompt and the time limit for physical confirmation.
2. Follow the prompt for your device. It may ask for a brief **Mode** or **Reset** button press while the router is running, or a power cycle. Do not hold Reset during startup.
3. After the restart, [repeat the check](#preflight). Expect `device-mode: container=yes fetch=yes`.

> A normal software **Reboot** cancels a pending device-mode change. You do not need to enable the scheduler just to install UvpnC. [MikroTik device mode guide](https://manual.mikrotik.com/docs/system-information-and-utilities/device-mode/).

<a name="network"></a>

## 4. Check network settings

```routeros
/interface/list/member/print
/ip/address/print
/system/clock/print
/ip/dns/print
/ip/service/print detail where name="www-ssl"
/ip/route/print where dst-address="198.18.0.0/16" or dst-address="172.31.41.0/24"
```

- **LAN and WAN.** The `LAN` list needs the trusted interface holding the router's LAN IP. If that address is on a bridge, include the bridge itself. The internet-facing interface belongs in `WAN`.
- **Clock and DNS.** Check the time, HTTPS access to GitHub and an external IPv4 resolver in `servers` or `dynamic-servers`. The router's DNS must work independently of the new container.
- **Subnets.** Reserve `198.18.0.0/16` for FakeIP. If `172.31.41.0/24` overlaps another network, [set the VETH addresses](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install) in the same terminal before running the installer.
- **Management.** TCP ports 19091 and 8443 must be free. The script expects `www-ssl` disabled with default settings. If it is in use, [resolve the conflict](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik#access) while keeping your existing management access. Do not expose the panel to the internet.

<a name="choose"></a>

## 5. Choose the image by architecture and available resources

After a reboot, [run the short check again](#preflight). Compare the first three lines with the table. Use `free-hdd-space` for internal storage and `free-memory` for RAM. For an [external disk](#storage), use its own free space. All thresholds are in MiB before automatic download.

> **When to choose UPX.** If the router has **more than 80 MiB free on internal storage** and **more than 200 MiB free RAM**, consider UPX for internal installation. On ARM64, check that at least **81 full MiB** are free on disk. Leave headroom for subscriptions, rule sets and VPN traffic.

| `architecture-name` | Matching image | Standard | UPX |
|---|---|---|---|
| `arm` | ARMv7, 32-bit | 256 MiB disk | 48 MiB disk and 96 MiB RAM |
| `arm64` | ARM64, 64-bit | 320 MiB disk | 81 MiB disk and 192 MiB RAM |

The UPX recommendation above allows extra RAM beyond the minimum. The standard loader has no separate RAM cutoff at download time. The running container still needs memory.

- **Standard** is a good choice when disk space is plentiful and RAM is limited. The loader prefers a suitable external ext4 disk, then checks internal storage.
- **UPX** uses less disk space and stages the archive in RAM. The loader checks internal storage first. If less than 16 MiB remains after extraction on internal storage, the container stays stopped.

![Three examples of image selection based on free storage and RAM](images/en/install-choice.png)

<a name="storage"></a>

## 6. If internal storage is insufficient

**If no suitable image fits internally, use a writable external ext4 drive.** An external drive does not add RAM. If UPX fails the RAM check, consider a standard image on the external drive.

> **External storage can interrupt service.** A USB disconnect or loss of power can make the container files unavailable. Reconnecting can change the RouterOS slot or mount point. Replacing or reformatting the volume can also change the filesystem ID (`fs-uuid`). If the path or volume no longer matches, the container may fail to start and clients can lose VPN and DNS.

1. In **Disks** or `/disk/print detail` confirm `fs=ext4`, `mount-read-only=no` and sufficient free space. Record `mount-point` and `fs-uuid`. Check the same directory in **Files**, for example `usb1-part1`.
2. Use a reliable power supply and connection. Keep the drive attached while the container is running. To choose between several suitable disks, follow [manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation#files).
3. After reconnecting, compare the filesystem ID and mount point with the values you recorded. Check for `rootfs` and `data` under the original `universal-vpn` directory. If anything differs, [check the drive and path](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#disk) before restarting.

MikroTik recommends fast external storage for containers. See [container storage guidance](https://manual.mikrotik.com/docs/containers/) and [stable mount points](https://manual.mikrotik.com/docs/hardware/disks/).

<a name="command"></a>

## 7. Run the fresh installer

**[Open the latest release and choose a command →](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)**

1. Find **Чистая установка** (Fresh installation) in the release notes. Check the requirements against your selected image. The target directory `universal-vpn` must not already exist. The loader creates it.
2. Copy **one complete line**, including the braces, from **Обычный образ** (Standard) or **UPX**. The automatic loader detects the architecture. If you have already downloaded the files to your computer, use [manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation).
3. Paste the command into **WinBox → New Terminal** and press Enter. If VETH conflicts with another network, supply a free subnet. An empty response to the container address prompt cancels installation.
4. Wait for extraction, startup and the DNS test. Leave power and storage connected. The automatic loader runs scripts 01 and 02 for you.

After the readiness checks, the installer enables client DNS redirection and the FakeIP route. Save the installation path and the `Panel from LAN` line. On failure, record the first error and [check the cause](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#install).

### Wait for the installer report

The loader checks file sizes and the SHA-256 values in GitHub metadata. Script 01 checks the extracted image ID. To verify the actual files on a computer, use [manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation).

| Message | Meaning |
|---|---|
| `Waiting for container extraction...` | Allow up to 15 minutes. Keep the disk connected. |
| `Image verified.` | The image ID matched and automatic startup is enabled. The loader continues on its own. |
| `Waiting for the Rust panel and Mihomo...` | Checks the panel and one Mihomo process for up to five minutes. |
| `Checking DNS at 172.31.41.2...` | Checks an IPv4 response for `example.com` at the selected container address for up to one minute. |
| `Client IPv4 DNS interception and Fake-IP route enabled.` | Client routing is enabled. |

Save the installation path and the panel URL from your report. For example, on a LAN router at `192.168.88.1` the address line looks like this.

```text
Panel from LAN: http://192.168.88.1:19091/
```

If setup stops, save the first error and [check the cause](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#install) before retrying.

<a name="check"></a>

## 8. Verify the container and open the panel

These commands also apply after a manual install.

```routeros
/container/print proplist=name,arch,interface,start-on-boot,memory-current
/ip/route/print where dst-address="198.18.0.0/16"
/ip/firewall/nat/print where comment="uvpn-main: routing"
```

- `universal-vpn-core` should have the running flag `R`, interface `uvpn-main-veth` and automatic startup enabled.
- The active FakeIP route should point to the [actual container IP](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#check). Both UDP and TCP port 53 traffic from `uvpn-main-lan` should be redirected there.
- If the installer reported `No unique main gateway`, check `/ip/route/print where routing-table="uvpn-main-direct"`. Bypass and route export require a working default gateway in that table.

![Panel access from a trusted LAN through port 19091](images/en/network.png)

Open the reported LAN URL and check that ordinary websites work. A clean installation starts with DIRECT and no servers.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[First connection →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup)
