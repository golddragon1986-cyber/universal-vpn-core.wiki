**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Резервная-копия)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Back up and restore your settings

[Save a copy](#download)　·　[Restore](#restore)　·　[Legacy imports](#legacy)

Before you replace a disk or reinstall UvpnC, save **two files** on your computer.

1. A [RouterOS backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Prepare-MikroTik) for the router configuration.
2. A **portable panel backup** for VPN subscriptions, connections, rules, DNS, client policies and tasks.

Store the password separately. Record [VETH addresses](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network) and [memory limits](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status#limits), and keep the previous image and scripts.

## Choose a backup

| Type | When to use it | Requirements |
|---|---|---|
| Portable, password protected | Migration, disk replacement or reinstall | Password, compatible clients and all required MRS rule files |
| Current volume only | Restore settings on the original volume | Original volume key, profiles and MRS files. The JSON alone is insufficient after removal. |

The panel exports **applied settings only**. Pending edits, installation images, optional programs and the complete RouterOS configuration are outside this backup.

<a name="download"></a>

## Download a portable backup

1. Open the panel on a trusted LAN. If you want the current working state, leave the draft unapplied. To include edits, review the entire draft before applying it.
2. Go to **Backup** and choose the portable password-protected type.
3. Enter a separate password at least 12 characters long twice. Store it separately. The panel cannot recover a lost password.
4. Leave **Include active MRS files** selected. Click **Download backup** and check for `uvpnc-rust-portable-….json` in your browser downloads.

![Portable backup with password and active MRS rule files](images/en/backup.png)

If the panel warns about legacy profiles tied to the original volume, keep the provider details so you can recreate them. If the archive exceeds 8 MiB, retry without MRS only if you can supply the same rule files on the destination volume.

<a name="restore"></a>

## Restore a panel backup

1. Back up the current destination first. Resolve any pending draft and check that required clients and excluded rule files are present.
2. Under **Restore** choose a JSON file up to 12 MiB. Enter the portable password if prompted. Select **Load into draft**.
3. Verify the main route, scenario, client addresses and DNS. Compare the changes with RouterOS. Discard the draft if anything is wrong.
4. Apply the reviewed draft and check the queue. Open a new site from one device and [verify its route](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics).

<details>
<summary>See the restore form</summary>

![Restore a JSON file into the shared draft](images/en/restore.png)

</details>

**Test the password without switching the network.** Start with an empty draft on a compatible panel, load the backup and inspect the result. Discard that draft without applying it. This verifies that the file can be read. You still need a live connection test after an actual restore.

<a name="legacy"></a>

## Import a legacy Python panel backup

A compatible settings and database backup supports a partial import of new HTTPS subscriptions and ordinary Mihomo connections. Select the old file, inspect its contents and counts, add compatible entries to the draft and apply. The file can include unencrypted credentials. Use only a trusted LAN.

Imported connections remain disabled. Subscription automation stays off. Recreate profiles, scenarios, rules, DNS, tasks and scripts. System files are excluded.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Recovery and removal →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal)
