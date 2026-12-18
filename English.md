**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Русский)

# UvpnC 0.8b user guide

UvpnC runs on your MikroTik router. The web panel lets you choose which devices use the VPN, which destinations go through it and which DNS servers answer their requests.

## Start with your router

| Current state | What to do |
|---|---|
| No installation yet | [Check compatibility](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) → [Install from GitHub](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation) → [Connect a server](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup) |
| Files downloaded on a computer | [Verify the files and install manually](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Manual-installation) |
| Stock 0.77b is running | [Update components or replace the image](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade) |
| Panel shows 0.8b, image shows 0.77b | [Check which scripts to keep](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade#check) |

## Set up your network

- **VPN access.** [Add a subscription or server](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Subscriptions-and-connections), [choose a built-in scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios) and [check the actual exit](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics).
- **Individual devices.** [Find a client by IP or DHCP](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS), [assign personal rules](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios) or [check DNS](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS#dns).
- **Exceptions.** [Let one site use your ISP](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Rules-and-logs#example) or [move the container to another subnet](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network).
- **Interface.** [Switch the panel between English and Russian](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Change-language).

## Maintain or recover an installation

[Core status and memory](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status) · [Backup and restore](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) · [Troubleshooting](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting) · [Disable routing or uninstall](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal)

## Read the Overview page

![Overview shows the active route, current scenario, system version and usage](images/en/overview.png)

Check **Current scenario** for the selected route and **System** for the image and panel versions. The screenshots use sample data. Your addresses, subscriptions and traffic will differ.

The **main route** is the exit, such as a VPN server. The **scenario** decides which requests use that exit. If the main route is Direct, choosing a VPN scenario alone will still send traffic directly.

![Which exit each of the four supplied scenarios uses for matched and unmatched traffic](images/en/choice.png)

[Compare the four scenarios with examples](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios) · [Download 0.8b](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/tag/v0.8b) · [Release notes](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.8b/version/0.8b/universal-vpn/CHANGELOG.md)
