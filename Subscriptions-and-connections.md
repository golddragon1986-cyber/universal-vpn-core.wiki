[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Подписки-и-соединения) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Subscriptions, connections and the main route

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Quick setup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Quick-setup) · [Scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios)

A new installation starts with DIRECT. Adding a working server gives you an exit to select. Decide whether to use it for the network, one device or selected sites.

## Add a subscription

1. Open **VPN → Subscriptions → Add subscription**. Enter a name such as `Home` and the complete HTTPS subscription URL from your provider. Keep the URL private because it may contain an access key.
2. Keep the **Standard** request profile unless the provider requires Happ. **Happ + HWID** also sends a device identifier. Leave **Mihomo** selected as the client included in the release.
3. Select **Save and apply**. Check the queue and expand the subscription to inspect the imported servers.

![Subscription form with a sample URL](images/en/subscription.png)

The initial quota and expiry refresh interval is five minutes. Zero disables this polling. Refresh the subscription itself to fetch new servers and scenarios. When replacing a URL, request the updated server list in the editor. After updating, check the active route and rule assignments, especially when several nodes share an address.

## Import a single connection

Open **VPN → Connections → Import connections**. Choose a file or paste one URI per line. You can also import Base64, Mihomo JSON or YAML, supported Xray JSON, WireGuard, AmneziaWG or OpenVPN. OpenVPN requires a single remote and inline certificates and keys. The limit is 200 entries and 2 MiB per import.

![Import from a file or text and choose whether to enable the servers](images/en/import.png)

For the first test leave immediate pool activation unchecked. Select **Save and apply**. Use **Standalone connections** to find imported entries or **All connections** to include subscription nodes. The JSON editor may display private keys.

## Check and enable

Select **Check** next to Helsinki. The check requests `https://www.gstatic.com/generate_204` through that node and expects HTTP 204 within five seconds. Try another node if it fails. Select **Enable** for a responding server. A disabled multi-server profile tests its first server. Expand it to check individual servers.

![Two enabled connections in the Home subscription](images/en/vpn.png)

**Check and select available** only selects matching connections. Review the selection and enable the selected entries separately.

## Choose a route and verify

VPN edits are queued immediately. Changes under **Overview → Current scenario** go into the shared draft.

1. Choose **Home · Helsinki** as **Main route** and select a [scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios). If prompted about the subscription's scenario, cancel the suggestion to keep just the route change.
2. Review and apply the draft. Confirm the current values on Overview. To use the server on one laptop only, assign a [client policy](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS) instead.
3. Open a site from the laptop. In **Diagnostics → Active connections**, filter by client IP and select **Path** to see the actual server.

In **Quick setup → Review and apply → Connection speed**, select **Main route → Run speed test**. The test can transfer up to **250 MiB per route**.

![Speed test with Main route selected](images/en/speed.png)

Before disabling a server, move the main route and any dependent [personal scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios) to another working exit. In a subscription load balancer, the source profile link and the scenario link open different editors.
