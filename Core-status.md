[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Состояние-ядра) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Core status, traffic and memory limits

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Check startup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#check) · [Troubleshooting](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting)

Under **System → Core status**, check the panel version, Mihomo instances, active connections and RAM. This example shows one instance, 28 active connections and 84 MiB of container usage.

![Core status in 0.8b with connection counts, traffic totals and memory usage](images/en/core.png)

## Why memory readings differ

| Reading | Meaning |
|---|---|
| Process RAM (PSS) | Memory attributed to the processes, sharing the cost of common pages proportionally. Overview plots this value. |
| Container RAM (cgroup) | The amount charged to the container, including file cache. Use this to evaluate limits. |
| Peak container RAM | Highest recorded usage. Sampled peaks can miss brief spikes. |
| Out-of-memory kills | Processes terminated for lack of RAM. A rising count warrants checking limits and host headroom. |

Here PSS is 58 MiB, the container currently uses 84 MiB and the recorded peak is 119 MiB. A hard limit of 100 MiB would already be below the observed peak. Watch normal traffic, GeoDAT downloads and subscription refreshes. Installer thresholds do not define working limits.

<a name="limits"></a>

## Set or remove limits

> RouterOS can restart the container, temporarily interrupting VPN and DNS. Keep an independent LAN connection to WinBox and record the original values.

1. In **Resources**, select **Memory limits**. If the button is absent, check [RouterOS connectivity](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#panel). Wait for the current limits to load.
2. Enter whole MiB values. A **soft limit** may slow the container above that level. Reaching the **hard limit** can cause processes to be terminated. Enter `0` to remove the corresponding limit.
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

**Active connections** counts currently open sessions. The total may include sessions whose transport has yet to be determined. In 0.8b **Mihomo traffic**, including the TCP and UDP rows, counts bytes since core startup **including closed connections**. Restarting the core resets these counters. Use [Diagnostics](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) for the path of a particular connection.
