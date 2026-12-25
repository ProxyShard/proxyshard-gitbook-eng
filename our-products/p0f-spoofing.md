---
description: "p0f network fingerprint spoofing to align proxy TCP/IP characteristics with the selected operating system."
icon: fingerprint
---

# Network fingerprint spoofing (p0f)

## What p0f is and why it matters

A site can use TCP/IP settings to infer which operating system initiated a connection. These settings include TTL, MSS, TCP window size, and TCP options. Together they form a network fingerprint.

When you use a proxy, the proxy server connects to the site. For example, a browser running on Windows may report Windows in its `User-Agent` while the proxy’s network fingerprint matches Linux.

## How ShardX solves this

We added the ability to **spoof the p0f fingerprint** directly from the dashboard. You select the required OS, and the proxy server starts sending network packets with the corresponding TCP/IP fingerprint.

Available spoofing options:

| Value          | Description                 |
| -------------- | --------------------------- |
| **Unset**      | Default fingerprint (Linux) |
| **Windows 10** | Windows 10 fingerprint      |
| **Windows 11** | Windows 11 fingerprint      |
| **Mac OS**     | macOS fingerprint           |
| **Linux**      | Linux fingerprint           |
| **iOS**        | iOS fingerprint             |
| **Android**    | Android fingerprint         |

### ISP and Datacenter proxies

Open the order, click `p0f`, and select the required OS for each IP. The setting works the same way for ISP and Datacenter proxies.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-datacenter-isp_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-datacenter-isp_white.png" alt="p0f settings for ISP and Datacenter proxies">
  </picture>
</figure>

### Mobile proxies

In the `Signature` field, select the OS whose fingerprint the proxy should use. After changing the setting, restart the proxy with `Restart`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-mobile_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-mobile_white.png" alt="Network fingerprint selection for a Mobile proxy">
  </picture>
</figure>

Some Mobile proxy locations do not support p0f spoofing. See [Limitations](restrictions.md) for the current list.

### Premium Residential

For Premium Residential, the `Device OS` parameter filters the proxy pool by the device operating system. It filters the pool rather than spoofing the network fingerprint.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-premium-residential_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-premium-residential_white.png" alt="Filtering Premium Residential proxies by Device OS">
  </picture>
</figure>

The availability of `Device OS` depends on the location. See [Limitations](restrictions.md) for details.

{% hint style="warning" %}
Before changing p0f, close all connections through the proxy. Existing connections will continue to use the previous fingerprint and may prevent the new setting from taking effect. After changing p0f, wait 2-3 minutes before reconnecting.
{% endhint %}

## Verification during sign-up

We tested sign-up with the [Vision Browser](../setup-guides/antidetect-browsers/vision-browser.md) developer. We kept the same browser profile and changed the p0f setting. In one case the service asked us to scan a QR code. In another it requested a phone number.

The service decides how to verify each sign-up and may ask for an extra check even when you register manually. A request to scan a QR code or provide a phone number alone cannot tell you whether the connection is secure.

## Example setup

* [Vision Browser](../setup-guides/antidetect-browsers/vision-browser.md) or the free [ShardBrowser](shardx-launcher.md). Both browsers support UDP.
* [ShardX ISP proxies](isp-proxies.md) with p0f enabled.

The browser reports system information to the site. The p0f setting changes the network fingerprint of the connection. The ISP proxy provides an IP address registered to a residential internet provider.

## Where it is available

p0f spoofing and device filtering are available on the following products:

* [Datacenter proxies](datacenter-proxies.md)
* [ISP proxies](isp-proxies.md)
* [Mobile proxies](mobile-proxies.md)
* [Premium Residential](residential-proxies/premium-residential.md) - device filtering through the [Device OS](residential-proxies/#proxy-configuration) parameter, without p0f spoofing

{% hint style="warning" %}
p0f spoofing is not available on some [Mobile proxies](mobile-proxies.md). See the full list of restrictions on the [Limitations](restrictions.md) page.
{% endhint %}
