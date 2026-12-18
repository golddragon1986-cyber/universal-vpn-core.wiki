[Русский](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Клиенты-и-DNS) · **English**　|　[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English)

# Client routes and DNS

[Contents](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/English) · [Connections](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Subscriptions-and-connections) · [Personal scenarios](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/Personal-scenarios)

Suppose your laptop at `192.168.88.35` should use Helsinki. Choose a **fixed route** to send external traffic through one exit. Choose a **personal scenario** if the laptop also needs its own rules, exceptions or DNS.

## Add a device from DHCP

1. Open **Clients → DHCP clients → Refresh**. This lower Refresh button reads leases. Check the IP, device name and MAC address.
2. Select **Add to clients**. An active dynamic lease becomes reserved when you apply the draft. A static lease can be added while the device is offline. **In clients** takes you to an existing row.
3. In **Container clients**, check the inherited policy. For a fixed route, select the shared scenario first and then choose **Helsinki** under **Route**. A fixed exit can display **No scenario**.

![DHCP lease for the laptop with an Add to clients button](images/en/dhcp.png)

If someone changed the lease in RouterOS, refresh it, recheck the MAC and server and resolve the conflict before retrying. When ownership is unclear the panel preserves the lease for review.

## Add a device by address

Use addresses outside the [VETH service subnet](https://github.com/golddragon1986-cyber/universal-vpn-core/wiki/VETH-network). Search the upper table for the exact IP. If there is no individual entry, select **Add client**. Enter the private IPv4 address, subnet or range, leave the status enabled and use **Local policy only** for a device already on a connected LAN. Adding an address to a RouterOS list can change interception or panel access.

Choose **Policy → Helsinki** and **Save to draft**. The panel generates a name from the address.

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

## Refreshing LAN networks

The **upper Refresh button** in Container clients reconciles LAN networks and panel port forwarding with RouterOS. It **applies changes through the queue immediately**. Check the report for added, removed and preserved networks, management addresses and conflicts on port 19091. For lease information alone, use the lower DHCP refresh.

<a name="dns"></a>

## Check DNS

1. In **DNS**, select the active scenario. Selecting a scenario for inspection does not activate it. **RealIP** returns actual addresses. **FakeIP** may return addresses from `198.18.0.0/16` for names routed to the container.
2. For a built-in scenario, save the mode and apply the draft. A subscription scenario's apply button sends the change to the queue immediately.
3. Expand **DNS check**, enter a domain without a URL scheme, select **A · IPv4** and click **Check DNS**. Compare **Mihomo · DNS** with RouterOS. For a personal policy, run `nslookup example.org` on the device as well.

![Sample FakeIP result from the container and the real address from RouterOS](images/en/dns-check.png)

A browser using its own encrypted DNS can bypass redirection of TCP and UDP port 53. If results appear stale, clear the DNS caches and open a new connection. To add a local host, create a local DNS record for `nas.home.arpa` with your NAS address, save and apply it. Verify with `nslookup nas.home.arpa`.

## Restore shared routing

For a personal assignment select **Default scenario**. For a fixed exit return the route to scenario rules. Verify the policy and apply the draft. Removing a client row preserves the existing DHCP lease. **Release** in DHCP removes a static lease when applied. Cancel a pending DHCP change in its row to avoid discarding unrelated draft changes.
