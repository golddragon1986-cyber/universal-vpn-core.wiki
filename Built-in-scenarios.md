[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Сценарии) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Four built-in scenarios

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Personal scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios) · [Verify a route](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics)

**Main route** chooses a server. **Scenario** chooses when to send a request there. The examples below assume Helsinki is enabled, the client uses the default scenario and no extra rules override the supplied settings.

| Scenario | Through the main route | Outside the VPN |
|---|---|---|
| All traffic via VPN | External destinations | Protected local and service networks |
| Blocked sites via VPN | Matches in two domain sets and Telegram IP networks | Other destinations |
| All except Russia via VPN | Anything outside the exceptions | Russian networks, listed domains and specific suffixes |
| Allow lists, shown as «Работа в белые списки» | Anything outside the two lists | Listed domains and IP networks |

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

Record your laptop's public IPv4 before switching. Select Helsinki and **All traffic via VPN**. Apply the changes and reopen your IP-check site. Expect the VPN exit address, which can differ from the server's connection address. Verify that `http://192.168.88.1:19091/` or your own LAN URL still works. If the public IP has not changed, [inspect the actual path](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics).

![All traffic via VPN in Quick setup](images/en/all.png)

<a name="blocked"></a>

## 2. Blocked sites via VPN

Use the ISP for ordinary sites and the VPN for requests in these sets.

![How a request reaching Mihomo is routed using the lists](images/en/path.png)

1. Select the scenario, Helsinki and the supplied FakeIP mode. On first use select **Prepare GeoDAT** and wait for the downloads.
2. In **Rules**, enter a domain such as `www.youtube.com`. Use **Искать в наборах** (Search sets) to confirm membership. Pick a second site outside the sets. Do not assume that any particular site is always listed.
3. Run `nslookup` for both domains on the laptop. For a matching name with selective FakeIP expect an address from `198.18.0.0/16`. For an unmatched name expect a real IP.
4. Open both sites and [check their paths](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics). The listed name should use the VPN. The other should exit directly.

![Preparing the first three GeoDAT sets](images/en/geo-prepare.png)

| Set | Content |
|---|---|
| `blocked-from-ru` | Sites blocked within Russia |
| `blocked-for-ru` | Sites restricting connections from Russia |
| `telegram-ip` | Telegram IP networks |

Before disabling general LAN capture, the panel checks that active IPv4 routes cover the Telegram networks and return traffic. Incomplete coverage keeps general capture active. A direct connection can therefore appear in Mihomo's monitor. Check **Route**, not just the presence of a row. A connection bypassing the container entirely will not appear there.

<a name="outside-ru"></a>

## 3. All except Russia via VPN

Choose this scenario to access a Russian portal via the local provider and use Helsinki for other destinations. Test a `.ru` host such as `yandex.ru` and expect **Via router**. For the second test, check both the external site's name and real IP against the exceptions.

![The geoip-ru rule sends matches via the router](images/en/outside-ru.png)

The exceptions are `ru-available-only-inside`, `geoip-ru` and the suffixes `.ru`, `.su`, `.рф`, `.рус`, `.москва`, `.дети`, `.онлайн`, `.сайт`, `.ком` and `.орг`. The last two are Cyrillic. Latin `.com` and `.org` are not automatic exceptions. A single match is enough, so a `.com` site hosted on a listed Russian IP may use the local router.

<a name="whitelist"></a>

## 4. Allow lists

In 0.8b the label **Работа в белые списки** can remain in Russian. Choose it to send explicitly listed services through the router. First confirm that the VPN server itself is reachable.

1. In **GeoDAT** search the contents for a domain such as `www.gosuslugi.ru`. Repeat with its real IP address.
2. Check both in **Rules**. A match in `ru-whitelist-domain` or `ru-whitelist-ip` should go **Via router**. A site outside both sets should use the main route.

![Two allow-list rules and the fallback route](images/en/whitelist.png)

A `.ru` suffix alone does not qualify here. This scenario routes other sites through the main exit. It cannot restore connectivity to an unreachable VPN endpoint.

## Update or undo

Use **Refresh GeoDAT** on the relevant scenario, then review and apply the draft. Discarding a draft removes all pending shared edits. After applying, restore the previous route and scenario pair on Overview and apply again.

[Add a site exception](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Rules-and-logs) · [Disable interception](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#disable)
