[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Диагностика-маршрутов) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Trace a route and inspect active connections

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Rules and logs](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Rules-and-logs) · [Troubleshooting](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting)

Open **System → Diagnostics** or append `?tab=diagnostics` to the panel address. **Packet tracer** predicts how a new request would be handled. **Active connections** shows what Mihomo did with a connection already in progress.

## Test a site

The laptop at `192.168.88.35` has the [personal scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios) All traffic via VPN with Helsinki as its main exit. The screenshots use the example name `portal.example.org` and documentation IP `192.0.2.6`. Use an actual site for your own test.

1. In **Packet tracer**, enter **Client IP**, **Destination domain or IP**, destination port `443` and transport `TCP`. Leave out the scheme and URL path.
2. To check both name and address rules, enter the destination's real IP under **Additional fields → IP for domain**. You can also specify a client port and application protocol.
3. Select **Trace**. Read the RouterOS path, selected scenario, first matched rule and exit. Here the request enters the personal branch and `MATCH` sends it to Helsinki.

![Packet tracer showing a personal route for TCP port 443](images/en/trace.png)

The calculation uses the **applied configuration**, even with a pending draft. It sends no packets to the site and performs no DNS lookups. A dynamic group's final server can be confirmed once the client connects.

| Input | What to check |
|---|---|
| Only port 443 | Possible routes and missing conditions |
| Only a client IP | Selected subnet or client policy |
| Only a domain | Matches in domain rules and local sets |
| Client IP, router IP, UDP 53 | Which DNS service receives the query |

Unknown RouterOS conditions may make the Mihomo decision conditional. Supply more fields or show all checks to see missed rules. Traffic directed to the router, DNS or a bypass may stop before the Mihomo step.

<a name="monitor"></a>

## Inspect the real path

1. In **Active connections**, enter a client IP or a subnet such as `192.168.88.0/24`. Add a destination, port and transport if needed. All active filters must match.
2. Open the site again on the client. Select **Pause** if the table changes too quickly. Choose **Path** on the matching row.

![Filtered active connections with the Path control](images/en/monitor.png)

3. Check the source, destination, start time, matched rules and chain of outbound servers. Select a linked scenario or rule to open its editor. Opening the editor does not change routing.
4. **Open in tracer** copies known fields and evaluates the current policy. If settings have changed since the connection opened, the new decision can differ.

![Connection path through a personal scenario to Helsinki](images/en/path-live.png)

While open the monitor refreshes roughly every two seconds. Pausing or hiding the tab stops streaming. The monitor only sees active Mihomo connections. Bypassed traffic and short-lived requests between snapshots can be absent. Narrow filters when the snapshot is truncated. For brief connections, try the [core log](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Rules-and-logs).
