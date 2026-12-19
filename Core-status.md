**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Состояние-ядра)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Read memory usage and set limits

Open **System → Core status**. To size a memory limit, check **Container RAM (cgroup)** and its peak. The Overview graph shows a different measurement, the memory attributed to running processes.

![Core status with connection counts, traffic totals and memory usage](images/en/core.png)

## Which reading should I use?

| Reading | Meaning |
|---|---|
| Process RAM (PSS) | Memory attributed to the processes, sharing the cost of common pages proportionally. Overview plots this value. |
| Container RAM (cgroup) | The amount charged to the container, including file cache. Use this to evaluate limits. |
| Peak container RAM | Highest recorded usage. Sampled peaks can miss brief spikes. |
| Out-of-memory kills | Processes terminated for lack of RAM. A rising count warrants checking limits and host headroom. |

**Example.** Processes account for 58 MiB, the container currently uses 84 MiB, and the peak reached 119 MiB. A 100 MiB hard limit would allow current usage but could interrupt the next peak.

Compare the [RAM estimate for your scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#ram-load) with actual usage under load and during GeoDAT or subscription updates. The [installer checks](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#choose) apply only during setup.

<a name="limits"></a>

## Set or remove limits

> RouterOS can restart the container, temporarily interrupting VPN and DNS. Keep an independent LAN connection to WinBox and record the original values.

1. In **Resources**, select **Memory limits**. If the button is absent, check [RouterOS connectivity](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#panel). Wait for the current limits to load.
2. Enter whole MiB values. Above the **soft limit** the container can slow down. At the **hard limit** the system can terminate processes. Set either value to `0` to remove that limit.
3. With a nonzero hard limit the soft limit cannot exceed it. The panel rejects a new nonzero hard limit below current usage. Leave room for peak traffic and RouterOS.
4. Select **Apply limits** once and leave the dialog open until the panel verifies the settings. Recheck the displayed values. This operation is separate from the shared draft.

![Example values of 160 and 224 MiB and the restart warning](images/en/memory.png)

*These values illustrate the form. Choose limits based on your own measured workload.*

If the response is lost, the panel checks the actual limits after restart. Retry verification instead of repeatedly submitting a change. If another administrator has changed the settings, reopen the editor first.

```routeros
/container/print proplist=name,interface,memory-current,memory-high,memory-max where name="universal-vpn-core"
```

Compare `memory-high` and `memory-max` with the requested soft and hard limits. RouterOS reports `unlimited` when a limit is removed. To undo a change, restore the original pair.

## TCP and UDP counters

**Active connections** counts open sessions right now. **Mihomo traffic** counts bytes since the last core restart. Its TCP and UDP rows include closed sessions. Restarting the core resets those counters. To see the server behind a specific request, [open the connection path](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics#monitor).

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Backups →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore)
