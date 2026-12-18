[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Персональные-сценарии) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Personal scenarios for devices and subnets

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Clients and DNS](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS) · [Built-in scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios)

Personal scenarios are included in **0.8b for ARMv7 and ARM64**. You need both the matching panel and patched Mihomo. When [upgrading from 0.77b](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade), update Mihomo first.

## Laptop and TV on the same server

Assume the shared scenario is **Blocked sites via VPN** and the main route is **Helsinki**. The laptop should use the VPN for all external destinations. The TV only needs it for listed destinations.

| Device | Route | Scenario | An ordinary site outside the lists |
|---|---|---|---|
| Laptop `192.168.88.35` | Helsinki | All traffic via VPN | Via VPN |
| TV `192.168.88.45` | Helsinki | Default scenario | Via the local ISP |

![Route and scenario shown independently for two clients](images/en/personal-table.png)

The **Route** column shows the main exit. **Scenario** decides when to use it. Changing the shared channel later does not automatically move this personal group.

## Assign a scenario

1. Configure rules, the final route and DNS in **Scenarios**. Use a built-in scenario, a clone or an available subscription profile. [Check the server](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Subscriptions-and-connections).
2. In **Clients → Container clients**, set the laptop's scenario to **All traffic via VPN**, then its route to **Helsinki**. Leave the TV on the default scenario.
3. For a new address choose **Add client**. Enter a LAN IPv4, subnet or range. Choose **Policy → Personal scenario**, set **Client scenario** and **Scenario route**, then **Save to draft**.
4. For a DHCP client use **Add to clients** in the lease row. Choose the scenario in the upper table. An active dynamic lease is reserved when the draft is applied. [DHCP details](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS).
5. Review the shared draft, apply it and check the policy for each IP.

![Adding another client with its own scenario and route](images/en/personal-editor.png)

A provider scenario uses its profile by default. A built-in scenario remembers the main channel at assignment time. An explicit channel replaces the scenario's main exit while preserving specific provider routes and rejection rules.

## Check the result

- Open the same unlisted site on both devices. Compare the two client IPs in the [packet tracer](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) and check the actual connections. The TV may be absent from the monitor if it bypasses Mihomo.
- For external destinations a personal policy uses its own rules, final route and DNS. Shared service rules and manual panel routes are skipped. A failed personal route does not fall back to shared rules. Protected local networks and local names remain available.
- To exclude one client from a group, assign **Default scenario** to the individual IP inside the subnet. More specific ranges win. Conflicting overlapping assignments of equal width are rejected.
- The router must receive the client's DNS requests for domain rules to work. DNS groups, FakeIP filters, AAAA responses and caches are separated by policy. The synthetic address pool is shared. In-app DoH bypasses ordinary DNS redirection.

## Group tasks and rollback

A scheduler task owned by a personal scenario runs once for all active assignments in that group. A channel switch affects the group alone. If the task changes the group's scenario, ownership moves to the new scenario. With no active members the task stays idle. Tasks without an owner remain global. Subscription state is shared across the panel.

To remove an assignment select **Default scenario** and apply the draft. Remove dependent assignments before disabling a required profile or reverting to 0.77b. Keep a [compatible backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore).
