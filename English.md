**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Русский)

# UvpnC on MikroTik

**Universal VPN Core** runs Mihomo in a RouterOS container. Add your VPN subscription or server once. From the web panel you can route an entire network, a single device or just a few sites through the VPN.

**[Install UvpnC →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation)**　·　[Quick setup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup)　·　[Check a route](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics)　·　[Panel language](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Change-language)

![The same site opens through Helsinki on a laptop and directly through the ISP on a TV](images/en/lan-routing.png)

<a name="start"></a>

## From a new router to your first connection

1. **Check the router.** Run the [WinBox check](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#preflight) for ARMv7 or ARM64. Compare [standard and UPX images](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#choose) and [estimate RAM for your devices](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#ram-chart).
2. **Install the container.** Follow the [RouterOS checklist](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik), back up your settings and run the [fresh-install command](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#command). Select the image and drive by number. Choose [manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation) to check the files on your computer.
3. **Connect your VPN.** Open the address printed by the installer. In [Quick setup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup#vpn), [add a subscription or server](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Subscriptions-and-connections), test the connection and enable it. Select the server as the **Main route**, choose a [scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios) and apply.
4. **Verify the result.** Open a site on the test device. Go to [Diagnostics → Active connections](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics#monitor), find the device by IP and select **Path**. Check the rule and the server that handled the request.

<details>
<summary><strong>Find the current route, traffic and memory usage on Overview</strong></summary>

![Overview with a selected VPN server, scenario and resource charts](images/en/overview.png)

**Current scenario** shows the main route and the rules in use. If the route is `DIRECT`, select a VPN server first. **Router load** shows CPU, router RAM and container RAM. [Read the memory figures](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status).

</details>

<a name="example"></a>

## Why the laptop and TV take different routes

In the example above, both devices have **Helsinki** as their main route. The **scenario** decides when to use it. Try a site outside the block lists.

![Client settings showing Helsinki for both devices and a different scenario for each](images/en/personal-table.png)

- **Laptop · `192.168.88.35`.** Its [personal scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios) sends all external traffic through the VPN. The site sees the Helsinki exit address.
- **TV · `192.168.88.45`.** It inherits [Blocked sites via VPN](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#blocked). The site is outside the lists, so the TV reaches it through your ISP.

Want to compare two devices before opening the site? In [Packet tracer](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics#trace), keep the destination fixed and change only the client IP. The tracer evaluates the rules without contacting the site.

<details>
<summary><strong>Compare the four built-in scenarios</strong></summary>

![How the four built-in scenarios route a request when a rule matches or misses](images/en/choice.png)

[All traffic](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#all) · [Blocked sites](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#blocked) · [All except Russia](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#outside-ru) · [Allow lists](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#whitelist)

</details>

## More ways to configure your network

| Task | Guide |
|---|---|
| Give a device its own route or DNS | [Find it in DHCP](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS#dhcp) · [Check its DNS policy](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS#dns) |
| Open one site directly | [Find the matching rule](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Rules-and-logs#match) · [Add an exception](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Rules-and-logs#example) |
| The container subnet overlaps your LAN | [Change the VETH subnet](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network) |
| Internal storage is full | [Prepare an external drive](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#storage) |
| Traffic takes an unexpected route | [Trace the request](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) · [Inspect the connection log](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Rules-and-logs#logs) |

## Maintenance and recovery

[Backup and restore](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) · [Update UvpnC](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade) · [Core status and RAM](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status) · [Troubleshooting](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting) · [Restore direct access](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#disable) · [Uninstall](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#uninstall)
