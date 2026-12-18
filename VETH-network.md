[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сеть-VETH) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Change the container IP, prefix and gateway

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Change a running system](#panel) · [Set the network at installation](#install) · [Recovery](#recovery)

VETH connects UvpnC to a dedicated RouterOS bridge. Move it if the default `172.31.41.0/24` overlaps a network you use. **The panel's LAN address and port 19091 stay the same.** The client LAN and WAN addresses are unchanged. A component upgrade from 0.77b preserves the service addresses.

![The panel URL stays the same while the bridge and container move to a new subnet](images/en/veth-map.png)

## Choose a free subnet

In this example `10.77.88.8/29` has network address `.8` and broadcast address `.15`. Hosts can use `.9` through `.14`. Assign `.9` to the router bridge and `.10` to the container.

- Use a prefix from `/8` through `/30` entirely inside `10.0.0.0/8`, `172.16.0.0/12` or `192.168.0.0/16`.
- Choose two different host addresses in the same subnet. Enter the bridge gateway without a prefix.
- Check LAN and VPN networks, routes, other VETHs, DHCP, pools, ARP and DNS. Validation uses information known to RouterOS. It cannot detect an offline host with no remaining record.

<a name="panel"></a>

## Change a running system

Save [backups](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore), record the current addresses and keep an independent WinBox session open on the LAN. Let queued operations finish and apply or discard the shared draft. **The change restarts the container and temporarily interrupts the panel and VPN.**

1. Under **Quick setup → RouterOS** or **Core status**, find **Container VETH network** and choose **Change network**. A read-only card indicates missing management support. Check the original installation.

![Current network and Change network button](images/en/veth-wizard.png)

2. Enter `10.77.88.10/29` in **Container IPv4 / prefix** and `10.77.88.9` in **RouterOS gateway (IPv4)**. The prefix is required in the panel. To use automatic gateway selection, **clear the existing gateway**. The first usable address is chosen unless it belongs to the container, in which case the second is used.

![VETH editor with a new subnet and gateway](images/en/veth-fields.png)

3. Select **Check network**. If the subnet overlaps your LAN, choose a different subnet. Changing only the last octet within the same conflicting range will not help.

![Example of a conflict with the home LAN](images/en/veth-conflict.png)

4. Review the old and new IP, gateway and subnet. Use **Back** to make corrections. The check is valid for three minutes and the current configuration. If either changes, rerun it. Select **Confirm network change**. The request is separate from the shared draft.

![Review both endpoints and the warning about terminal confirmation](images/en/veth-preview.png)

With an active RouterOS scheduler job, the router checks for requests every ten seconds. Keep the page open and wait. If the panel explicitly requests **terminal confirmation**, as on Home with `scheduler=no`, open the correct router in WinBox and run the displayed command **once** as administrator.

![Terminal confirmation request and cancellation button](images/en/veth-terminal.png)

```routeros
/system script run uvpn-main-veth-change
```

You can cancel a manual request before starting the script. You do not need to enable the scheduler. A missing or invalid worker error is different from a prompt for manual confirmation.

<a name="check"></a>

## Check the result

RouterOS updates the bridge, VETH, container environment, REST restrictions, managed routes, forwarding and filters. It checks panel readiness, a single Mihomo process and authenticated RouterOS access over TLS.

![Successful change and new VETH settings](images/en/veth-ok.png)

Open the previous LAN URL, select **Quick setup → RouterOS → Check RouterOS** and inspect the traffic path. Expect REST on `10.77.88.9` port 8443 and container DNS on `10.77.88.10` port 53 in this example. Check any external monitoring or manual routes that use the former IP.

![Updated service addresses and original panel URL](images/en/veth-topology.png)

```routeros
/interface/veth/print detail where name="uvpn-main-veth"
/ip/address/print where interface="uvpn-main-br"
/ip/route/print where dst-address="198.18.0.0/16"
/ip/firewall/nat/print detail where comment="uvpn-main: routing"
/ip/service/print detail where name=www-ssl
```

The bridge should have `10.77.88.9/29`. REST should permit the container address `10.77.88.10/32` only. With routing enabled the FakeIP route and DNS rules should use `10.77.88.10`. FakeIP still uses `198.18.0.0/16`.

<a name="install"></a>

## Choose the network during installation

Before starting the automatic loader or importing script 01, set these one-time variables in the same router terminal. Use your own free addresses.

```routeros
:global uvpnVethAddress "10.77.88.10/29"
:global uvpnVethGateway "10.77.88.9"
```

Then run **one** [automatic installation command](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation) or [manual import](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation#import). The default pair is `172.31.41.2/24` and `172.31.41.1`. Terminal input without a mask uses `/24`. Omit the gateway for automatic selection.

On conflict, an empty reply to the **container address** prompt cancels installation. An empty **gateway** reply requests automatic selection. For unattended use, `:global uvpnVethNoPrompt true` aborts on conflict. It does not search for an unused subnet.

```text
VETH 10.77.88.10/29 | RouterOS 10.77.88.9 | network 10.77.88.8/29
```

For manual UPX only, [release the RAM disk](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation#ram) after image verification. Then [start and activate](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation#start). The automatic loader handles these steps itself.

<a name="recovery"></a>

## Recover after interruption

Do not change managed rules during the operation. Scripts 02–04 are blocked while a request is unresolved. Use the independent LAN session.

```routeros
/log/print where message~"Universal VPN Core VETH"
/ip/firewall/address-list/print detail where list="uvpn-main-veth-request"
```

- A delayed status after two minutes is not proof of failure. Recheck the existing request rather than creating another one.
- `rollback` means the previous network was restored. Confirm the old values and fix the conflict before retrying.
- After power loss with `running` still recorded, the next worker run attempts recovery. Check `fetch=yes`. In manual mode, if no worker is active, run the same confirmation command once after power returns.
- `recovery` means restoration was not confirmed. Inspect the log, VETH, bridge, REST restrictions and container status before taking further action.

To return to the original addresses after a successful change, repeat the panel procedure with the previous pair if it is free. Restoring a panel backup does not readdress RouterOS.
