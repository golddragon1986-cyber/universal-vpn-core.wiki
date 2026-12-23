**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Install UvpnC on MikroTik

Prepare RouterOS first, then check the router's free resources and select an image. If UvpnC is already running, follow the [update guide](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade).

[Quick check](#preflight) · [Container package](#package) · [Device mode](#mode) · [Network](#network) · [Image selection](#choose) · [RAM](#ram) · [External storage](#storage) · [Installation](#command) · [Verification](#check)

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
  :put ("free-memory: " . ([/system resource get free-memory] / 1048576) . " MiB / total-memory: " . ([/system resource get total-memory] / 1048576) . " MiB")
  :put ("package.container: " . [$yn $pkgOK])
  :put ("device-mode: container=" . [$yn $ctOK] . " fetch=" . [$yn $ftOK])
}
```

**Example output**

```text
architecture-name: arm
free-hdd-space: 50 MiB
free-memory: 156 MiB / total-memory: 256 MiB
package.container: yes
device-mode: container=yes fetch=yes
```

| Field | What to check |
|---|---|
| `architecture-name` | `arm` means ARMv7, `arm64` means ARM64. Stop if your architecture differs. |
| `free-hdd-space` | Free internal storage for the image and data. External disks are checked separately. |
| `free-memory` | Free RAM now. Compare it with the installer requirements and the [RAM estimate for your devices](#ram-load). |
| `total-memory` | Total RAM reported by RouterOS. Some is already in use. |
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
- **Management.** TCP ports 19091 and 8443 must be free. Keep `www-ssl` disabled on port 443 with certificate `none`. An existing `available-from` list is supported. Setup saves the list and restricts HTTPS REST on port 8443 to the container IP. Use the installed copy of `04-uninstall.rsc` to restore the original list when removing UvpnC. If it is in use, [resolve the conflict](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik#access) while keeping your existing management access. Do not expose the panel to the internet.

<a name="choose"></a>

## 5. Choose the image by architecture and available resources

### Disk space for UvpnC

The new installer lists a drive with **100 MiB free for Full** or **50 MiB free for UPX**. Both figures include 15 MiB for subscription data and logs on either architecture. Allow additional space for [Xray or sing-box](#extra-clients), large rule sets and growing logs.

| Architecture | Image | Clean install | Including 15 MiB | Installer minimum |
|---|---|---:|---:|---:|
| ARMv7 | Full | 72.71 MiB | 87.71 MiB | **100 MiB** |
| ARMv7 | UPX | 27.17 MiB | 42.17 MiB | **50 MiB** |
| ARM64 | Full | 77.86 MiB | 92.86 MiB | **100 MiB** |
| ARM64 | UPX | 32.30 MiB | 47.30 MiB | **50 MiB** |

The chart assumes an empty drive. For internal storage, subtract the **Used** value from `free-hdd-space` in the [pre-installation check](#preflight). This accounts for space already taken by RouterOS and other files.

![With 15 MiB for data, UPX leaves 16.70 MiB on ARM64 or 21.83 MiB on ARMv7 on an empty 64 MiB drive. A standard image falls short by 28.86 or 23.71 MiB. On 128 MiB, UPX leaves 80.70 or 85.83 MiB and a standard image leaves 35.14 or 40.29 MiB.](images/en/install-choice.png)

- **64 MiB.** UPX needs 50 MiB free on either architecture. The ARM64 example uses 32.30 + 15 = 47.30 MiB, leaving 2.70 MiB beyond the estimate when 50 MiB is free.
- **128 MiB.** With 100 MiB or more free, both images are eligible if RAM allows. With 50–99 MiB free only UPX fits on that drive.

### Requirements for the interactive 0.83b installer

[Check](#preflight) `free-hdd-space` and `free-memory`. For an [external drive](#storage), use its `free` value in `/disk/print detail`. The router needs free RAM regardless of the drive you select.

| Architecture | Image | Free disk | Free RAM | Measured RAM peak on 0.81b |
|---|---|---:|---:|---:|
| ARMv7 | Full | **100 MiB** | **48 MiB** | 38.7 MiB |
| ARMv7 | UPX | **50 MiB** | **100 MiB** | 81.8 MiB |
| ARM64 | Full | **100 MiB** | **60 MiB** | 48.9 MiB |
| ARM64 | UPX | **50 MiB** | **120 MiB** | 97.1 MiB |

The minimum free RAM **before download** is the measured peak plus 20%, rounded up to the next multiple of 4 MiB. Calculations use unrounded measurements. The 0.81b tests staged Full on disk and UPX in RAM. The peak for Full may differ with RAM staging. The disk budget includes 15 MiB for subscription data and logs.

**ARM64 UPX needs 50 MiB free disk and 120 MiB free RAM.** A 97.1 MiB peak plus 20% is about 116.5 MiB. Rounding up to a multiple of four gives 120 MiB. For UPX on internal storage at least 16 MiB must remain free immediately after extraction. These checks apply to the [new command](#command). The original `v0.83b` tag retains its old thresholds.

The installer downloads only the selected TAR to the temporary `uvpn083ram` RAM disk. After extraction and image verification the installer removes that disk and the archive. The container, settings and scripts remain on the selected drive.

If RAM is limited, consider Full on an external drive. For multiple devices, also [estimate RAM under load](#ram-load).

<a name="ram"></a>

### Measured RAM during a clean 0.81b installation

| Stage, MiB | ARM64 standard | ARM64 UPX | ARMv7 standard | ARMv7 UPX |
|---|---:|---:|---:|---:|
| TAR download peak | 6.1 | 25.8 | 1.1 | 21.4 |
| Extraction peak | 30.8 | 26.0 | 29.0 | 21.8 |
| 31–32 s after launch | 46.9 | 95.1 | 38.7 | 81.8 |
| **Peak over the entire run** | **48.9** | **97.1** | **38.7** | **81.8** |

<a name="ram-load"></a>

### RAM by scenario and number of devices

Count devices active at the same time. This estimate assumes **50 simultaneous connections per device**. Add the build’s base RAM to the number of active devices multiplied by the per-device allowance.

| Scenario | Connections reaching UvpnC | RAM per device |
|---|---:|---:|
| [Blocked sites via VPN](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#blocked) | 35% | **5 MiB** |
| [All except Russia via VPN](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#outside-ru) | 70% | **9 MiB** |
| [All traffic via VPN](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#all) | 100% | **12 MiB** |

The **35%** share is an estimate and **70%** is a preliminary assumption. Both require selective routing. They describe the share of connections entering the container, regardless of how much data they transfer.

> **Check Routes → In container after setup.** If LAN capture sends all connections from those devices to UvpnC, use **100% and 12 MiB per device** even for a selective VPN scenario. Connections that Mihomo then sends via `DIRECT` also use RAM. If you are unsure, start with the 100% estimate.

#### Blocked sites via VPN with 35% of connections captured

At 35%, 12 × 0.35 = 4.2 MiB per device. Round up to **5 MiB**. The table shows **UvpnC alone**, including the base RAM for each build, in MiB. The [chart below](#ram-chart) adds RouterOS. Allow extra RAM for GeoDAT, subscriptions and optional VPN clients.

| Active devices | ARMv7 | ARM64 | ARMv7 UPX | ARM64 UPX |
|---|---:|---:|---:|---:|
| UvpnC base | 40 | 50 | 85 | 100 |
| 5 | 65 | 75 | 110 | 125 |
| 10 | 90 | 100 | 135 | 150 |
| **20** | **140** | **150** | **185** | **200** |
| 30 | 190 | 200 | 235 | 250 |
| 50 | 290 | 300 | 335 | 350 |

<details>
<summary>Connection estimates for a phone, PC and TV at 35%</summary>

| Device | Open connections | Via UvpnC | Extra RAM |
|---|---:|---:|---:|
| Phone | 25 | 9 | 2 MiB |
| Office PC | 60 | 21 | 5 MiB |
| Busy PC | 120 | 42 | 10 MiB |
| TV | 20 | 7 | 2 MiB |
| Average device | 50 | 18 | 4.2 MiB |

Connection counts are rounded to whole numbers. The RAM estimate uses the share before rounding.

</details>

<a name="ram-chart"></a>

#### Total RAM for RouterOS and UvpnC

Both examples use the **same 0–1024 MiB scale**. Each bar starts with **about 100 MiB for RouterOS**. The four dots show the total for **5, 10, 20 and 30 active clients**. Red indicates demand above the router’s total RAM.

![RAM including 100 MiB for RouterOS. With 20 clients and 35% capture, ARMv7 uses 240 MiB with the standard image and 285 MiB with UPX. ARM64 uses 250 and 300 MiB respectively.](images/en/ram-sizing.png)

**Example with 20 clients**

- **ARMv7, 256 MiB.** At 35% capture, the standard image and RouterOS use **100 + 140 = 240 MiB**, leaving **16 MiB**. With UPX they need **100 + 185 = 285 MiB**, a **29 MiB shortfall**.
- **ARM64, 1024 MiB.** With UPX, total usage rises from **300 MiB** at 35% capture to **380 MiB** at 70% and **440 MiB** at 100%, including connections sent via `DIRECT`.

> **If you [check](#preflight) `free-memory` before installation**, compare it with the [UvpnC estimate](#ram-load) alone. RouterOS is already accounted for. Do not subtract 100 MiB again. Leave room for GeoDAT, subscriptions and other services.

Before setting a hard limit, [check peak container RAM](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status) under normal load and during GeoDAT and subscription updates.

<a name="extra-clients"></a>

### Extra disk space for Xray and sing-box

Mihomo is included. Install **Xray** and **sing-box** separately under **Components**. The panel installs the same client binaries on standard and UPX images. Sizes vary by release.

| Client | Architecture | Download | Installed | Free before install |
|---|---|---:|---:|---:|
| Xray | ARM64 | 14.5 MiB | 31.4 MiB | **54 MiB** |
| Xray | ARMv7 | 15.2 MiB | 32.9 MiB | **57 MiB** |
| sing-box | ARM64 | 27.2–28.7 MiB | 75.5–83.0 MiB | **111–120 MiB** |
| sing-box | ARMv7 | 27.4 MiB | 71.1 MiB | **107 MiB** |

Compare the last column with the free space on the container drive **after installing UvpnC**. For sing-box on ARM64, we measured two builds. Allow **120 MiB** to cover either one.

During installation from GitHub, the panel needs space for the archive and the extracted client at the same time, plus **8 MiB** of free space. The last column rounds this total up to the next MiB. The panel deletes the archive after extraction and may keep the previous client for rollback after an update.

Together the two installed clients take about **104 MiB on ARMv7** or **107–115 MiB on ARM64** in addition to UvpnC. This excludes rollback copies.

On a **64 MiB** drive, neither client has enough room to install through the panel. On **128 MiB** with UPX, check the free space for Xray against the table. For sing-box or both clients, choose a [larger drive](#storage).

<a name="storage"></a>

## 6. If internal storage is insufficient

**If no suitable image fits internally, use a writable external ext4 drive.** An external drive does not add RAM. If UPX fails the RAM check, consider a standard image on the external drive.

> **External storage can interrupt service.** A USB disconnect or loss of power can make the container files unavailable. Reconnecting can change the RouterOS slot or mount point. Replacing or reformatting the volume can also change the filesystem ID (`fs-uuid`). If the path or volume no longer matches, the container may fail to start and clients can lose VPN and DNS.

1. In **Disks** or `/disk/print detail` confirm `fs=ext4`, `mount-read-only=no` and sufficient free space. Record `mount-point` and `fs-uuid`. Check the same directory in **Files**, for example `usb1-part1`.
2. Select the mount point by number at **Disk number**. Keep the drive connected and powered during operation.
3. After reconnecting, compare the filesystem ID and mount point with the values you recorded. Check for `rootfs` and `data` under the original `universal-vpn` directory. If anything differs, [check the drive and path](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#disk) before restarting.

MikroTik recommends fast external storage for containers. See [container storage guidance](https://manual.mikrotik.com/docs/containers/) and [stable mount points](https://manual.mikrotik.com/docs/hardware/disks/).

<a name="command"></a>

## 7. Run the fresh installer

For a new installation, paste the complete line including braces into **WinBox → New Terminal**. Check that `uvpn-menu-083.rsc` is free in Files. The installer creates the `universal-vpn` directory on the selected drive.

```routeros
{ /tool fetch url="https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/067ee1f35ac37a7292358073fdfa602cb4e5656f/scripts/install-latest.rsc" dst-path="uvpn-menu-083.rsc" check-certificate=yes; /import file-name="uvpn-menu-083.rsc" }
```

1. The [loader](https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/067ee1f35ac37a7292358073fdfa602cb4e5656f/scripts/install-latest.rsc) detects the architecture. At **Image**, press **Enter** to select the first image that fits. The default is `1` (Full) if enough RAM and storage are available, or `2` (UPX) if only UPX fits. At **Disk number**, press **Enter** for the first eligible drive. `Internal` comes first when it fits, followed by writable ext4 drives such as `usb1-part1`. Enter a different number to override the default. **Enter `0` to cancel.**
2. If the VETH subnet is in use, enter another address and prefix. A blank reply to the address prompt cancels setup. [VETH instructions](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install).
3. Wait for extraction, startup and the DNS check. Keep the drive connected and power on. The loader runs steps 01 and 02. If you already have the files, follow [manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation).

**Skip the menus.** In the same terminal before the command, set `:global uvpn083Package "plain"` or `:global uvpn083Package "upx"` and `:global uvpn083Disk "internal"` or `:global uvpn083Disk "usb1-part1"`. Use the actual `mount-point`. Each setting applies once. Omit a setting to see its menu.

After the readiness checks, the installer enables client DNS redirection and the FakeIP route. Save the installation path and the `Panel from LAN` line. On failure, record the first error and [check the cause](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#install).

### Wait for the installer report

The loader checks sizes and SHA-256 values in GitHub metadata for the TAR and scripts 02–03. It verifies size and SHA-512 for the matching [script 01](https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/289823970507646efc2f4381f0cff321fd561779/scripts/01-install.rsc) and [script 04](https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/289823970507646efc2f4381f0cff321fd561779/scripts/04-uninstall.rsc) before import. Script 01 checks `image-id` after extraction. [Verify files on a computer](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation#download).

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
