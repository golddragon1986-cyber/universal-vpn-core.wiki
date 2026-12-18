[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Проверка-маршрута) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Check a rule and add a site exception

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Built-in scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios) · [Clients](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS)

If a site still sees the ISP address, start with [Diagnostics](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics). Use the tracer to predict the new route and the monitor to inspect an actual connection. Then look for the matching rule.

## 1. Find a matching set

1. On Overview check the **Current** values for Main route and Scenario. The visible draft can differ from what is active.
2. Open **Rules** and select the active scenario for inspection. You can inspect another scenario without switching the network.
3. Enter a hostname without its scheme, port or path. The search field filters rule text. To search inside the downloaded sets, select **Искать в наборах** (Search sets).
4. Check the matched row's route and status. If a set could not be checked, verify its download under GeoDAT. Repeat the search with the real destination IP for network rules. Do not use a temporary FakeIP address to determine the destination country.
5. Clear the filter to see earlier rules and the default route for remaining traffic.

![Sample domain match in the blocked-from-ru set](images/en/rules.png)

The demonstration hostname is illustrative. A match in a set still depends on the client policy and any earlier rules.

## 2. Verify a new connection

In **Logs → Activity log → Connections**, filter by the laptop IP. Open the site again and compare Destination, Rule and Route.

![A VPN exit and a direct exit on the same laptop](images/en/logs.png)

For short connections, open the Mihomo core log. Note the current level, temporarily enable **Connections · info** and save. Open a new connection on the laptop, for example in Windows PowerShell.

```powershell
curl.exe -4 -I --max-time 15 https://example.org/
```

Filter by `192.168.88.35` or the actual domain. Read the matched rule and exit, then restore the previous logging level. Logs can contain private browsing information. An HTTP response alone does not establish which route was used.

## 3. Understand rule priority

| Order | What is evaluated |
|---|---|
| 1 | Protected local and service networks |
| 2 | Client policy, with the most specific source range first |
| 2a | If a personal scenario is assigned, its rules and final route apply. The remaining shared steps are skipped. |
| 3 | Manual IPv4 routes and simple IPv4 service networks. Lower metrics win, followed by longer prefixes. Shared IPv4 rules have metric 100. |
| 4 | Other shared service rules and GeoDAT sets assigned their own destinations |
| 5 | Extra rules and scenario conditions, evaluated in order |
| 6 | Final `MATCH` rule |

**Main route** (`SELECTOR`) uses the selected channel or group. **Direct** (`DIRECT`) connects through Mihomo without a VPN. **Via router** (`TRANSIT`) uses the router exit group, which initially selects DIRECT. **Block** (`REJECT`) refuses the connection. Bypass via RouterOS takes effect before Mihomo.

A protocol condition or a real-IP domain check can require wider LAN capture. A direct connection can still appear in the monitor. Replies to incoming port forwards are excluded from VPN capture. A new outbound connection initiated by that same server still follows its normal policy.

## 4. Exclude one portal from a cloned scenario

Suppose a work portal requires your ISP address, while other external sites should use the VPN.

1. In **Scenarios**, clone **All traffic via VPN**, name the copy `VPN except work`, save the shared draft and apply.
2. Edit the clone and create a rule with simple conditions. Name it `Work portal`. Enter `example.org` in the domain and network field and choose **Direct**. A plain name includes subdomains. Use `full:example.org` for the exact hostname.
3. Add it to the scenario, keep it enabled and place it above any broader rule. Keep the default for other traffic on Main route.
4. Save and apply. On Overview choose Helsinki and the cloned scenario. Apply the selection and test `example.org` and `example.net` using [Diagnostics](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics).
5. To undo, switch back to the original scenario. A client with a personal policy needs the exception in that personal scenario.

**Add to scenario** affects the selected scenario. **Add rule** creates a shared service rule.
