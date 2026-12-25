---
description: "ShardX residential proxies: compare Standard, Premium, and Unlimited plans, locations, pricing, and rotation modes."
icon: house-signal
---

# Residential proxies

<mark style="color:purple;">Residential proxies</mark> are hosted on real home devices. They are ideal for working with many home-ISP IP addresses and support fine-grained targeting down to operator selection.\
You can review product restrictions [here](../restrictions.md).

{% hint style="info" %}
Unused traffic does not expire at the end of the month. It remains on the order until it is fully used.
{% endhint %}

{% hint style="warning" %}
If a device goes offline, a `Sticky` session can move to another IP. On Premium, `Static IP` keeps the same IP, but the connection may be unavailable. For one address throughout the rental period, see [datacenter proxies](../datacenter-proxies.md) or [ISP proxies](../isp-proxies.md).
{% endhint %}

{% embed url="https://dashboard.shardx.com/en/residential-main" %}

Step-by-step purchase and payment guide: [Purchasing residential proxies](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Plans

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

## Available countries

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

## How to purchase

1. Under `Residential Proxy`, select `Standard`, `Residential Premium`, or `Unlimited`.
2. For a traffic-based plan, enter the number of gigabytes.
3. If you have a promo code, enter it in `Promocode` and click `Apply`.
4. Check the total and click `Buy now`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-purchase-form_white.png" alt="Purchasing residential proxies">
  </picture>
</figure>

Payment and adding traffic are covered in [Purchasing residential proxies](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Proxy configuration

For a basic connection, select `Country` and click `Generate proxy`. See [Sessions and filters](how-to-use-residential-proxies.md) for ISP selection, session modes, `Speed`, `Fallback`, and the `UDP` toggle.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-settings_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-settings_white.png" alt="Residential proxy configuration">
  </picture>
</figure>

1. `Country` selects the country.
2. `Region` selects a region within the country.
3. `City` selects the city.
4. On [Premium Residential](premium-residential.md), choose the provider under `ISP` and the network type under `ISP type`. You can skip the region and city.
5. Under `Session`, select `Sticky` to keep one IP for a session or `Rotating` to allow a different IP on each new connection. On Premium, `Static IP` keeps the same IP even if the device disconnects.
6. `Protocol` selects `HTTP` or `SOCKS5`.
7. `Relay` changes the connection server. Use it only if you have connection issues.
8. `TTL` sets the session lifetime. In the dashboard, `0` means 24 hours. You can enter 60 to 86,400 seconds. For 30 minutes, enter `1800`.
9. `Device OS` filters the [Premium Residential](premium-residential.md) pool by the operating system of the device.
10. `Amount` sets the number of connection strings generated at once.
11. Turn on `UDP` to select only devices with UDP support in any session mode. When it's off, the proxy skips this check.
12. `Generate proxy` creates connection strings with the selected settings.
13. `Proxy List` displays the generated strings. Use `Format` to change their format and `Copy all` to copy the complete list.

On Standard and Premium, set `Speed` to `Medium` for at least 10 Mbps or `High` for at least 25 Mbps. The default `Fallback` setting is `Best`. If no device meets the threshold, the proxy selects the device with the closest available speed. If you need the specified minimum, choose `Fallback → Off`. The connection will then fail if no device meets the threshold.

If speed doesn't matter, leave `Speed → Off`. The `Fallback` setting then has no effect.

`Presets` stores reusable sets of settings. Configure the fields, click `Save preset`, and select the saved preset the next time you generate proxies.

{% hint style="warning" %}
Combining `Device OS` with city and provider targeting can reduce the available pool considerably. Suitable macOS or iOS devices may not be available in Tier 2 and Tier 3 countries.
{% endhint %}

{% hint style="warning" %}
In `Static IP` mode, the session stays linked to one device. If it goes offline, the proxy waits for it to return. You can reconnect with the same IP only if the device comes back online before the `TTL` expires. Once the `TTL` expires, the proxy selects a different device for the next connection.
{% endhint %}

{% hint style="danger" %}
`Regenerate password` changes the order password. Update it in your apps. The old password will no longer work for new connections. [Sub-users](users.md) keep their own passwords.
{% endhint %}

Each generation replaces the contents of `Proxy List`. Previously copied strings remain usable as long as their credentials are valid.

## Connection string format

On the `Configuration` tab, choose your settings and click `Generate proxy`. Under `Proxy List`, select `Format → ip:port:login:password` and click `Copy all`. Paste the connection string into your [browser or app](../../setup-guides/getting-started.md).

If the app has separate fields for the server, port, username, and password, see the [example](connection-string.md).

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
