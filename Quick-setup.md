**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Быстрая-настройка)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Connect your first VPN server

[Router](#start)　·　[VPN](#vpn)　·　[Scenario](#scenario)　·　[Apply and test](#apply)

Open **Quick setup** and have your subscription URL or configuration file ready. This example uses a server called Helsinki. Note your public IPv4 before you start.

> **Only one device needs VPN?** Finish steps 1–2 and [assign a personal scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios). Steps 3–7 change the shared policy.

<a name="start"></a>

## 1. Check RouterOS

Open the LAN URL printed by the installer, for example `http://192.168.88.1:19091/`. Choose **Quick setup → RouterOS → Check RouterOS**. Confirm the model, architecture, active FakeIP route and service addresses. Resolve [REST issues](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#panel) before making network changes.

![RouterOS checks and container VETH network](images/en/router.png)

If the service subnet conflicts with another network, [change VETH](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#panel), wait for the restart and run the check again.

<a name="vpn"></a>

## 2. Add and enable a server

![The VPN step before the first subscription is added](images/en/vpn-start.png)

- **Subscription URL.** Open **Subscriptions → Add subscription**. Paste the provider’s full HTTPS URL. Enter a name such as `Home` or leave it blank. Keep **Mihomo** as the client and select **Save and apply**.
- **Single URI or file.** Open **Connections → Import connections**. Paste the configuration or choose a file and select **Save and apply**.

Wait for the queue to finish. Expand the subscription, select **Check** for a server and enable it if it responds. **Disable** indicates an enabled server. If **Next** is missing, check the enabled connections, queue and [Core status](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status).

## 3. Set the main route

Select your working server under **Channel or load balancer**. Select **Next** to save and advance. **Save selection** keeps you on the same step. A subscription profile can suggest its own scenario.

<details>
<summary>See the route selector</summary>

![The Home subscription and Helsinki server](images/en/channel.png)

</details>

<a name="scenario"></a>

## 4. Choose a scenario

For a simple test choose **Built-in · All traffic via VPN** and select **Next**. No extra lists are needed. Local destinations and individual client policies still take precedence. For selective routes, review the [four scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios). If offered, run **Prepare GeoDAT** and wait for the required lists.

<details>
<summary>See the scenario in Quick setup</summary>

![All traffic via VPN selected in the wizard](images/en/all.png)

</details>

## 5. Check DNS

Start with the proposed mode. A clean All traffic via VPN setup uses RealIP. FakeIP can return temporary addresses in `198.18.0.0/16` for selected names. If you change the mode, select **Save mode** before **Next**. [Check DNS answers](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS#dns).

<details>
<summary>See the DNS step</summary>

![Scenario DNS mode and upstream servers](images/en/dns-mode.png)

</details>

## 6. Check the client policy

Select **Check policy**. With no override, the laptop uses the shared scenario. If you opened the wizard on a phone, the address shown is the phone's. Look for your laptop under DHCP clients. **Add this device** creates a record for the current browser's device. You can leave clients unlisted if the shared policy suits them.

<details>
<summary>See the client policy check</summary>

![Check the policy for the device running the wizard](images/en/policy-check.png)

</details>

<a name="apply"></a>

## 7. Review and apply

Choose **Refresh report** and check the scenario, main route, enabled connections and RouterOS changes. Review the **entire** shared draft. Select **Apply configuration → Apply**. Connections may drop briefly. Check the queue before proceeding.

![Review the scenario and channel in the pending draft](images/en/apply.png)

<details>
<summary>See the confirmation dialog</summary>

![The confirmation affects all connected clients](images/en/confirm.png)

</details>

## Verify from the laptop

1. Select **Check this device** for a small HTTPS test. This verifies connectivity only.
2. On the same laptop, reopen the IP-check site. Compare the public IPv4 with the expected VPN exit and check the LAN panel still opens.
3. Under **Diagnostics → Active connections**, filter by laptop IP and select **Path**. [Check which server handled the request](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics).

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Built-in scenarios →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios)
