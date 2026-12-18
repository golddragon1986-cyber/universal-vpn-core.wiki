**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Проверка-маршрута)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Find the matching rule and exclude one site

[Find a rule](#match)　·　[Logs](#logs)　·　[Priority](#priority)　·　[Site exception](#example)

If a site uses the wrong exit, [trace the request](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) first. Then check which rules matched. The [worked example](#example) keeps a work portal on the ISP while other sites use the VPN.

<a name="match"></a>

## 1. Find a matching set

1. On Overview check the **Current** values for Main route and Scenario. The visible draft can differ from what is active.
2. Open **Rules** and select the active scenario for inspection. You can inspect another scenario without switching the network.
3. Enter a hostname without its scheme, port or path. The search field filters rule text. To search inside the downloaded sets, select **Искать в наборах** (Search sets).
4. Check the matched row's route and status. If a set could not be checked, verify its download under GeoDAT. Repeat the search with the real destination IP for network rules. Do not use a temporary FakeIP address to determine the destination country.
5. Clear the filter to see earlier rules and the default route for remaining traffic.

![Sample domain match in the blocked-from-ru set](images/en/rules.png)

The demonstration hostname is illustrative. A match in a set still depends on the client policy and any earlier rules.

<a name="logs"></a>

## 2. Verify a new connection

In **Logs → Activity log → Connections**, filter by the laptop IP. Open the site again and compare Destination, Rule and Route.

<details>
<summary>Compare two connections in the activity log</summary>

![A VPN exit and a direct exit on the same laptop](images/en/logs.png)

</details>

For short connections, open the Mihomo core log. Note the current level, temporarily enable **Connections · info** and save. Open a new connection on the laptop, for example in Windows PowerShell.

```powershell
curl.exe -4 -I --max-time 15 https://example.org/
```

Filter by `192.168.88.35` or the actual domain. Read the matched rule and exit, then restore the previous logging level. Logs can contain private browsing information. An HTTP response alone does not establish which route was used.

<a name="priority"></a>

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

| Label | Value | How the request exits |
|---|---|---|
| Main route | `SELECTOR` | Selected channel or group |
| Direct | `DIRECT` | Mihomo connects without a VPN |
| Via router | `TRANSIT` | Router exit group, initially DIRECT |
| Block | `REJECT` | Connection refused |

A client bypass in RouterOS takes effect before Mihomo.

**Why direct connections appear in the monitor.** Some protocol and domain checks require broader LAN capture. Check the actual route on the connection.

**Port forwarding.** Replies to incoming connections forwarded by RouterOS avoid VPN capture. A separate outbound connection initiated by the LAN server still follows its normal policy.

<a name="example"></a>

## 4. Exclude one portal from a cloned scenario

Suppose a work portal requires your ISP address, while other external sites should use the VPN.

1. In **Scenarios**, clone **All traffic via VPN**, name the copy `VPN except work`, save the shared draft and apply.
2. Edit the clone and create a rule with simple conditions. Name it `Work portal`. Enter `example.org` in the domain and network field and choose **Direct**. A plain name includes subdomains. Use `full:example.org` for the exact hostname.
3. Add it to the scenario, keep it enabled and place it above any broader rule. Keep the default for other traffic on Main route.
4. Save and apply. On Overview choose Helsinki and the cloned scenario. Apply the selection and test `example.org` and `example.net` using [Diagnostics](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics).
5. To undo, switch back to the original scenario. A client with a personal policy needs the exception in that personal scenario.

**Add to scenario** affects the selected scenario. **Add rule** creates a shared service rule.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Trace a route →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics)
