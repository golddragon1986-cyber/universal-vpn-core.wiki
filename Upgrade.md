**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Обновление)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Upgrade from 0.77b to 0.8b

[Components](#components)　·　[Verify](#check)　·　[Full migration](#image)　·　[Rollback](#rollback)

**Use Components** to keep your current image, settings, subscriptions and traffic totals. Choose the ZIP tool only if you also want to replace the image and RouterOS scripts.

| Goal | Method | Scripts to use afterwards |
|---|---|---|
| Upgrade the panel and Mihomo in place | [Components](#components) | 02–04 from **0.77b** |
| Replace the image, marker and RouterOS scripts too | [Full image migration](#image) | 02–04 from **0.8b** |

> **Choose one method before starting.** The ZIP tool checks for original 0.77b files and will reject components you have already updated. For older or custom builds see [migration options](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#migration). Never run `install-latest.rsc` to upgrade.

## Before you start

- Save [panel and RouterOS backups](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) on your computer.
- Connect directly over the LAN. Restarting components can interrupt both VPN and DNS.
- Wait for queued tasks and VETH changes to finish. Review and apply or discard the shared draft.

<a name="components"></a>

## Method 1. Update through Components

Works on ARMv7 and ARM64. Both the router and container need GitHub access. Check free space on the disk that holds the container.

| Image | Free RAM | Free disk space |
|---|---:|---:|
| Standard | 64 MiB | 64 MiB |
| UPX | 64 MiB | 18 MiB |

### Prepare the two files

In **WinBox → New Terminal**, run the entire line once. Wait for `Ready` and write down both short hashes.

```routeros
{ :local r [/tool fetch url="https://raw.githubusercontent.com/golddragon1986-cyber/universal-vpn-core/ba2f63a54f9a7286fe39980f01ad368eae6a42f1/scripts/prepare-components-08.rsc" output=user as-value check-certificate=yes]; :if ([:len ($r->"data")]!=8837) do={ :error "Incomplete script" }; :local run [:parse ($r->"data")]; $run }
```

The [preparation script](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/ba2f63a54f9a7286fe39980f01ad368eae6a42f1/scripts/prepare-components-08.rsc) identifies the image, downloads its matching TAR to RAM and checks SHA-256 for the archive and both programs. The current programs keep running.

### Install Mihomo first, then the panel

1. Open **Components → Локальные обновления** (Local updates) and select **Проверить сборки** (Check builds). Compare both installation button suffixes against the terminal output. Stop if they do not match.
2. **Install Mihomo first**, even if the panel appears above it. Select **Установить** (Install) on the Mihomo row and confirm. Wait for **Сборка запущена** (Build started).
3. Now install **Rust panel**. After it restarts, refresh your browser if needed.

![Staged builds in the Local updates section with hashes next to the Install buttons](images/en/upgrade.png)

*Example from a standard ARM64 image. Use the hashes from your own terminal. Several update controls retain their Russian labels.*

<a name="check"></a>

## Verify the result

Open **Overview → System**. The two version numbers tell you which scripts to keep.

| Method | Panel | Image | Scripts 02–04 |
|---|---|---|---|
| Components | 0.8b | 0.77b or 0.77b-upx | 0.77b |
| Full migration | 0.8b | 0.8b or 0.8b-upx | 0.8b |

Mihomo still reports **v1.19.35**. The project patches changed while the upstream version stayed the same.

Check subscriptions, clients and cumulative traffic totals. Run a [trace](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) for a known client and compare it with a new connection. Personal DNS and diagnostics require the matching Mihomo build as well as the new panel.

<a name="image"></a>

## Method 2. Replace the entire image

Download the [migration ZIP](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/uvpnc-upgrade-0.77b-to-0.8b.zip) and [checksum](https://github.com/golddragon1986-cyber/universal-vpn-core/releases/download/v0.8b/uvpnc-upgrade-0.77b-to-0.8b.zip.sha256). Verify SHA-256 and open a terminal in the extracted folder containing `upgrade.py`.

- Use Python 3.10 or later. Leave space on the computer for two TAR files and the encrypted backup.
- Use administrative SSH and SFTP access. Verify the router host key and store it in `known_hosts`. The panel must be reachable on the same IPv4 address, port 19091.
- The tool expects the stock paths and scripts. The data volume is limited to 256 MiB of regular files. [Full tool requirements in Russian](https://github.com/golddragon1986-cyber/universal-vpn-core/blob/main/scripts/upgrade08/README.md).

**Check first.** Replace the example address and user. This check makes no changes to the router.

```sh
python -m pip install -r requirements.txt
python upgrade.py --host 192.168.88.1 --user admin --ask-pass
```

**Start migration** only after a successful check. Choose a new backup filename and a separate passphrase. Keep the terminal open.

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

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Trace a route →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics)
