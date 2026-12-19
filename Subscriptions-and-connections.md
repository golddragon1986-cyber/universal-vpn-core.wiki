**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подписки-и-соединения)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Add a VPN subscription or server

Start with the item your provider sent you. After import, check the server and choose which devices will use it.

| What you received | Where to go |
|---|---|
| An HTTPS subscription URL | [Add a subscription](#subscription) |
| A single URI, a list of links or a file | [Import connections](#import) |
| The server is already listed | [Check and enable it](#check) |

<a name="subscription"></a>

## Add a subscription

1. Open **VPN → Subscriptions → Add subscription**. Paste the full HTTPS URL. Enter a name such as `Home` or leave it blank to use the provider’s name. Keep the link private.
2. Keep the **Standard** request profile unless the provider requires Happ. **Happ + HWID** also sends a device identifier. Leave **Mihomo** selected as the client included in the release. Before selecting Xray or sing-box, [check the disk space required](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#extra-clients) and install the client under **Components**.
3. Select **Save and apply**. Check the queue and expand the subscription to inspect the imported servers.

![Subscription form with a sample URL](images/en/subscription.png)

**Refreshing the subscription.** The five-minute timer checks quota and expiry. Set it to zero to stop polling. To fetch new servers and scenarios, refresh the subscription itself. If you replace its URL, request the new server list in the editor.

<a name="import"></a>

## Import a single connection

1. Select **VPN → Connections → Import connections**. Choose a file or paste one URI per line.
2. The panel accepts Base64, Mihomo JSON or YAML, supported Xray JSON, WireGuard, AmneziaWG and OpenVPN. OpenVPN requires a single remote and inline certificates and keys.
3. Stay within **200 entries and 2 MiB** per import. Leave immediate pool activation off, then select **Save and apply**.

<details>
<summary>See the import dialog</summary>

![Import from a file or text and choose whether to enable the servers](images/en/import.png)

</details>

Use **Standalone connections** to find imported entries or **All connections** to include subscription nodes. Keep the JSON editor private because it may display access keys.

<a name="check"></a>

## Check and enable

1. Select **Check** next to Helsinki. The check expects HTTP 204 from `https://www.gstatic.com/generate_204` within five seconds.
2. If the check fails, try another server. Expand a disabled multi-server profile to test individual servers. Its own check tests only the first one.
3. Choose **Enable** for a responding server. A row showing **Disable** is already enabled.

![Two enabled connections in the Home subscription](images/en/vpn.png)

**Check and select available** only selects matching connections. Review the selection and enable the selected entries separately.

## Choose a route and verify

VPN edits are queued immediately. Changes under **Overview → Current scenario** go into the shared draft.

1. Choose **Home · Helsinki** as **Main route** and select a [scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios). If prompted about the subscription's scenario, cancel the suggestion to keep just the route change.
2. Review and apply the draft. Confirm the current values on Overview. To use the server on one laptop only, assign a [client policy](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS) instead.
3. Open a site from the laptop. In **Diagnostics → Active connections**, filter by client IP and select **Path** to see the actual server.

In **Quick setup → Review and apply → Connection speed**, select **Main route → Run speed test**. The test can transfer up to **250 MiB per route**.

<details>
<summary>See the speed test settings</summary>

![Speed test with Main route selected](images/en/speed.png)

</details>

Before disabling a server, move the main route and any dependent [personal scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios) to another working exit. In a subscription load balancer, the source profile link and the scenario link open different editors.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Built-in scenarios →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios)
