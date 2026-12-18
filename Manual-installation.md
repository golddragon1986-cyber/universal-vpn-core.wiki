[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Ручная-установка) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Install UvpnC 0.8b manually

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Prepare the router](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) · [Automatic installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation)

Use this procedure to choose a disk or download and verify all files on your computer. The router still needs `fetch=yes` and external DNS. For an existing 0.77b installation, see [Upgrade](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade).

## 1. Verify the files

Download [SHA256SUMS](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/SHA256SUMS), all four scripts and **one** TAR from the same [0.8b release](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/tag/v0.8b).

| File | Purpose |
|---|---|
| [01-install.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/01-install.rsc) | Set up the network and verify the image |
| [02-enable-routing.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/02-enable-routing.rsc) | Check readiness and enable client routing |
| [03-disable-routing.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/03-disable-routing.rsc) | Turn off redirection while retaining data |
| [04-uninstall.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/04-uninstall.rsc) | Remove the installation and data with explicit confirmation |

| Architecture | Standard | UPX |
|---|---|---|
| ARMv7 | [armv7.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/universal-vpn-core-armv7.tar) | [armv7-upx.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/universal-vpn-core-armv7-upx.tar) |
| ARM64 with 4 KiB pages | [arm64.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/universal-vpn-core-arm64.tar) | [arm64-upx.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/universal-vpn-core-arm64-upx.tar) |

Run this in PowerShell in the download directory and compare each 64-character hash with the matching filename in SHA256SUMS. Stop on any mismatch.

```powershell
Get-FileHash -Algorithm SHA256 -Path *.tar,*.rsc | Format-List Path,Hash
```

## 2. Prepare persistent storage

In **WinBox → Files**, create an empty `universal-vpn` folder at the root of your chosen ext4 disk. For internal storage use `flash/universal-vpn` if `flash` exists, otherwise `universal-vpn`. Copy the four scripts there. Replace `usb1-part1/universal-vpn` in each command with the actual installation directory.

<a name="files"></a>

## 3. Upload the TAR

![Standard and UPX file locations for ARM64](images/en/files.png)

**Standard.** Put the original TAR beside the scripts. Do not unpack or rename it. Leave 160 MiB free after copying for ARMv7 or 192 MiB for ARM64.

**UPX.** Leave only the scripts in the persistent directory. There must be a single directory containing `01-install.rsc`. Check the [pre-download thresholds](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik). Leave 47 MiB free on disk for ARMv7 or 80 MiB for ARM64 after uploading the scripts.

If `uvpn08ram` is already present, identify its owner before proceeding. Otherwise create a temporary RAM disk.

```routeros
/disk add type=tmpfs slot=uvpn08ram tmpfs-max-size=48M smb-sharing=no media-sharing=no
```

Once it appears in Files, copy only the selected `-upx.tar` to its root. Keep at least 64 MiB free RAM on ARMv7 or 128 MiB on ARM64 after upload. The temporary disk disappears on reboot.

<a name="import"></a>

## 4. Import and verify

To change the default subnet, [set the VETH variables](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install) in the same terminal before importing.

```routeros
/import file-name="usb1-part1/universal-vpn/01-install.rsc"
```

Wait for **Image verified.** The container is stopped with automatic startup enabled. Note the LAN URL. If the image check fails, do not start the container. Internal UPX installations also stop if less than 16 MiB remains after extraction.

<a name="ram"></a>

**UPX only.** Check that extraction is complete and the temporary disk you created contains only your TAR. Then remove that disk.

```routeros
/disk remove [find where slot="uvpn08ram" and type="tmpfs" and mount-point="uvpn08ram"]
```

<a name="start"></a>

## 5. Start and activate

```routeros
/container start [find where name="universal-vpn-core" and interface="uvpn-main-veth"]
/import file-name="usb1-part1/universal-vpn/02-enable-routing.rsc"
```

Wait for `Client IPv4 DNS interception and Fake-IP route enabled.` If readiness fails, [fix the cause](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#ready) and repeat only the second import on the running container.

[Verify the installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#check) · [Quick setup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup)
