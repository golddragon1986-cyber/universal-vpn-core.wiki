**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Установка)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Install from GitHub

**[Install UvpnC → Latest release](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)**

[Choose an image](#choose)　·　[Command](#command)　·　[Verify](#check)

Use this page for a **new installation**. If UvpnC is running, follow [Update UvpnC](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade) instead. The download link above always opens the latest release on GitHub.

> Save your [backups](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) and keep WinBox open over the LAN. The installer redirects client DNS and enables routing after its startup checks.

<a name="choose"></a>

## 1. Choose a package

| Package | Free resources before download | Storage selection |
|---|---|---|
| Standard | 256 MiB disk for ARMv7 or 320 MiB for ARM64 | Prefers a writable external ext4 disk |
| UPX on ARMv7 | 48 MiB disk and 96 MiB RAM | Prefers internal storage |
| UPX on ARM64 | 81 MiB disk and 192 MiB RAM | Prefers internal storage |

The standard image prefers external ext4 storage. UPX uses a temporary RAM disk for the TAR. For a particular drive use [manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation). Check requirements in the release before starting.

<a name="command"></a>

## 2. Get the command from GitHub

1. [Check your router](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik). Leave the target path `universal-vpn` free. If `172.31.41.0/24` is in use, [choose a VETH subnet](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install) first.
2. Open the **[latest release](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)**. Find **Fresh installation** or **Чистая установка**. Skip the upgrade command at the top if setting up a new container.
3. Copy **one complete line** for either **Standard** (Обычный образ) or **UPX**, including its braces. Paste it into **WinBox → New Terminal** on the router.
4. The loader detects the architecture. If it reports a network conflict, choose a free subnet. An empty container address cancels installation.

Use the command exactly as published. The loader, filenames and temporary disk must match the release. [Download the full instructions](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/README.md).

## 3. Wait for completion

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
