---
description: "ShardX residential proxies: compare Standard, Premium, and Unlimited plans, locations, pricing, and rotation modes."
---

# Residential proxies

<mark style="color:purple;">Residential proxies</mark> let you connect to the internet using the IP addresses of devices on home networks.

Already have an order? [Go to proxy configuration](#proxy-configuration).

## How to purchase

Before you buy, [compare plans](#plans) and [check that your country is available](#available-countries).

{% embed url="https://dashboard.shardx.com/en/residential-main" %}

1. Under `Residential Proxy`, select `Standard`, `Residential Premium`, or `Unlimited`.
2. For `Standard` or `Residential Premium`, enter the number of gigabytes. For `Unlimited`, choose a subscription period.
3. If you have a promo code, enter it in `Promocode` and click `Apply`.
4. Check the total and click `Buy now`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-purchase-form_white.png" alt="Purchasing residential proxies">
  </picture>
</figure>

On the invoice, check `Total amount` and click `Pay with Wallet`. Once you’ve paid, [set up your proxy](#proxy-configuration).

Payment and adding traffic are covered in [Purchasing residential proxies](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## How the plans differ <a href="#plans" id="plans"></a>

With **Standard** and **Premium**, you pay per gigabyte. With **Unlimited**, you choose a subscription period and get unlimited traffic. Choose **Premium** if you need a specific provider, a particular device OS, or `Static IP` mode.

| Parameter            | [Standard](standard-residential.md) | [Unlimited](unlimited-residential-proxy.md) | [Premium](premium-residential.md) |
| -------------------- | ------------------------------------ | ------------------------------------------- | --------------------------------- |
| Pool size            | 300k - 400k                          | 300k - 400k (= Standard)                    | 3.8M - 4.6M                       |
| Max connections      | 35,000                               | 5,000                                       | -                                 |
| Max speed            | Not limited                          | 75 Mbps                                     | Not limited                       |
| [UDP support](../about-udp/) | Yes, with [port restrictions](../restrictions.md) | Yes, with [port restrictions](../restrictions.md) | Yes, [except in certain cities and in some sessions on macOS and iOS](../restrictions.md) |
| [Device OS filtering](../p0f-spoofing.md) | Not available | Not available | Available |
| [Speed and Fallback](how-to-use-residential-proxies.md) | Available | Not available | Available |
| [ISP and ISP type](how-to-use-residential-proxies.md) | Not available | Not available | Available |
| [Session modes](how-to-use-residential-proxies.md) | Sticky, Rotating | Sticky, Rotating | Sticky, Rotating, Static IP |
| Unlimited plan       | Not available                        | Available                                   | Not available                     |
| Billing              | Per GB (Pay as you go)               | Day / Week / Half-month / Month             | Per GB (Pay as you go)            |
| Price                | **$2 / GB**                          | **$30** / day · **$199** / week · **$399** / half-month · **$699** / month | **$3 / GB** |

{% hint style="info" %}
Unused traffic does not expire at the end of the month. It remains on the order until it is fully used.
{% endhint %}

{% hint style="warning" %}
If a device goes offline, a `Sticky` session can move to another IP. On Premium, `Static IP` keeps the same IP, but the connection may be unavailable. For one address throughout the rental period, see [datacenter proxies](../datacenter-proxies.md) or [ISP proxies](../isp-proxies.md).
{% endhint %}

[Residential proxy restrictions](../restrictions.md)

## Available countries <a href="#available-countries" id="available-countries"></a>

### Standard and Unlimited Residential

**165 countries** and the `Random` option for automatic country selection are available.

{% content-ref url="available-countries.md" %}
[available-countries.md](available-countries.md)
{% endcontent-ref %}

### Premium Residential

**214 countries** are available.

{% content-ref url="premium-available-countries.md" %}
[premium-available-countries.md](premium-available-countries.md)
{% endcontent-ref %}

## Proxy configuration

[Open your order](https://dashboard.shardx.com/en/residential-premium) and go to the `Configuration` tab. To get your first proxy, choose a country and click `Generate proxy`. You can leave the other settings as they are.

1. Under `Location`, open `Country` and select a country. If any country will do, leave it set to `Random` as shown below.
2. Scroll down to `Connection` and click `Generate proxy` in the lower right.
3. The `Proxy List` will appear below the button. Copy the entire line and paste it into the proxy settings in your [browser or app](../../setup-guides/getting-started.md).

{% hint style="warning" %}
**Reloading the page clears `Proxy List`.** Clicking `Generate proxy` again replaces the previous list. Before you do either, click `Copy all` to copy the strings or `Export All` to save them to a file.
{% endhint %}

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-quick-start_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-quick-start_white.png" alt="Three steps on the Configuration tab. 1. Choose a country from the Country list. 2. Click Generate proxy. 3. Copy the connection string from Proxy List.">
  </picture>
</figure>

If your app asks for the server address, port, username, and password separately, see [how to fill in each field](connection-string.md).

### Location and session settings

If you only need to choose a country, you’re done. To get an IP from a particular city or provider, change the corresponding field and click `Generate proxy` again.

The examples below use Premium. The numbers in the tables match the labels in the screenshots.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-configuration_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-configuration_white.png" alt="Configuration tab on Premium. Numbers 1 and 2 mark the order settings, 3 to 7 the location and provider, and 8 to 11 the session and filters.">
  </picture>
</figure>

| No. | What each setting does and when to change it |
| --- | --- |
| 1 | `Save preset` saves your settings. Next time, select the preset from the `Custom` menu and click `Generate proxy`. Click the trash icon to delete the preset. Save the strings from `Proxy List` separately. |
| 2 | `Regenerate password` changes the order password. If someone else learns your password, click this button and update the password in your apps. The old password will stop working for new connections. [Sub-users](users.md) keep their own passwords. |
| 3 | `Country` sets the country of the proxy IP. Start typing a country name in `Search...` and select it from the list. Leave `Random` selected if the country doesn’t matter. |
| 4 | `Region` narrows the search to one region, such as a US state. Leave it set to `Random` to search the entire country. |
| 5 | `City` lets you select a city within the region. Leave it set to `Random` if any city in that region will do. |
| 6 | `ISP` on Premium lets you select a provider without specifying a city. To find Vodafone IPs anywhere in Germany, select `Germany` under `Country` and `Vodafone Germany` under `ISP`. Leave `Region` and `City` set to `Random`. |
| 7 | `ISP type` on Premium lets you choose a network type without specifying a provider. Select `Mobile` for mobile carriers or `Any` for any home internet provider. |
| 8 | `Session` determines when the IP can change. Keep `Sticky` to use the same IP during a session. The IP may change if the device goes offline. Select `Rotating` if the IP can change with each new connection. On Premium, choose `Static IP` if you need to keep the same IP even when the device disconnects. |
| 9 | `TTL` sets the session length in seconds. A value of `0` means 24 hours. You can enter a value from 60 to 86,400 seconds. For a 30-minute session, enter `1800`. |
| 10 | `Speed` on Standard and Premium filters devices by speed. Leave it set to `Off` if speed doesn’t matter. Choose `Medium` for at least 10 Mbps or `High` for at least 25 Mbps. The speed filter doesn’t apply in `Rotating` mode. |
| 11 | `Device OS` on Premium limits the search to devices running a particular operating system, such as `Windows` or `Android`. Leave it set to `Unset` to allow any OS. |

**What happens if the device goes offline in `Static IP` mode?** The session stays tied to that device until the `TTL` expires. You can’t connect through the session while the device is offline. If it comes back online before the session ends, you keep the same IP. Once the `TTL` expires, the proxy selects another device for the next connection.

### Number of available devices

The `High`, `Medium`, and `Low` labels next to countries, regions, cities, and providers indicate how many devices are available.

| Label in `Country` | Available devices in the country |
| --- | --- |
| `High` | 5,000 or more |
| `Medium` | 100 to 4,999 |
| `Low` | Fewer than 100 |

The thresholds differ for regions (`Region`), cities (`City`), and providers (`ISP`). To filter by device speed, use `Speed` (10).

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-country-availability_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-country-availability_white.png" alt="Country menu with a search field and the High, Medium, and Low device availability labels highlighted on the right.">
  </picture>
</figure>

If a provider has few devices in a city, set `City` to `Random`. The proxy will search for devices on that provider’s network throughout the selected region.

### What if no device meets the speed requirement?

When you select `Medium` or `High` under `Speed`, the `Fallback` field appears. It determines whether you can connect through a slower device. Suppose you select `Speed → High` and only two devices match your other settings. Their speeds are 12 and 17 Mbps.

* Keep `Best` (the default) if a slower connection is acceptable. The proxy will select the 17 Mbps device because it comes closest to 25 Mbps.
* Select `Off` if you need at least 25 Mbps. In this example, the connection will fail until a device that meets the threshold becomes available.

Choosing `Speed → Off` hides `Fallback`. See [Sessions and filters](how-to-use-residential-proxies.md) for more examples.

## Connection string format

Check which protocol and string format your app accepts. Choose the protocol under `Connection` before you generate the strings. Once they appear in `Proxy List`, you can change their format.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-connection-list_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-connection-list_white.png" alt="Numbers 12 to 18 mark the Connection fields and the Generate proxy button. Numbers 19 to 21 mark the format, the generated string, and the export button in Proxy List.">
  </picture>
</figure>

| No. | What each setting does and when to change it |
| --- | --- |
| 12 | `Protocol` sets the connection protocol. Select the same option as in your app, such as `HTTP` or `SOCKS5`. |
| 13 | `Relay` selects the server you use to connect to ShardX. Try another server if your connection keeps dropping. `Country` (3) still determines the country of the exit IP. |
| 14 | `Port` lists the available ports. Select one and enter the same number in your app, for example `8080` as shown above. |
| 15 | `Host` displays the server address automatically. Copy it if your app has a separate field for the server. |
| 16 | `Amount` sets how many strings to generate. Leave it at `1` for a single proxy or enter `10` for ten strings. |
| 17 | `UDP` selects only devices that support UDP. If your app requires UDP, select `SOCKS5`, turn on `UDP`, and configure `UDP ASSOCIATE` in the app. The filter works in `Sticky` mode and, on Premium, in `Static IP` mode. In `Rotating` mode or with the switch off, the proxy skips the UDP support check. |
| 18 | `Generate proxy` creates strings with your settings. If you change the country or other settings, click it again and copy the new strings. |
| 19 | `Format` sets the order of the fields. Choose `ip:port:login:password` if your app expects the address, port, username, and password in that order. |
| 20 | `Proxy List` shows the generated strings. Copy one entire line or click `Copy all` to copy the list. Reloading the page clears the list. |
| 21 | `Export All` saves the list to a file. Use it before reloading the page or generating a new list if you need the current strings later. |

Strings you’ve already copied keep their settings and continue to work as long as the credentials are valid.

## Profiles and users

* Use [Profiles](profiles.md) to save location and session settings, allow passwordless IP access, limit traffic, and get an IP rotation link.
* Use [Users](users.md) to issue separate credentials to a colleague, set a traffic limit, and track usage.

## Statistics

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-statistics_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-statistics_white.png" alt="Residential proxy statistics">
  </picture>
</figure>

1. Open the `Statistics` tab.
2. Select the period for `Traffic Statistics`.
3. Select the period for `Requests Statistics` separately.

Data can take 10–20 minutes to appear and is kept for one month. Use the API to check [traffic usage by domain and the number of open connections](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-analytics-kind) or view [statistics for a single user](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind).

## Suitable use cases

Social media and multi-accounting, crypto exchanges (Binance, Bybit and others), Polymarket, web scraping, SEO monitoring, ad verification, e-commerce analytics, price monitoring, geo-targeted website testing.

## Pros and cons of Residential proxies

#### <mark style="color:green;">Pros:</mark>

* **Flexible billing** - Pay as you go or an unlimited subscription (Unlimited)
* **IP rotation** - change addresses on demand or by timer (TTL)
* **Wide geo-targeting** - select country, region, city and operator
* **Home-origin addresses** - IPs are registered to home ISPs
* **UDP support** - available on Standard, Unlimited and Premium subject to product restrictions

#### <mark style="color:red;">Cons:</mark>

* **Possible speed drops** - performance depends on the end device's internet connection; this is inherent to this proxy type
* **Dynamic IP** - the address may change at any moment; if you need a static IP, see [ISP](../isp-proxies.md) or [Datacenter](../datacenter-proxies.md)
* **p0f spoofing is unavailable** - Premium Residential offers only [Device OS filtering](../p0f-spoofing.md)
* **UDP restrictions.** Standard and Unlimited allow only certain UDP ports. On Premium, UDP may be unavailable in some cities and in some sessions on macOS and iOS. [See UDP restrictions](../restrictions.md)

{% hint style="success" %}
Need a static address with UDP? Choose [ISP proxies](../isp-proxies.md).
{% endhint %}

{% hint style="info" %}
See the [setup guides](../../setup-guides/getting-started.md) for proxy configuration instructions.
{% endhint %}
