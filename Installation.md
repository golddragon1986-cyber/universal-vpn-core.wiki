[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Install UvpnC 0.8b from GitHub

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Router checklist](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) · [Manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation) · [Uninstall](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal)

For a **fresh installation only**. To keep a stock 0.77b installation, follow [Upgrade](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade). Check the [router, network and disk](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) first. The automatic loader creates `universal-vpn`, so the directory must not already exist. Check other disks for old files and make sure `uvpn-install-08.rsc` is free.

> The installer changes RouterOS settings, starts the container and enables IPv4 DNS redirection and the FakeIP route after readiness checks. Use a separate LAN connection for administration.

## 1. Choose a package

| Package | Free resources before download | Storage selection |
|---|---|---|
| Standard | 256 MiB disk for ARMv7 or 320 MiB for ARM64 | Prefers a writable external ext4 disk |
| UPX on ARMv7 | 48 MiB disk and 96 MiB RAM | Prefers internal storage |
| UPX on ARM64 | 81 MiB disk and 192 MiB RAM | Prefers internal storage |

If more than one suitable disk is available and the loader cannot choose, use [manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation). UPX stores the TAR temporarily on `uvpn08ram`. Keep this name free. The extracted image and data stay on persistent storage.

## 2. Run one command

The default container IP is `172.31.41.2/24` with gateway `172.31.41.1`. For a different subnet [set the VETH variables](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install) in the same terminal first. The loader detects your architecture.

In **WinBox → New Terminal** paste **one complete line**, including the braces.

### Standard image

```routeros
{ :global uvpn08Package "plain"; /tool fetch url="https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/v0.8b/scripts/install-latest.rsc" dst-path="uvpn-install-08.rsc" check-certificate=yes; /import file-name="uvpn-install-08.rsc" }
```

### UPX image

```routeros
{ :global uvpn08Package "upx"; /tool fetch url="https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/v0.8b/scripts/install-latest.rsc" dst-path="uvpn-install-08.rsc" check-certificate=yes; /import file-name="uvpn-install-08.rsc" }
```

## 3. Wait for completion

The loader checks the GitHub asset digests and sizes against the release values. After download it checks file sizes on the disk. Script 01 verifies the extracted image ID. To calculate SHA-256 directly over the files, use [manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation).

| Message | Meaning |
|---|---|
| `Waiting for container extraction...` | Allow up to 15 minutes. Keep the disk connected. |
| `Image verified.` | The image ID matched and automatic startup is enabled. The loader continues on its own. |
| `Waiting for the Rust panel and Mihomo...` | Checks the panel and one Mihomo process for up to five minutes. |
| `Checking DNS at 172.31.41.2...` | Checks an IPv4 response for `example.com` at the selected container address for up to one minute. |
| `Client IPv4 DNS interception and Fake-IP route enabled.` | Client routing is enabled. |

Example output for a router at `192.168.88.1` and a USB disk.

```text
Universal VPN Core v0.8b installed in usb1-part1/universal-vpn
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

[Change language](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Change-language) · [Connect a VPN](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup) · [Choose a scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios)
