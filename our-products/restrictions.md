---
description: "ShardX proxy restrictions, including prohibited use cases, connection limits, usage rules, and site availability."
icon: hand
---

# Restrictions

This page lists all current restrictions for our products.

***

## Blocking of specific websites

The following are unavailable through proxies:

* Banking websites (online banking, bank personal accounts)
* Government portals and websites, as well as websites in the `.gov` and `.edu` domains
* Payment processors: <mark style="color:purple;">Stripe</mark>, <mark style="color:purple;">PayPal</mark> (including <mark style="color:purple;">Yahoo</mark>)

This is a regulatory requirement aimed at limiting fraudulent activity. As a rule, this restriction **does not apply** to crypto services such as exchanges. Specific Premium Residential exceptions are listed below.

{% hint style="warning" %}
Applies to all products **except** [Mobile proxy](mobile-proxies.md).

Stripe and PayPal are available on Datacenter and ISP proxies.
{% endhint %}

Additional restrictions on Residential proxies:

* Microsoft and Apple services are unavailable on [Standard Residential](residential-proxies/standard-residential.md) / [Unlimited Residential](residential-proxies/unlimited-residential-proxy.md) / [Premium Residential](residential-proxies/premium-residential.md).
* Coinbase, CoinGate, and DeBank are also unavailable on Premium Residential.

***

## UDP on Residential proxies

### UDP port restriction for Standard and Unlimited

[Standard Residential](residential-proxies/standard-residential.md) and [Unlimited Residential](residential-proxies/unlimited-residential-proxy.md) support UDP in all locations. For now, UDP traffic is limited to destination ports `8443`, `8080`, `3478`, and `19302`.

This port restriction does not apply to [Premium Residential](residential-proxies/premium-residential.md). UDP is unavailable in some cities.

### Static IP and UDP support on macOS and iOS <a href="#static_mode2-and-macos-ios-devices" id="static_mode2-and-macos-ios-devices"></a>

In the Premium proxy generator, go to `Session & filters` and select `Session → Static IP`. The [proxy username](residential-proxies/connection-string.md) will include `-session_mode-2`. To select this mode (`static_mode2`) via the [profiles API](residential-proxies/profiles.md), send `"sticky": true` and `"session_mode": 2`.

In `Static IP` mode, the session stays tied to one device. If it goes offline, the connection stops. You can reconnect with the same IP if the device comes back online before the `TTL` expires. Once the `TTL` expires, the proxy selects a different device for the next connection. To get another IP right away, click `Generate proxy` and use the new connection string.

{% hint style="info" %}
Devices running **macOS and iOS** support UDP. We’re still updating some devices, so UDP may be unavailable in some sessions. If you need UDP, turn on the [UDP switch](residential-proxies/how-to-use-residential-proxies.md) under `Connection` before generating the proxy.
{% endhint %}

Filtering by `Device OS: macOS` or `iOS` significantly reduces the available pool. Combining the OS filter with a city and provider may leave no matching devices, especially in Tier 2 and Tier 3 countries.

***

## p0f switching on Mobile proxies

Device fingerprint spoofing (p0f) is unavailable in some countries and operators:

| Country                   | Operator        |
| ------------------------- | --------------- |
| United Kingdom :flag\_gb: | All operators   |
| Ireland :flag\_ie:        | Vodafone        |
| Germany :flag\_de:        | All operators   |
| France :flag\_fr:         | All operators   |
| Italy :flag\_it:          | Vodafone, WIND  |
| Poland :flag\_pl:         | Orange          |
| Indonesia :flag\_id:      | All operators   |
| New Zealand :flag\_nz:    | OneNZ           |
| Ukraine :flag\_ua:        | Life (Lifecell) |

In all other locations and operators, p0f switching works normally.

***

## Connection limit for Datacenter and ISP proxies

[Datacenter proxies](datacenter-proxies.md) and [ISP proxies](isp-proxies.md) have a limit of **2,500 connections per IP**.

## Bandwidth use on Datacenter and ISP proxies

ShardX may limit connection speeds during sustained heavy use. Violations of the service terms may result in suspended proxy access. See the [ShardX Terms and Conditions](https://shardx.com/terms) for details.

***

## Closed ports

{% hint style="info" %}
Applies to all products. IMAP (993) is available on Datacenter and ISP proxies.
{% endhint %}

To protect third-party services from attacks, we block connections to certain service ports. The table lists just a few examples.

| Port | Protocol |
| ---- | -------- |
| 21   | FTP      |
| 22   | SSH      |
| 23   | Telnet   |
| 25   | SMTP     |

***

## Restrictions on Unlimited Residential proxies

* Unlimited plans support up to 5,000 concurrent connections. The limit includes every connection state, such as `ESTAB`, `FIN_WAIT`, and others. It cannot currently be increased. Dedicated plans are still in development and are not yet available.
* Maximum speed per order = 75 **Mbps**
