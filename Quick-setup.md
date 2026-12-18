[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Быстрая-настройка) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# First connection in seven steps

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Switch to English](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Change-language) · [Check installation](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Installation#check)

This example sends external traffic through **Home · Helsinki**. Record your laptop's public IPv4 first. You need a subscription URL or a connection configuration.

> For a single laptop, complete steps 1–2 and [assign a personal scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios) instead of changing the shared scenario. After an [in-place upgrade](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Upgrade#check), check your existing subscriptions before adding any.

## 1. Check RouterOS

Open the LAN URL printed by the installer, for example `http://192.168.88.1:19091/`. Choose **Quick setup → RouterOS → Check RouterOS**. Confirm the model, architecture, active FakeIP route and service addresses. Resolve [REST issues](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Troubleshooting#panel) before making network changes.

![RouterOS checks and container VETH network](images/en/router.png)

If the service subnet conflicts with another network, [change VETH](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network#panel), wait for the restart and run the check again.

## 2. Add and enable a server

![The VPN step before the first subscription is added](images/en/vpn-start.png)

- **Subscription URL.** Open **Subscriptions → Add subscription**. Enter a name such as `Home` and the provider's full HTTPS URL. Keep Mihomo as the client and select **Save and apply**.
- **Single URI or file.** Open **Connections → Import connections**. Paste the configuration or choose a file and select **Save and apply**.

Wait for the queue to finish. Expand the subscription, select **Check** for a server and enable it if it responds. **Disable** indicates an enabled server. If **Next** is missing, check the enabled connections, queue and [Core status](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Core-status).

## 3. Set the main route

![The Home subscription and Helsinki server](images/en/channel.png)

Select your working server under **Channel or load balancer**. Select **Next** to save and advance. **Save selection** keeps you on the same step. A subscription profile can suggest its own scenario.

## 4. Choose a scenario

![All traffic via VPN selected in the wizard](images/en/all.png)

For a simple test choose **Built-in · All traffic via VPN** and select **Next**. No extra lists are needed. Local destinations and individual client policies still take precedence. For selective routes, review the [four scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Built-in-scenarios). If offered, run **Prepare GeoDAT** and wait for the required lists.

## 5. Check DNS

![Scenario DNS mode and upstream servers](images/en/dns-mode.png)

Start with the proposed mode. A clean All traffic via VPN setup uses RealIP. FakeIP can return temporary addresses in `198.18.0.0/16` for selected names. If you change the mode, select **Save mode** before **Next**. [Check DNS answers](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Clients-and-DNS#dns).

## 6. Check the client policy

![Check the policy for the device running the wizard](images/en/policy-check.png)

Select **Check policy**. With no override, the laptop uses the shared scenario. If you opened the wizard on a phone, the address shown is the phone's. Look for your laptop under DHCP clients. **Add this device** creates a record for the current browser's device. You can leave clients unlisted if the shared policy suits them.

## 7. Review and apply

![Review the scenario and channel in the pending draft](images/en/apply.png)

Choose **Refresh report** and check the scenario, main route, enabled connections and RouterOS changes. Review the **entire** shared draft. Select **Apply configuration → Apply**. Connections may drop briefly. Check the queue before proceeding.

![The confirmation affects all connected clients](images/en/confirm.png)

## Verify from the laptop

**Check this device** downloads 1024 bytes from `speed.cloudflare.com`. It confirms HTTPS access. To identify the exit, reopen your IP-check service on the laptop, compare the public IPv4 and make sure the LAN panel remains reachable. In **Diagnostics → Active connections**, filter by the laptop IP and select **Path**.

[Save a backup](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Backup-and-restore) · [Check actual traffic](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics) · [Restore direct access](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Recovery-and-removal#direct)
