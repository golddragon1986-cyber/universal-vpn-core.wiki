**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Персональные-сценарии)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Use different scenarios on the same network

A personal scenario gives a device or subnet its own rules, DNS and VPN exit. It requires the 0.8b panel and matching Mihomo on ARMv7 or ARM64. [Check both components](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade#check) if you upgraded from 0.77b.

## Laptop and TV on the same server

Use Helsinki for all external requests on a laptop. On the TV, use the same server only for destinations in the shared **Blocked sites via VPN** lists.

| Device | Scenario | An unlisted site opens via |
|---|---|---|
| Laptop `192.168.88.35` | All traffic via VPN | Helsinki |
| TV `192.168.88.45` | Default scenario | Local ISP |

![Route and scenario shown independently for two clients](images/en/personal-table.png)

Both rows show the same **Route**. The **Scenario** determines which sites use it.

## Assign a scenario

1. [Enable the server](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Subscriptions-and-connections#check). On Overview set **Blocked sites via VPN** as the shared scenario and **Helsinki** as the main route. Apply the draft.
2. In **Clients**, find the laptop. For a lease, select **Add to clients** or **In clients** in the DHCP table. For a new fixed address, use **Add client → Personal scenario**.
3. Set **Scenario → All traffic via VPN** on the laptop, then choose **Route → Helsinki**. Leave the TV on **Default scenario**.
4. Review the shared draft, apply it and check the policy for both IPs.

<details>
<summary>See the form for a new client</summary>

![Adding another client with its own scenario and route](images/en/personal-editor.png)

</details>

A provider scenario uses its profile by default. A built-in scenario remembers the main channel at assignment time. An explicit channel replaces the scenario's main exit while preserving specific provider routes and rejection rules.

## Check the result

- Open the same unlisted site on both devices. Compare the two client IPs in the [packet tracer](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) and check the actual connections. The TV may be absent from the monitor if it bypasses Mihomo.
- For external destinations a personal policy uses its own rules, final route and DNS. Shared service rules and manual panel routes are skipped. A failed personal route does not fall back to shared rules. Protected local networks and local names remain available.
- To exclude one client from a group, assign **Default scenario** to the individual IP inside the subnet. More specific ranges win. Conflicting overlapping assignments of equal width are rejected.
- The router must receive the client's DNS requests for domain rules to work. DNS groups, FakeIP filters, AAAA responses and caches are separated by policy. The synthetic address pool is shared. In-app DoH bypasses ordinary DNS redirection.

## Group tasks and rollback

A task owned by a personal scenario runs once for its active group. Switching the channel affects only that group. When the task changes the scenario, the new scenario takes ownership. An empty group stays idle. Tasks without an owner remain global, and subscriptions are shared.

To remove an assignment select **Default scenario** and apply the draft. Remove dependent assignments before disabling a required profile or reverting to 0.77b. Keep a [compatible backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore).

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Trace a route →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics)
