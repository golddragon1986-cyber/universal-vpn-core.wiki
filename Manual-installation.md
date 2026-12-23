**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Ручная-установка)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Install from local files

[Downloads](#download)　·　[Upload](#files)　·　[Import](#import)　·　[Start](#start)

Before uploading any files, [enable the Container package and device permissions](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#package), then [select the image](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#choose). You can also select your drive in the [interactive installer](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#command). For a running installation, see [Update](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade).

<a name="download"></a>

## 1. Verify the files

Download the [new script 01](https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/0ea5a7a8db9137c10063ccb03d50b1a79d93d3f1/scripts/01-install.rsc) as `01-install.rsc`. Get scripts 02–04, [SHA256SUMS](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.83b/SHA256SUMS) and **one TAR** from [release 0.83b](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/tag/v0.83b). The original release copy of script 01 expects the old file layout.

| File | Purpose |
|---|---|
| [01-install.rsc](https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/0ea5a7a8db9137c10063ccb03d50b1a79d93d3f1/scripts/01-install.rsc) | Set up networking, install from RAM and remove the temporary disk |
| [02-enable-routing.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.83b/02-enable-routing.rsc) | Check readiness and enable client routing |
| [03-disable-routing.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.83b/03-disable-routing.rsc) | Turn off redirection while retaining data |
| [04-uninstall.rsc](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.83b/04-uninstall.rsc) | Remove the installation and data with explicit confirmation |

| Architecture | Standard | UPX |
|---|---|---|
| ARMv7 | [armv7.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.83b/universal-vpn-core-armv7.tar) | [armv7-upx.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.83b/universal-vpn-core-armv7-upx.tar) |
| ARM64 | [arm64.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.83b/universal-vpn-core-arm64.tar) | [arm64-upx.tar](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.83b/universal-vpn-core-arm64-upx.tar) |

Open PowerShell in your download directory and run the following command.

```powershell
Get-FileHash -Algorithm SHA256 -Path *.tar,*.rsc | Format-List Path,Hash
```

Compare the SHA-256 of script 01 with `8e821f3290f675fd3d7a0f03a5ef34da8feeb37cd67788ab1a6fc7a06847eaf1`. For scripts 02–04 and the TAR use the corresponding entries in `SHA256SUMS`. Stop on any mismatch.

## 2. Prepare persistent storage

> **Using external storage?** Use a writable ext4 drive with stable power. A reconnect can change the mount point. Verify the volume ID (`fs-uuid`) and original path before starting the container. [Storage checks](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#storage).

In **WinBox → Files**, create an empty `universal-vpn` folder at the root of your chosen ext4 disk. For internal storage use `flash/universal-vpn` if `flash` exists, otherwise `universal-vpn`. Copy the four scripts there. Replace `usb1-part1/universal-vpn` in each command with the actual installation directory.

<a name="files"></a>

## 3. Upload the TAR

Check the [requirements for your image](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#choose) before uploading. Full needs 100 MiB free disk space and UPX needs 50 MiB. Both use a temporary disk named `uvpn083ram`. If this name is taken, stop and check its owner.

```routeros
/disk add type=tmpfs slot=uvpn083ram tmpfs-max-size=48M smb-sharing=no media-sharing=no
```

Wait for `uvpn083ram` to appear in **Files**. Upload one matching TAR to its root, without renaming or extracting it. Leave all four scripts in the `universal-vpn` directory on persistent storage. Do not put anything else on the temporary disk.

| Architecture | Image | Free disk after copying scripts | Free RAM after loading TAR |
|---|---|---:|---:|
| ARMv7 and ARM64 | Full | 99 MiB | 64 MiB |
| ARMv7 | UPX | 49 MiB | 64 MiB |
| ARM64 | UPX | 49 MiB | 128 MiB |

UPX on internal storage requires at least 16 MiB free immediately after extraction on both architectures.

<a name="import"></a>

## 4. Import and verify

To change the default subnet, [set the VETH variables](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install) in the same terminal before importing.

```routeros
/import file-name="usb1-part1/universal-vpn/01-install.rsc"
```

Wait for **Image verified.** The container is stopped with automatic startup enabled. Note the LAN URL. If the image check fails, do not start the container. Internal UPX installations also stop if less than 16 MiB remains after extraction.

<a name="ram"></a>

After checking the image, the script removes `uvpn083ram` together with the TAR. If the disk remains, check the terminal and extraction state. Unexpected files prevent cleanup.

<a name="start"></a>

## 5. Start and activate

```routeros
/container start [find where name="universal-vpn-core" and interface="uvpn-main-veth"]
/import file-name="usb1-part1/universal-vpn/02-enable-routing.rsc"
```

Wait for `Client IPv4 DNS interception and Fake-IP route enabled.` If readiness fails, [fix the cause](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#ready) and repeat only the second import on the running container.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[First connection →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup)
