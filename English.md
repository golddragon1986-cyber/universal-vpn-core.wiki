[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Home) · **English**

# UvpnC 0.8b for MikroTik

Universal VPN Core runs Mihomo in a container on MikroTik RouterOS. Route an entire network, one device or selected sites through a VPN. This guide covers **RouterOS 7.25.x on ARMv7 and ARM64**.

**[Upgrade from 0.77b](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade) · [Start a new installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) · [Quick setup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup) · [Change language](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Change-language)**

> **Already running stock 0.77b?** You can update Mihomo and the panel without removing the container. After a [component upgrade](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade), the panel shows 0.8b while the image stays on 0.77b. For older or custom images see [migration options](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#migration).

![Overview with a VPN route, a scenario and system versions](images/en/overview.png)

*The Current scenario card shows Home · Helsinki as the main route. The System card below it lists the panel and image versions. A new installation starts with DIRECT and no subscriptions.*

## Find a guide

| What you want to do | Guide |
|---|---|
| Keep settings while upgrading | [Upgrade and rollback](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade) |
| Check architecture, RAM, storage and RouterOS settings | [Prepare your MikroTik](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) |
| Download directly from GitHub on the router | [Automatic installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation) |
| Pick a disk or verify downloaded files on a computer | [Manual installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation) |
| Connect a server and test your first request | [Quick setup in seven steps](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup) |
| Import a subscription, a URI or a file | [Subscriptions and connections](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Subscriptions-and-connections) |
| Set a route, DNS or an exception for a device | [Clients and DNS](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS) · [Personal scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios) |
| Change the container IP, prefix or gateway | [VETH network](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network) |
| Read memory usage, adjust limits or check counters | [Core status and memory](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status) |
| See which rule and server handled a request | [Packet tracer and active connections](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) · [Rules and logs](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Rules-and-logs) |
| Save or restore settings | [Backup and restore](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) |
| Resolve an error, disable routing or uninstall | [Troubleshooting](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting) · [Recovery](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal) |

## Pick a scenario

The **Main route** chooses a server or a load balancer. The **Scenario** decides which requests use it. If the main route is DIRECT, selecting a scenario alone will not connect you to a VPN.

![How the four built-in scenarios route a matching and a non-matching request](images/en/choice.png)

[All traffic via VPN](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#all) · [Blocked sites](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#blocked) · [All except Russia](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#outside-ru) · [Allow lists](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios#whitelist)

Screenshots use sample data. Replace the addresses and subscriptions with your own. Some labels in the English interface remain in Russian.

[Release files](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/tag/v0.8b) · [Checksums](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/SHA256SUMS) · [Release notes in Russian](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.8b/version/0.8b/universal-vpn/CHANGELOG.md)
