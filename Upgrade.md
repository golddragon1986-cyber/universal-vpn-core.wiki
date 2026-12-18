[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Обновление) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Upgrade UvpnC from 0.77b to 0.8b

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Back up first](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) · [Verify the result](#check) · [Rollback](#rollback)

There are two upgrade paths for a **stock 0.77b installation**. Both were added after the original 0.8b release. The `install-latest.rsc` loader is for [fresh installations](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation) only.

| Goal | Method | Scripts to use afterwards |
|---|---|---|
| Upgrade the panel and Mihomo in place | [Components](#components) | 02–04 from **0.77b** |
| Replace the image, marker and RouterOS scripts too | [Full image migration](#image) | 02–04 from **0.8b** |

Choose one method before you start. The ZIP tool checks for original 0.77b binaries and will reject an installation that already has updated components. For older versions and custom builds, follow the [fresh installation procedure](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#migration).

Save [panel and RouterOS backups](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) on your computer. Connect via a trusted LAN independently of the VPN. Wait for operations and VETH changes to finish. Review and apply or discard any pending draft. VPN and DNS can be interrupted during restarts.

<a name="components"></a>

## Update through Components

This works with standard and UPX builds on ARMv7 and ARM64. Both the router and container need access to GitHub. Allow **64 MiB free RAM** and **64 MiB free disk space** on the container volume, or **18 MiB disk space** for UPX.

1. In **WinBox → New Terminal** run this single line. It downloads and runs the [preparation script](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/ba2f63a54f9a7286fe39980f01ad368eae6a42f1/scripts/prepare-components-08.rsc). Wait for `Ready` and note both short hashes.

```routeros
{ :local r [/tool fetch url="https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/ba2f63a54f9a7286fe39980f01ad368eae6a42f1/scripts/prepare-components-08.rsc" output=user as-value check-certificate=yes]; :if ([:len ($r->"data")]!=8837) do={ :error "Incomplete script" }; :local run [:parse ($r->"data")]; $run }
```

The script identifies the image, stages the matching 0.8b TAR in RAM and verifies SHA-256 for the archive and both binaries. The existing programs keep running during preparation.

2. Open **Components → Локальные обновления** (Local updates) and select **Проверить сборки** (Check builds). Compare both installation button suffixes against the terminal output. Stop if they do not match.
3. **Install Mihomo first**, even if the panel appears above it. Select **Установить** (Install) on the Mihomo row and confirm. Wait for **Сборка запущена** (Build started).
4. Now install **Rust panel**. After it restarts, refresh your browser if needed.

![Staged builds in the Local updates section with hashes next to the Install buttons](images/en/upgrade.png)

*Example from a standard ARM64 image. Use the hashes from your own terminal. Several update controls retain their Russian labels.*

<a name="check"></a>

## Verify the result

On **Overview → System**, check that **Panel** reads **0.8b**. After a component update, **Image** remains **0.77b** or **0.77b-upx**. Mihomo still reports **v1.19.35** because the project patches changed while the upstream version stayed the same.

Check subscriptions, clients and cumulative traffic totals. Run a [trace](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) for a known client and compare it with a new connection. Personal DNS and diagnostics require the matching Mihomo build as well as the new panel.

<a name="image"></a>

## Replace the entire image

Download the [migration ZIP](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/uvpnc-upgrade-0.77b-to-0.8b.zip) and [its checksum](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/uvpnc-upgrade-0.77b-to-0.8b.zip.sha256). Verify SHA-256, extract the archive and open a computer terminal in the directory containing `upgrade.py`.

You need Python 3.10+, administrative SSH and SFTP access, the panel on port 19091 at the router's LAN IPv4, and space for both TARs and an encrypted recovery file. Verify the SSH host key through a trusted channel and make sure it is in `known_hosts`. The tool expects the stock paths and scripts. The data volume is limited to 256 MiB of regular files. [Full tool requirements in Russian](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/main/scripts/upgrade08/README.md).

Replace the address and user below. Run the preflight check first. Without an action flag it does not write to the router.

```sh
python -m pip install -r requirements.txt
python upgrade.py --host 192.168.88.1 --user admin --ask-pass
```

After a successful check, choose a **new local filename** for the encrypted backup. Keep the separate passphrase safe. Leave the terminal open while the migration runs.

```sh
python upgrade.py --host 192.168.88.1 --user admin --ask-pass --apply --backup before-08.uv08
```

After a full migration both the image and panel should be on 0.8b. The tool handles the existing data volume and RouterOS scripts. Do not mount that volume manually in a fresh installation.

<a name="rollback"></a>

## Rollback and recovery

- **Components.** If the new program fails to start, the supervisor attempts to restore its previous build. For a partial upgrade, look for **Вернуть** (Roll back) on the updated component. Remove personal assignments and apply the draft before returning to 0.77b.
- **Full image.** If migration fails before completion, the computer tries to restore the previous installation. After a prolonged SSH outage, restore connectivity and run the recovery command on the same computer, using the same backup, cache and passphrase.

```sh
python upgrade.py --host 192.168.88.1 --user admin --ask-pass --recover --backup before-08.uv08
```

[Release files](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/tag/v0.8b) · [0.77b image scripts](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/v0.8b/version/0.77b/universal-vpn/README.md) · [0.8b image scripts](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal)
