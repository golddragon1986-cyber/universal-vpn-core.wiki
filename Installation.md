**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Install from GitHub

[Choose an image](#choose)　·　[Command](#command)　·　[Verify](#check)

Use this method for a **new 0.81b installation**. The router downloads the image, verifies it and starts the container. For an existing installation, do not run the clean installer: check the panel update requirements in the [0.81b release notes](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/tag/v0.81b).

[Full 0.81b guide](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.81b/README.md#install)


> Save your [backups](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) and keep WinBox open over the LAN. The installer redirects client DNS and enables routing after its startup checks.

<a name="choose"></a>

## 1. Choose a package

| Package | Free resources before download | Storage selection |
|---|---|---|
| Standard | 256 MiB disk for ARMv7 or 320 MiB for ARM64 | Prefers a writable external ext4 disk |
| UPX on ARMv7 | 48 MiB disk and 96 MiB RAM | Prefers internal storage |
| UPX on ARM64 | 81 MiB disk and 192 MiB RAM | Prefers internal storage |

If more than one suitable disk is available and the loader cannot choose, use [manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.81b/version/0.81b/universal-vpn/README.md). UPX stores the TAR temporarily on `uvpn081ram`. Keep this name free. The extracted image and data stay on persistent storage.

<a name="command"></a>

## 2. Run one command

[Check the router](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik). The target directory `universal-vpn` must not exist. Keep `uvpn-install-081.rsc` free. If the default subnet `172.31.41.0/24` overlaps your network, [choose a VETH subnet](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install) first. The installer detects your architecture.

In **WinBox → New Terminal** paste **one complete line**, including the braces.

### Standard image

```routeros
{ :global uvpn081Package "plain"; /tool fetch url="https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/v0.81b/scripts/install-latest.rsc" dst-path="uvpn-install-081.rsc" check-certificate=yes; /import file-name="uvpn-install-081.rsc" }
```

### UPX image

```routeros
{ :global uvpn081Package "upx"; /tool fetch url="https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/v0.81b/scripts/install-latest.rsc" dst-path="uvpn-install-081.rsc" check-certificate=yes; /import file-name="uvpn-install-081.rsc" }
```


<details>
<summary>Clean install commands for 0.8b (archive)</summary>

```routeros
{ :global uvpn08Package "plain"; /tool fetch url="https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/v0.8b/scripts/install-latest.rsc" dst-path="uvpn-install-08.rsc" check-certificate=yes; /import file-name="uvpn-install-08.rsc" }
```

```routeros
{ :global uvpn08Package "upx"; /tool fetch url="https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/v0.8b/scripts/install-latest.rsc" dst-path="uvpn-install-08.rsc" check-certificate=yes; /import file-name="uvpn-install-08.rsc" }
```

</details>

## 3. Wait for completion

The loader checks the GitHub asset digests and sizes against the release values. After download it checks file sizes on the disk. Script 01 verifies the extracted image ID. To calculate SHA-256 directly over the files, use [manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.81b/version/0.81b/universal-vpn/README.md).

| Message | Meaning |
|---|---|
| `Waiting for container extraction...` | Allow up to 15 minutes. Keep the disk connected. |
| `Image verified.` | The image ID matched and automatic startup is enabled. The loader continues on its own. |
| `Waiting for the Rust panel and Mihomo...` | Checks the panel and one Mihomo process for up to five minutes. |
| `Checking DNS at 172.31.41.2...` | Checks an IPv4 response for `example.com` at the selected container address for up to one minute. |
| `Client IPv4 DNS interception and Fake-IP route enabled.` | Client routing is enabled. |

Example output for a router at `192.168.88.1` and a USB disk.

```text
Universal VPN Core v0.81b installed in usb1-part1/universal-vpn
Panel from LAN: http://192.168.88.1:19091/
```

Keep the path and URL from your own report. If the operation stops, save the first error and [diagnose it](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting) before retrying.

<a name="check"></a>

## Check the installation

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
