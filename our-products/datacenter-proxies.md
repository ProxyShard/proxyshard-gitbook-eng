---
description: "ShardX datacenter proxies with dedicated IPs: available locations, specifications, restrictions, and use cases."
icon: server
---

# Datacenter proxies

ShardX Datacenter proxies support many simultaneous connections. Each IPv4 address is **exclusive to one customer for the entire rental period**. All locations support UDP.

{% embed url="https://dashboard.shardx.com/en/datacenter-proxy" %}

Step-by-step purchase and payment guide: [Purchasing Datacenter proxies](../site-navigation/buying-and-renewing/buying-datacenter-proxies.md).

Sustained heavy use may lead to speed limits. Before ordering, review the [product limits](restrictions.md) and [ShardX Terms and Conditions](https://shardx.com/terms).

## Characteristics

| Parameter      | Value                                                                     |
| -------------- | ------------------------------------------------------------------------- |
| IP type        | IPv4                                                                      |
| IP allocation | Exclusive to one customer throughout the rental |
| Connection limit | 2,500 per IP                                                            |
| [UDP support](about-udp/) | Available                                                         |
| [p0f support](p0f-spoofing.md) | Available (with monthly rental, +$0.3 / IP)                  |
| [Latency masking](latency-masking.md) | $0.15 per slot per month |
| Price          | **$0.3** / 3 days · **$0.4** / week · **$0.7** / half-month · **$1.2** / month |

## Available locations

* 🇩🇪 Germany
* 🇫🇷 France
* 🇬🇧 United Kingdom
* 🇲🇩 Moldova
* 🇳🇱 Netherlands
* 🇵🇱 Poland
* 🇺🇦 Ukraine
* 🇪🇸 Spain

## How to purchase

1. Open `Datacenter Proxy`.
2. Select a country in `Proxy region`.
3. Select the rental period in `Billing cycle`.
4. Enter the quantity in `Number of proxies`.
5. Enable `Auto renew` if you want the order to renew automatically.
6. To use p0f, turn on `Enable p0f settings` and enter the number of p0f slots in `Total slots`.
7. Under `Optional add-ons`, review the `Enable latency masking` setting. It’s on by default and adds one paid slot per IP address. Turn it off if you don’t need masking.
8. If you have a promo code, enter it in `Promocode` and click `Apply`.
9. Review the total in `Checkout` and click `Buy now`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/datacenter-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/datacenter-purchase-form_white.png" alt="Purchasing Datacenter proxies">
  </picture>
</figure>

Payment and renewal are covered in [Purchasing Datacenter proxies](../site-navigation/buying-and-renewing/buying-datacenter-proxies.md).

{% hint style="info" %}
After payment, allow 1-2 minutes for the order to synchronize and the proxies to start working.
{% endhint %}

## Order fields

<figure>
  <picture>
    <source srcset="../.gitbook/assets/datacenter-order-details_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/datacenter-order-details_white.png" alt="Datacenter proxy order fields">
  </picture>
</figure>

* `Status` shows the order state: `Active`, `On-hold`, or `Canceled`.
* `Product tag` adds a label that you can use to find the order in product lists.
* `User ID` identifies the order internally and may be requested by support.
* `Proxy Region` shows the selected country.
* `p0f slots` shows the active p0f slots and the change scheduled for the next billing period.
* `Username` and `Password` contain the credentials. `Regenerate` creates a new password, so existing proxy strings stop working.
* `Billing cycle`, `Next due date`, `Price`, and `Next charge` show the rental term and the next payment.
* `Auto-renew proxy` controls automatic renewal. The same settings are available through `Manage renewal`.
* In the p0f and latency masking settings, you can select a network fingerprint and turn latency masking on or off for each IP.
* Click `Buy p0f slots` to purchase more p0f slots. Latency masking slots are sold separately.
* In `Proxy List`, the `HTTP` / `SOCKS5` switch only changes the displayed proxy string format. Both protocols use the same port, and the switch remains for compatibility with older setups. You can copy the list with `Copy all` or download it with `Export All`.

{% hint style="danger" %}
An order with the `Canceled` status cannot be restored. After the paid period ends, a monthly order remains available for renewal for three days. An order with a shorter billing period remains available for renewal for up to three hours. The order is then deleted, and neither the order nor the same IP address can be recovered.
{% endhint %}

## Latency masking

[Latency masking](latency-masking.md) matches the proxy’s TCP response time to your browser’s response time. It works with both HTTP and SOCKS5.

Each slot costs $0.15 per month and covers one IP address. You can buy slots at checkout or later in the p0f and latency masking settings. To move a slot to another IP in the same order, turn off masking on the original IP and turn it on for the new one.

## Suitable use cases

Use Datacenter proxies to monitor site availability, collect public catalog data, track prices, and run load tests on your own APIs. Other use cases include working with cryptocurrency exchanges and Polymarket.

## Pros and cons of Datacenter proxies

#### <mark style="color:green;">Pros:</mark>

* **Wide channel in a Tier 4 data center** with the lowest possible latency
* Your **static IP** stays the same throughout the rental period, including any renewals.
* **p0f and UDP support**
* **Low price** - the most affordable option among all products
* **Flexible rental periods** - from 3 days to a month
* **High stability and availability**

#### <mark style="color:red;">Cons:</mark>

* Geolocation databases typically label datacenter IPs as `DC` or `Hosting`.
* Some services restrict access from datacenter IPs. Check the service’s rules before ordering.

{% hint style="info" %}
See the [setup guides](../setup-guides/getting-started.md) for proxy configuration instructions.
{% endhint %}
