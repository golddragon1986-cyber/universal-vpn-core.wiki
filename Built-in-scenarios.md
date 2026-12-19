**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Choose a built-in scenario

Choose a working VPN server as the **Main route** first. Then pick a scenario to decide which external requests use it. Protected local networks and [client policies](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS) take precedence.

| What you want | Scenario | Direct traffic |
|---|---|---|
| Test the VPN on every external site | [All traffic via VPN](#all) | Local and service networks |
| Use the VPN for listed destinations only | [Blocked sites via VPN](#blocked) | Other destinations |
| Keep Russian services on the ISP | [All except Russia via VPN](#outside-ru) | Listed Russian names and networks, plus specific suffixes |
| Send only allow-listed services through the router | [Allow lists](#whitelist) | Listed domains and IPs |

When [estimating RAM per device](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#ram-load), count every connection that enters UvpnC, including those it sends via `DIRECT`.

![Built-in presets, GeoDAT controls and active scenario](images/en/scenarios.png)

## Activate a scenario

1. Check the [VPN connection](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Subscriptions-and-connections) and the [client policy](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS). A main route of **Direct** still exits directly even if the scenario is named All traffic via VPN.
2. On **Overview → Current scenario** record the current pair. Choose **Home · Helsinki** as the main route and select the intended built-in scenario. If a subscription offers to switch its own scenario, check the selection again.
3. Wait for any missing GeoDAT sets to load. Review the entire draft, apply and confirm. The active scenario changes for clients on the shared policy. Fixed routes and [personal scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios) retain their assignments.
4. Check the active marker under **Scenarios** and open a new connection from the client.

![The current route and scenario on Overview](images/en/route.png)

With no pending draft, **Select** in Scenarios can switch the active scenario immediately after confirmation. It can reset the main route to the source profile's default. Check Overview afterwards.

<a name="all"></a>

## 1. All traffic via VPN

1. Record your public IPv4 with the VPN off.
2. Choose **Helsinki** and **All traffic via VPN**, then apply the draft.
3. Open the IP-check site again from the same laptop. Expect the VPN exit address, which may differ from the VPN server address. The panel should still open at its LAN URL. If the IP stayed the same, [inspect the actual path](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics).

<details>
<summary>See the scenario in Quick setup</summary>

![All traffic via VPN in Quick setup](images/en/all.png)

</details>

<a name="blocked"></a>

## 2. Blocked sites via VPN

Use the ISP for ordinary sites and the VPN for requests in these sets.

![How a request reaching Mihomo is routed using the lists](images/en/path.png)

1. Select the scenario, Helsinki and the supplied FakeIP mode. On first use select **Prepare GeoDAT** and wait for the downloads.
2. In **Rules**, enter a domain such as `www.youtube.com`. Use **Искать в наборах** (Search sets) to confirm membership. Pick a second site outside the sets. Do not assume that any particular site is always listed.
3. Run `nslookup` for both domains on the laptop. For a matching name with selective FakeIP expect an address from `198.18.0.0/16`. For an unmatched name expect a real IP.
4. Open both sites and [check their paths](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics). The listed name should use the VPN. The other should exit directly.

<details>
<summary>See where to prepare GeoDAT</summary>

![Preparing the first three GeoDAT sets](images/en/geo-prepare.png)

</details>

| Set | Content |
|---|---|
| `blocked-from-ru` | Sites blocked within Russia |
| `blocked-for-ru` | Sites restricting connections from Russia |
| `telegram-ip` | Telegram IP networks |

**Telegram uses IP rules.** Before disabling general LAN capture, the panel checks the active routes to Telegram networks and the return path. Missing coverage keeps the broader capture active.

Check the **Route** column. A direct connection can still appear in the monitor, while traffic that bypasses Mihomo entirely will be absent.

<a name="outside-ru"></a>

## 3. All except Russia via VPN

1. Select the scenario and open a Russian portal such as `yandex.ru`. Expect **Via router**.
2. Test an external site outside the exceptions. Check its hostname and real IP against the sets. If neither matches, expect Helsinki.

<details>
<summary>See the Russian network exception</summary>

![The geoip-ru rule sends matches via the router](images/en/outside-ru.png)

</details>

The exception sets are `ru-available-only-inside` and `geoip-ru`. The suffix rules also cover `.ru`, `.su`, `.рф`, `.рус`, `.москва`, `.дети`, `.онлайн`, `.сайт`, `.ком` and `.орг`.

The last two are Cyrillic. Latin `.com` and `.org` are not automatic exceptions. A site with a Latin domain can still go directly through your ISP if its IP matches `geoip-ru`.

<a name="whitelist"></a>

## 4. Allow lists

The label **Работа в белые списки** can remain in Russian. Choose it to send explicitly listed services through the router. First confirm that the VPN server itself is reachable.

1. In **GeoDAT** search the contents for a domain such as `www.gosuslugi.ru`. Repeat with its real IP address.
2. Check both in **Rules**. A match in `ru-whitelist-domain` or `ru-whitelist-ip` should go **Via router**. A site outside both sets should use the main route.

<details>
<summary>See the two allow-list rules</summary>

![Two allow-list rules and the fallback route](images/en/whitelist.png)

</details>

A `.ru` suffix alone does not qualify here. This scenario routes other sites through the main exit. It cannot restore connectivity to an unreachable VPN endpoint.

## Update or undo

Use **Refresh GeoDAT** on the relevant scenario, then review and apply the draft. Discarding a draft removes all pending shared edits. After applying, restore the previous route and scenario pair on Overview and apply again.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Personal scenarios →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios)
