[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Диагностика) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Troubleshooting UvpnC 0.8b

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Installation checks](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#check) · [Restore access](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#disable)

If all clients lose connectivity, keep local access to MikroTik and start with [recovery](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#disable). Avoid stopping a working container while clients still depend on its DNS.

The commands below assume the default container address `172.31.41.2`. Substitute the current [VETH IP](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#check) in probes, DNS, access rules and routes. For an interrupted network change, check [VETH recovery](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#recovery) first.

| Symptom | Check |
|---|---|
| Installation stopped | [Installer errors](#install) |
| Panel or RouterOS access is unavailable | [Container, disk and REST](#panel) |
| Script 02 failed | [Readiness checks](#ready) |
| A site uses the wrong exit | [Client, scenario and path](#route) |
| DNS returns `198.18.x.x` | [FakeIP](#dns) |
| Panel 0.8b, image 0.77b | [Expected result after component updates](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade#check) |

<a name="install"></a>

## Installer errors

Save the first error. Read the message following `Setup failed` before retrying. Do not run the loader on top of a partially created directory.

| Message fragment | Action |
|---|---|
| `Enable container and fetch` | [Check the package and device mode](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik). Verify permissions after physical confirmation. |
| `Multiple suitable ext4 disks` | [Choose a disk manually](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation). |
| `UPX needs 96 MiB` or `UPX needs 192 MiB` | Check free RAM before download. ARMv7 requires 96 MiB, ARM64 requires 192 MiB. |
| `uvpn08ram already exists` or `Extraction still in progress` | Inspect Files, Disks and Containers. Leave the RAM disk intact while extraction runs or its owner is unclear. |
| `VETH setup cancelled` | The address prompt was left blank. [Choose a free subnet](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install). |
| `VETH change in progress` | Wait for completion or cancel a manual request that has not started yet. |
| `GitHub SHA-256 mismatch or unavailable` or `GitHub size mismatch` | Stop. Check the matching loader and [verify files on a computer](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation). |
| `Target already exists` or `Clean installation only` | Identify the existing image. Back up before using its own removal script. For stock 0.77b see [Upgrade](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade). |
| `Could not read the v0.8b release` or `Download failed` | Check router time, DNS and HTTPS access to GitHub. Consider manual installation. |
| `No independent upstream DNS` | Set a working external IPv4 resolver outside the router and container. |
| `www-ssl is already configured` or a port conflict | Review [service requirements](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik). Preserve your existing management access. |
| `Wrong image` or `Image verification did not complete` | **Do not start the container.** Check architecture, script version and the TAR checksum. |

<a name="panel"></a>

## Panel or RouterOS access

Run these read-only commands in WinBox.

```routeros
/container/print proplist=name,arch,interface,start-on-boot,memory-current
/disk/print detail
/ip/firewall/nat/print where dst-port=19091
/ip/service/print detail where name=www-ssl
/log/print where topics~"container"
```

Check the mounted disk, running flag `R` and the LAN address in the NAT rule. A manual installation still needs [startup and activation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation#start) after script 01. Use HTTP on port 19091 from the trusted LAN. If **Check RouterOS** fails, check `www-ssl` on TCP 8443, certificate `uvpn-main-rest` and the container's IPv4 restriction, normally `172.31.41.2/32`. Do not open REST to WAN or all LAN clients.

<a name="ready"></a>

## Readiness checks

If the panel and Mihomo did not become ready, check available RAM, disk and the container log. Script 02 waits up to five minutes for the panel. Repeat its status probe from the router.

```routeros
/tool fetch url="http://172.31.41.2:9091/api/lab/status" output=user
```

Look for `status` equal to `ready`, `panel` equal to `rust`, `standalone` equal to `true` and `mihomo_count` equal to `1`. For a DNS failure check the container resolver.

```routeros
:put [:resolve domain-name="example.com" server=172.31.41.2 type=ipv4]
```

Expect an IPv4 address. On timeout check WAN access, time and upstream DNS. After correcting the cause, repeat only [script 02](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#enable) on the running container. If activation rules already exist, inspect [the current state](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#check) first.

<a name="route"></a>

## A working server did not change the public IP

1. In **VPN → Connections** select **All connections**. Confirm that the server is enabled and Mihomo is running.
2. On Overview check the current route and scenario. Apply any intended edits and read the queue result.
3. Look up the actual client IP. Check fixed routes, subnet exceptions, personal DNS and any VPN on the device.
4. Run [Diagnostics](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) for the name and real destination IP. An IP-check site can legitimately go direct under selective routing.
5. For general capture, inspect the service routing tables. Selective FakeIP can work without a general capture table. Partial Telegram coverage and complex rules can keep one active.

```routeros
/routing/table/print where name~"^uvpn-rc-"
/ip/route/print where gateway=172.31.41.2
/routing/rule/print where comment~"^uvpn-main:"
```

Look for `0.0.0.0/0` via the container in a separate `uvpn-rc-…` table. Leave the default gateway in `main` intact. Test a new IPv4 connection from the client. Traffic originating on the router can follow a different route.

<a name="dns"></a>

## DNS returns 198.18.x.x

FakeIP deliberately uses this address range for matching names. Check the active `198.18.0.0/16` route and TCP/UDP 53 redirection. Compare the [panel DNS check](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS#dns) with the client.

```powershell
nslookup example.org
curl.exe -4 -I --max-time 15 https://example.org/
```

Replace the hostname in both commands. Close old connections after changing a scenario. On Windows run `ipconfig /flushdns`. If the browser behaves differently, check its own encrypted DNS settings.

## Other symptoms

- **Disconnects under load.** Compare current and peak cgroup memory, hard limit and out-of-memory kills. [Restore the previous limits](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status#limits).
- **Editor reports a stale configuration.** Wait for queued tasks, reopen the editor and review current values before repeating only missing changes.
- **Port forwarding.** Compare a new incoming connection with a separate outbound request from the same LAN server. [Check rule priority](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Rules-and-logs).
- **Reporting a problem.** Include router model, architecture, RouterOS version, image and panel versions, method, scenario and sanitized error. Exclude credentials, subscription URLs, backups and private domains.
