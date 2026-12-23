**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Диагностика)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Troubleshoot installation and routing

> **Internet down for everyone?** Stay connected to MikroTik over the LAN and [restore direct access](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#disable). Keep the container running while clients depend on its DNS.

Find your symptom below. If you have an exact error message, search this page for its first few words.

| Symptom | Check |
|---|---|
| Installation stopped | [Installer errors](#install) |
| The disk was reconnected and UvpnC stopped | [Check the volume ID and paths](#disk) |
| Panel or RouterOS access is unavailable | [Container, disk and REST](#panel) |
| Script 02 failed | [Readiness checks](#ready) |
| A site uses the wrong exit | [Client, scenario and path](#route) |
| DNS returns `198.18.x.x` | [FakeIP](#dns) |
| The panel changed but the image did not | [Check the result of a component update](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade#check) |

**Changed the VETH subnet?** In all commands below, replace `172.31.41.2` with the current container IPv4. For an interrupted change, check [VETH recovery](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#recovery) first.

<a name="install"></a>

## Installer errors

Save the first error. Read the message following `Setup failed` before retrying. Do not run the loader on top of a partially created directory.

| Message fragment | Action |
|---|---|
| `Enable container and fetch` | [Check the package and device mode](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik). Verify permissions after physical confirmation. |
| `No suitable target` | Check [requirements](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#choose), free space and write access to ext4. If several drives qualify, select one by number. |
| `Selected disk changed` | Check the mount point and drive connection. Setup never switches to another drive automatically. |
| `free RAM before download` or `Insufficient free RAM for extraction` | Check `free-memory` before downloading. ARMv7 needs 48 MiB for Full or 100 MiB for UPX. ARM64 needs 60 MiB for Full or 120 MiB for UPX. |
| `Setup script SHA-512 mismatch` | Stop and check the [installation command](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#command). The new menu requires the updated script 01. |
| `already exists` or `Extraction still in progress` | Inspect Files, Disks and Containers. Leave the RAM disk intact while extraction runs or its owner is unclear. |
| `VETH setup cancelled` | The address prompt was left blank. [Choose a free subnet](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#install). |
| `VETH change in progress` | Wait for completion or cancel a manual request that has not started yet. |
| `GitHub SHA-256 mismatch or unavailable` or `GitHub size mismatch` | Stop. Check the matching loader and [verify files on a computer](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation). |
| `Target already exists` or `Clean installation only` | Identify the existing image. Back up before using its own removal script. For a running system see [Upgrade](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade). |
| `Could not read` or `Download failed` | Check router time, DNS and HTTPS access to GitHub. Consider manual installation. |
| `No independent upstream DNS` | Set a working external IPv4 resolver outside the router and container. |
| `www-ssl already has address restrictions` | Use the [current command](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#command). Leave the address list intact. |
| `www-ssl is already configured` or a port conflict | Review [service requirements](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik). Preserve your existing management access. |
| `Wrong image` or `Image verification did not complete` | **Do not start the container.** Check architecture, matching scripts and the TAR checksum. |

<a name="disk"></a>

## The container stopped after reconnecting a drive

Keep a separate LAN connection to WinBox. If clients have lost internet access, check [recovery](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#disable). Do not start a fresh install or format the drive.

```routeros
/disk/print detail
/container/print proplist=name,interface,root-dir,mountlists where name="universal-vpn-core"
/container/mounts/print detail where list="uvpn-main"
```

1. Match the drive to the saved `fs-uuid`. Confirm that it is mounted, writable and visible under **Files**.
2. Compare `mount-point` with the prefix of `root-dir` and the data mount source. For example, `usb2-part1` will not satisfy paths that still begin with `usb1-part1`.
3. If the ID matches but the path changed, restore the original mount point for that drive before starting. If the ID differs, identify the correct volume and verify its data first. Do not point the container at an empty directory.
4. Check `universal-vpn/rootfs` and `universal-vpn/data`. Once the paths and volume match, [start the verified container](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#enable) and test DNS from a client. Only re-enable interception if you previously disabled it.

[RouterOS disk and mount point settings](https://manual.mikrotik.com/docs/hardware/disks/).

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

1. Confirm the disk is mounted and the container has the running flag `R`. Manual installs still need [startup and activation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation#start) after script 01.
2. Check the LAN address in the NAT rule. Open it over HTTP on port 19091 from your trusted LAN.
3. If **Check RouterOS** fails, check `www-ssl` on TCP 8443, certificate `uvpn-main-rest` and the allowed source IP, normally `172.31.41.2/32`. Keep REST restricted to the container.

<a name="ready"></a>

## Readiness checks

If the panel and Mihomo did not become ready, check available RAM, disk and the container log. Script 02 waits up to five minutes for the panel. Repeat its status probe from the router.

```routeros
/tool fetch url="http://172.31.41.2:9091/api/lab/status" output=user
```

Expect `status` = `ready`, `panel` = `rust`, `standalone` = `true` and `mihomo_count` = `1`.

For a DNS failure, check the container resolver.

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
- **Reporting a problem.** Include router model, architecture, installation method, scenario and sanitized error. Exclude credentials, subscription URLs, backups and private domains.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Recovery and removal →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal)
