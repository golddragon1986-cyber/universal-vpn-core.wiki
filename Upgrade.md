**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Обновление)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Update the panel and Mihomo

**[Open the latest release and check compatibility](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest)**

[Components](#components)　·　[Verify](#check)　·　[Replace the image](#image)　·　[Rollback](#rollback)

If UvpnC is already running, read the upgrade section of the release notes first. It identifies supported installations, any intermediate steps and which components to replace.

> **Do not run the fresh installer on an existing container.** It expects a new data directory.

## Before you start

1. Save [panel and RouterOS backups](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) on your computer.
2. On **Overview → System**, record the **Panel** and **Image** entries. Keep the installation path.
3. Connect over the LAN independently of the VPN. Wait for the queue and any VETH change to finish. Review and apply or discard the shared draft.
4. Check disk space, free RAM and GitHub access against the [release instructions](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest/download/README.md).

<a name="components"></a>

## Update through Components

Follow the method specified for your installation.

- **Update from GitHub.** In **Components**, check for available builds. Select a compatible Universal VPN Core build in the **Panel** or **Mihomo** row. Review its release notes, then select **Update**.
- **Prepare files in the terminal.** If the release requires this step, copy its upgrade command from the [latest release](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/latest) into **WinBox → New Terminal**. Wait for successful preparation and compare the hashes if shown. In the panel, select the prepared build and choose **Install**. Some installations list these files under **Local updates → Check builds**.

![Components with a prepared panel build and the separate Mihomo row](images/en/upgrade.png)

**If the release calls for a panel-only update, leave Mihomo running.** If it calls for both components, follow the order in the release notes and wait for each operation to finish. Restarting the core interrupts VPN connections.

<a name="check"></a>

## Verify the result

| Where to check | Expected result |
|---|---|
| **Overview → System** | The updated component appears. **Image** stays unchanged after a panel-only update. |
| **VPN** and **Clients** | Subscriptions, servers and personal assignments are present. |
| **Diagnostics → Active connections** | A new request from a LAN device follows the [expected route](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics#monitor). |

Keep the routing and removal scripts that came with the **installed image**. A panel update does not replace them.

<a name="image"></a>

## Replace the entire image

If the release requires a full image change, check whether a migration tool supports your current installation. Use the tool, images and checksums from the specified package. A tool that checks original files may reject a system with modified components.

If there is no supported upgrade path, follow the [reinstallation procedure](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#migration). Do not manually attach an old volume to a clean installation.

<a name="rollback"></a>

## Recover after an interruption

- **A component failed to start.** Allow automatic recovery to finish, then check **Components**. If available, **Restore** applies to the selected component only.
- **An image migration stopped.** Keep the recovery file, log and passphrase. Use the recovery instructions for [the release](https://github.com/golddragon1986-cyber/universal-vpn-core/releases) that supplied the migration tool. Do not start a fresh installation on top of a failed migration.

If the previous build does not support personal assignments, clear them and apply the draft before rolling back.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Trace a route →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics)
