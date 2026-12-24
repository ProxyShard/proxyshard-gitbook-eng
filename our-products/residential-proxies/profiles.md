---
description: "Create a proxy profile, connect with credentials or an IP address, set a traffic limit, and change the IP using a link."
icon: sliders
---

# Profiles

A profile stores your proxy settings in the dashboard. If you change the city in a profile, the next connection will use an IP in the new city. You can keep the same connection string in all your apps.

Profiles are available for upgraded Standard and Premium orders. To give a colleague separate credentials and track their usage, create a [user](users.md).

## Create a profile

In your Premium order, open [Profiles](https://dashboard.shardx.com/en/residential-premium?tab=profiles) and click `Add profile` in the upper right.

<figure><img src="../../.gitbook/assets/residential-profiles-empty.png" alt="Profiles tab before you add a profile, with Add profile in the upper right"></figure>

In `Create profile`, enter a name and choose your connection settings.

<figure><img src="../../.gitbook/assets/residential-profiles-create.png" alt="Create profile form with location, session, access, and traffic settings"></figure>

| Field | What to enter |
| --- | --- |
| `Name` | A name you can recognize in the list, such as `Chile — Windows`. |
| `Country`, `Region`, `City` | Choose the country, region, and city of the exit IP. Leave `Random` in any field you don't need to specify. |
| `ISP` | On Premium, select a provider after choosing a country. You can skip the region and city. |
| `ISP type` | On Premium, choose `Any` for any residential ISP or `Mobile` for a mobile operator. |
| `Session` | Select `Rotating` to allow a different IP on each new connection or `Sticky` to keep one IP for the session. |
| `Session mode` | Appears on Premium when you select `Sticky`. Controls what happens if the device stops responding. |
| `Device OS` | On Premium, choose a device operating system such as `Windows`. Leave `Unset` to allow any OS. |
| `Access` | Choose `Login and password` to use credentials or `IP whitelist` to allow connections from specific IP addresses. |
| `Traffic limit (GB)` | Enter the maximum number of GB the profile can use. Leave this blank to allow the profile to use all remaining order traffic. |

### What happens if the device goes offline

In a Premium profile, select `Session → Sticky`. The `Session mode` field gives you two options.

* `Default(after 5sec)`. If the device stops responding for more than five seconds, the proxy can switch to another IP.
* `Static`. The proxy waits for the same device to come back online. You can't connect while it's offline. The session keeps its IP until the session lifetime (`TTL`) expires.

In the main proxy generator, `Static` corresponds to [Static IP](how-to-use-residential-proxies.md).

## Connect with a username and password

Under `Access`, select `Login and password` and click `Create`. Connect with the profile username starting with `rp_…` and the order password. Leave the location and session mode out of the username.

## IP authentication

To connect without credentials, use the public IP of the computer or server that connects to ShardX. Use `Country` to choose the exit location that websites see.

1. Under `Access`, select `IP whitelist`.
2. In `Allowed IPs`, enter up to 64 addresses or subnets, one per line. Use your own addresses. An individual IP looks like `203.0.113.7` and a subnet in CIDR notation looks like `198.51.100.0/24`.
3. Click `Create`.

<figure><img src="../../.gitbook/assets/residential-profiles-ip-whitelist.png" alt="Profile for Chile using Besthost Spa, Rotating sessions, Windows devices, and IP authentication"></figure>

With `Rotating` and `Windows` selected, the proxy looks for Windows devices on the Besthost Spa network in Chile. The exit IP can change with each new connection. The address in `Allowed IPs` stays the same.

{% hint style="info" %}
If you allow your office's public IP, every device that uses that IP to reach the internet can connect to the profile port.
{% endhint %}

## Copy the connection string

On the `Profiles` tab, find the profile in the `Name` column. Check the country and provider under `Location`. Above the list, select a string format and a protocol, either `HTTP` or `SOCKS5`. Under `Endpoint`, click `Copy string` and paste the string into your [app](../../setup-guides/getting-started.md).

<figure><img src="../../.gitbook/assets/residential-profiles-list.png" alt="Profile showing the server and port, allowed IP, rotation link, location, and remaining traffic"></figure>

If your app has separate fields and you use IP authentication, enter the server and port from your profile's `Endpoint` column. The screenshot shows `relay-eu.shardx.com` and port `10000`. HTTP and SOCKS5 use the same port. Leave the username and password blank.

If you can't connect, check that your device's public IP is listed under `Access`. It may change when you switch from your office network to your home network.

## Edit a profile

Click `⋮` at the right of the profile row and choose the edit option. You can edit the same fields you filled in when creating the profile. Save your changes. New connections will use the updated settings.

For example, if your server's public IP changes, replace the old address in `Allowed IPs`. Editing the list keeps the same profile port.

## Traffic limits

All connections share the order’s traffic. Setting a profile limit doesn’t reserve any of it. Under `Traffic limit (GB)`, the first number shows how much of the profile’s allowance remains. The second shows its limit. Check `Traffic remaining` at the top to see how much traffic the order has left.

The screenshot shows 12 GB left out of 12 GB for the profile, but only 5 GB left on the order. The profile can use up to 5 GB before you top up. If other connections use 1 GB, the profile can use at most 4 GB.

If the profile reaches its limit while the order still has traffic, open the profile via `⋮`, increase `Traffic limit (GB)`, and save. If the order runs out of traffic, click `Add Traffic` and [top up the order](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Change the IP using a link

In `Sticky` mode, you can change the IP before the session ends. The link appears in `IP rotation link` after you create the profile.

1. Click the copy icon next to the link. If your app has an IP rotation URL field, paste the link there.
2. When you need a new IP, trigger rotation in the app or open the link once in your browser. The profile's active connections will reconnect.

In `Rotating` mode, shown in the screenshot, the proxy selects an IP for each new connection. You can skip the link.

{% hint style="warning" %}
Anyone with the link can change the profile's IP. If you shared it by mistake, click `Reissue`. This creates a new link and disables the old one.
{% endhint %}

Use the link at most once per second. For API instructions on changing limits, revoking links, and deleting profiles, see [Profiles and IP rotation](../../proxyshard-api/residential/profiles.md).
