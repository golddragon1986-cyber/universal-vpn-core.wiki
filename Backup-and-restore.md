[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Резервная-копия) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Backup and restore

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Upgrade from 0.77b](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade) · [Recovery](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal)

Before replacing an installation, save a **portable panel backup** and a separate **RouterOS backup** on your computer. Record [VETH addresses](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network), [memory limits](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status#limits), client assignments and custom rules. Keep the previous image and scripts.

## Choose a backup

| Type | When to use it | Requirements |
|---|---|---|
| Portable, password protected | Migration, disk replacement or reinstall | Password, compatible clients and all required MRS rule files |
| Current volume only | Restore settings on the original volume | Original volume key, profiles and MRS files. The JSON alone is insufficient after removal. |

Only applied settings are exported. The portable copy contains subscriptions, connections, scenario settings, DNS, rules, client policies, load balancers and tasks. RouterOS configuration, installation images and optional VPN programs are separate.

## Download a portable backup

1. Open the panel on a trusted LAN. If you want the current working state, leave the draft unapplied. To include edits, review the entire draft before applying it.
2. Go to **Backup** and choose the portable password-protected type.
3. Enter a separate password at least 12 characters long twice. Store it separately. The panel cannot recover a lost password.
4. Leave **Include active MRS files** selected. Click **Download backup** and check for `uvpnc-rust-portable-….json` in your browser downloads.

![Portable backup with password and active MRS rule files](images/en/backup.png)

If the panel warns about legacy profiles tied to the original volume, keep the provider details so you can recreate them. If the archive exceeds 8 MiB, retry without MRS only if you can supply the same rule files on the destination volume.

## Restore a panel backup

1. Back up the current destination first. Resolve any pending draft and check that required clients and excluded rule files are present.
2. Under **Restore** choose a JSON file up to 12 MiB. Enter the portable password if prompted. Select **Load into draft**.
3. Verify the main route, scenario, client addresses and DNS. Compare the changes with RouterOS. Discard the draft if anything is wrong.
4. Apply the reviewed draft and check the queue. Open a new site from one device and [verify its route](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics).

![Restore a JSON file into the shared draft](images/en/restore.png)

To check readability without changing active routing, load the file into a clean draft on a compatible panel, inspect it and discard the draft. This tests decryption and loading only.

## Legacy Python panel 0.7.3

A version 2 backup supports a partial import of new HTTPS subscriptions and ordinary Mihomo connections. Select the old file, inspect its contents and counts, add compatible entries to the draft and apply. The file can include unencrypted credentials. Use only a trusted LAN.

Imported connections remain disabled. Subscription automation stays off. Recreate profiles, scenarios, rules, DNS, tasks and scripts. System files are excluded.
