**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Ручная-установка)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Install from local files

[Downloads](#download)　·　[Upload](#files)　·　[Import](#import)　·　[Start](#start)

Before uploading any files, [enable the Container package and device permissions](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#package), then [select the image](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#choose). Use this method to choose the exact disk or verify the files yourself. For a running installation, see [Update](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade).

<a name="download"></a>

## 1. Verify the files

Open the **[latest release](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)** and download [SHA256SUMS](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/SHA256SUMS), the four scripts and **one** TAR. For a consistent set, take all the files from the same **Assets** list.

| File | Purpose |
|---|---|
| [01-install.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/01-install.rsc) | Set up the network and verify the image |
| [02-enable-routing.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/02-enable-routing.rsc) | Check readiness and enable client routing |
| [03-disable-routing.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/03-disable-routing.rsc) | Turn off redirection while retaining data |
| [04-uninstall.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/04-uninstall.rsc) | Remove the installation and data with explicit confirmation |

| Architecture | Standard | UPX |
|---|---|---|
| ARMv7 | [armv7.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/universal-vpn-core-armv7.tar) | [armv7-upx.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/universal-vpn-core-armv7-upx.tar) |
| ARM64 | [arm64.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/universal-vpn-core-arm64.tar) | [arm64-upx.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/universal-vpn-core-arm64-upx.tar) |

Run this in PowerShell in the download directory and compare each 64-character hash with the matching filename in SHA256SUMS. Stop on any mismatch.

```powershell
Get-FileHash -Algorithm SHA256 -Path *.tar,*.rsc | Format-List Path,Hash
```

## 2. Prepare persistent storage

> **Using external storage?** Use a writable ext4 drive with stable power. A reconnect can change the mount point. Verify the volume ID (`fs-uuid`) and original path before starting the container. [Storage checks](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#storage).

In **WinBox → Files**, create an empty `universal-vpn` folder at the root of your chosen ext4 disk. For internal storage use `flash/universal-vpn` if `flash` exists, otherwise `universal-vpn`. Copy the four scripts there. Replace `usb1-part1/universal-vpn` in each command with the actual installation directory.

<a name="files"></a>

## 3. Upload the TAR

For the installed system, [plan for 50 MiB with UPX or 100 MiB with a standard image](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#choose). Both estimates include 15 MiB for subscription data and logs. Set aside extra disk space for [Xray and sing-box](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#extra-clients). The free-space checks below apply during installation. Also [check RAM at startup and under load](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#ram).

![Standard and UPX file locations for ARM64](images/en/files.png)

**Standard.** Put the original TAR beside the scripts. Do not unpack or rename it. Leave 160 MiB free after copying for ARMv7 or 192 MiB for ARM64.

**UPX.** Leave only the scripts in the persistent directory. There must be a single directory containing `01-install.rsc`. Check the [pre-download thresholds](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik). Leave 47 MiB free on disk for ARMv7 or 80 MiB for ARM64 after uploading the scripts.

For UPX, [download the installation instructions](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/README.md) with the other files. Under **Manual installation** use the exact `/disk add` command supplied there. If that disk name already exists, identify its owner before continuing.

Wait for the temporary disk to appear in **Files**. Upload only the selected `-upx.tar` to its root. Leave at least 64 MiB free RAM on ARMv7 or 128 MiB on ARM64. The temporary disk disappears on reboot.

<a name="import"></a>

## 4. Import and verify

To change the default subnet, [set the VETH variables](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install) in the same terminal before importing.

```routeros
/import file-name="usb1-part1/universal-vpn/01-install.rsc"
```

Wait for **Image verified.** The container is stopped with automatic startup enabled. Note the LAN URL. If the image check fails, do not start the container. Internal UPX installations also stop if less than 16 MiB remains after extraction.

<a name="ram"></a>

**UPX only.** After `Image verified.` confirm extraction has finished and the temporary disk contains only your TAR. Use the `/disk remove` line in the manual installation instructions from the same package. Leave other disks untouched.

<a name="start"></a>

## 5. Start and activate

```routeros
/container start [find where name="universal-vpn-core" and interface="uvpn-main-veth"]
/import file-name="usb1-part1/universal-vpn/02-enable-routing.rsc"
```

Wait for `Client IPv4 DNS interception and Fake-IP route enabled.` If readiness fails, [fix the cause](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#ready) and repeat only the second import on the running container.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[First connection →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup)
