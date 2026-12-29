---
description: "p0f network fingerprint spoofing to align proxy TCP/IP characteristics with the selected operating system."
icon: fingerprint
---

# Network fingerprint spoofing (p0f)

## What p0f is and why it matters

A site can use TCP/IP settings to infer which operating system initiated a connection. These settings include TTL, MSS, TCP window size, and TCP options. Together they form a network fingerprint.

Suppose you open `example.com` on a Windows 11 computer. Your browser reports Windows in the `User-Agent` header. The proxy server runs Linux and establishes the TCP connection to the site. With `p0f` set to `Unset`, the site sees a Linux network fingerprint.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-default_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-default_white.svg" alt="With p0f set to Unset, example.com sees Windows in the User-Agent header and a TCP/IP fingerprint typical of Linux.">
  </picture>
</figure>

## How ShardX solves this

In the ShardX dashboard, you can choose the network fingerprint your proxy uses by selecting an operating system.

In the second diagram, `p0f` is set to `Windows 11`. The proxy server still runs Linux, but the `User-Agent` header and the TCP/IP fingerprint now both indicate Windows.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-windows_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-windows_white.svg" alt="The Linux proxy uses a Windows 11 fingerprint. At example.com, both the User-Agent header and the TCP/IP fingerprint indicate Windows.">
  </picture>
</figure>

The default `p0f` setting is `Unset` (Linux). You can also select `Windows 10`, `Windows 11`, `Mac OS`, `Linux`, `iOS`, or `Android`.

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

## How to check your network fingerprint

Open [ShardX p0f Checker](https://shardx.com/p0f-checker) through the proxy you want to test. Compare the two fields.

* `Connection says` shows the operating system identified from the TCP/IP parameters.
* `Browser says` shows which operating system your browser reports.

If both fields show Windows, the results match. The network fingerprint may not reveal the exact OS version.

## Verification during sign-up

We tested sign-up with the [Vision Browser](../setup-guides/antidetect-browsers/vision-browser.md) developer. We kept the same browser profile and changed the p0f setting. In one case the service asked us to scan a QR code. In another it requested a phone number.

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
