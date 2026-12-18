**English** · [Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Клиенты-и-DNS)　|　[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Choose a route for one device

[DHCP](#dhcp)　·　[Static IP](#manual)　·　[Apply](#apply)　·　[DNS](#dns)

To send all external requests from one laptop through Helsinki, assign it a **fixed route**. For different rules or DNS on that laptop, use a [personal scenario](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios).

Choose one method below. Use DHCP if the router assigned the address, or enter a fixed IP manually.

<a name="dhcp"></a>

## Add a device from DHCP

1. Open **Clients → DHCP clients → Refresh**. This lower Refresh button reads leases. Check the IP, device name and MAC address.
2. Select **Add to clients**. An active dynamic lease becomes reserved when you apply the draft. A static lease can be added while the device is offline. **In clients** takes you to an existing row.
3. In **Container clients**, check the inherited policy. For a fixed route, select the shared scenario first and then choose **Helsinki** under **Route**. A fixed exit can display **No scenario**.

![DHCP lease for the laptop with an Add to clients button](images/en/dhcp.png)

If someone changed the lease in RouterOS, refresh it, recheck the MAC and server and resolve the conflict before retrying. When ownership is unclear the panel preserves the lease for review.

<a name="manual"></a>

## Enter an address manually

1. Look up the exact IP, such as `192.168.88.35`. Keep it outside the [VETH service subnet](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network).
2. If no entry exists, choose **Add client** and enter a private IPv4 address, subnet or range.
3. Leave the client enabled. For a device on an existing LAN, choose **Local policy only**. Adding it to a RouterOS list can change interception or panel access.

Choose **Policy → Helsinki** and **Save to draft**. The address supplies the default name.

![Fixed route for 192.168.88.35](images/en/add-client.png)

<a name="apply"></a>

## Check and apply

1. Check the policy for the laptop's IP and for a second device at the bottom of Clients. Make sure only the intended devices are affected.
2. Compare the changes with RouterOS. Review the current and proposed values, then apply the **entire** shared draft.
3. Open a new connection and check [Diagnostics → Active connections](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Route-diagnostics#monitor). A device bypassing Mihomo will not appear there.

Without a working RouterOS connection, the panel controls only traffic already reaching Mihomo. If you export manual RSC policies, review both the installation and rollback files. Later panel changes do not maintain independently imported scripts.

## Which policy to use

| Policy | Effect |
|---|---|
| Default scenario | Follow shared rules, including as an exception to a broader client policy |
| Personal scenario | Use the assigned scenario's own rules, route and DNS |
| Main route | Follow the exit selected on Overview |
| A specific server | Pin the device to that exit |
| Direct | Mihomo opens a direct connection and the container handles normal DNS |
| Bypass via RouterOS | Send traffic through the router and bypass the container's DNS interception |
| Block | Reject matching traffic and deny intercepted DNS queries |

The most specific source range wins. To exempt a laptop from a VPN assignment for `192.168.88.0/24`, add `192.168.88.35` with the default scenario. Disabling the exception would make the broader subnet assignment apply again.

**TV example.** Reserve the TV address, choose the RouterOS bypass policy and check the gateway in `uvpn-main-direct` if you have multiple WANs. Apply the draft, restart the TV app and check that the laptop still uses its VPN.

## Which Refresh button do I need?

| Button | What changes |
|---|---|
| **DHCP clients → Refresh** | Rereads leases. Use it to find a device. |
| **Container clients → Refresh** | Reconciles LAN networks and panel forwarding rules with RouterOS. Changes take effect through the queue immediately. |

Before syncing a new LAN, check that it is trusted. Review the report for added, removed and preserved networks, management addresses and conflicts on port 19091.

<a name="dns"></a>

## Check DNS

1. In **DNS**, select the active scenario. Selecting a scenario for inspection does not activate it. **RealIP** returns actual addresses. **FakeIP** may return addresses from `198.18.0.0/16` for names routed to the container.
2. For a built-in scenario, save the mode and apply the draft. A subscription scenario's apply button sends the change to the queue immediately.
3. Expand **DNS check**, enter a domain without a URL scheme, select **A · IPv4** and click **Check DNS**. Compare **Mihomo · DNS** with RouterOS. For a personal policy, run `nslookup example.org` on the device as well.

<details>
<summary>Compare sample DNS responses</summary>

![Sample FakeIP result from the container and the real address from RouterOS](images/en/dns-check.png)

</details>

A browser using its own encrypted DNS can bypass redirection of TCP and UDP port 53. If results appear stale, clear the DNS caches and open a new connection. To add a local host, create a local DNS record for `nas.home.arpa` with your NAS address, save and apply it. Verify with `nslookup nas.home.arpa`.

## Restore shared routing

- **Personal assignment.** Select **Default scenario** in the Scenario column.
- **Fixed exit.** Select **Use scenario rules** in the Route column.

Check the policy for the IP and apply the draft. Removing a client row preserves an existing DHCP lease. **Release** removes the static lease when applied. To cancel just one pending change, use its own row.

---

[All guides](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)　·　[Personal scenarios →](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios)
