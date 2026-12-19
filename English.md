**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Русский)

# UvpnC user guide

UvpnC runs on your MikroTik router. The web panel lets you choose which devices use the VPN, which destinations go through it and which DNS servers answer their requests.

**[Installation guide for MikroTik →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation)**　·　[Install from latest release](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)　·　[Update](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade)

## Start with your router

| Current state | What to do |
|---|---|
| New router | [Enable RouterOS features](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#package) → [Choose an image](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#choose) → [Install](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest) |
| Internal storage is full | [Prepare an external drive](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#storage) · [Install manually](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation) |
| UvpnC is already running | [Update components or migrate](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade) |
| The panel was updated but the image stayed the same | [Check which scripts to keep](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade#check) |
| Already installed | [Quick setup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup) · [Check the route](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) |

## Set up your network

- **VPN access.** [Add a subscription or server](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Subscriptions-and-connections), [choose a built-in scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios) and [check the actual exit](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics).
- **Individual devices.** [Find a client by IP or DHCP](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS), [assign personal rules](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios) or [check DNS](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS#dns).
- **Exceptions.** [Let one site use your ISP](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Rules-and-logs#example) or [move the container to another subnet](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network).
- **Interface.** [Switch the panel between English and Russian](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Change-language).

## Maintain or recover an installation

[Core status and memory](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status) · [Backup and restore](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) · [Troubleshooting](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting) · [Disable routing or uninstall](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal)

## Read the Overview page

![The current route, active scenario, traffic and system status](images/en/overview.png)

Use **Current scenario** to check the selected route. Under **System**, the **Panel** and **Image** links open the corresponding GitHub releases. The screenshots use sample data.

The **main route** is the exit, such as a VPN server. The **scenario** decides which requests use that exit. If the main route is Direct, choosing a VPN scenario alone will still send traffic directly.

![Which exit each of the four supplied scenarios uses for matched and unmatched traffic](images/en/choice.png)

[Compare scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios) · [Downloads and release notes](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)
