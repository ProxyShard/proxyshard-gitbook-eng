---
description: "Apps for using WebRTC through a SOCKS5 proxy with UDP support, including Vision, Octo Browser, and ShardBrowser."
icon: git-alt
---

# Software solutions for enabling WebRTC

#### Full WebRTC operation requires software that supports UDP ASSOCIATE.

Examples of supported software for different operating systems:

<mark style="color:purple;">**Antidetect browsers:**</mark>

* [<mark style="color:$success;">Vision</mark>](../../setup-guides/antidetect-browsers/vision-browser.md): an accessible and reliable paid browser with support for UDP, QUIC, Smart Fingerprint, and other useful features. More than 60% of teams on our website choose it.
* [Octo Browser](https://blog.octobrowser.net/udp-proxy-support-in-octo-browser): supports UDP over SOCKS5 starting with version 3.0.6. If the proxy supports UDP, a `UDP` icon appears next to the IP address after the connection check.
* [<mark style="color:$tint;">ShardBrowser</mark>](../shardx-launcher.md): our free, open-source browser with a wide selection of profiles and support for UDP and QUIC.

{% hint style="success" %}
For UDP traffic in [Vision](../../setup-guides/antidetect-browsers/vision-browser.md), [Octo Browser](https://blog.octobrowser.net/udp-proxy-support-in-octo-browser), or the free [ShardBrowser](../shardx-launcher.md), we recommend connecting to [ISP Proxy](https://dashboard.shardx.com/en/isp-proxy) over SOCKS5. ISP proxies also let you change the [p0f](../p0f-spoofing.md) network fingerprint.
{% endhint %}

<mark style="color:purple;">**Windows:**</mark>

* ProxiFyre + Windows Packet Filter
* Win2Socks
* Netch
* [ClashX](../../setup-guides/windows/clashx.md)
* [V2rayN](../../setup-guides/windows/v2rayn.md)

<mark style="color:purple;">**macOS:**</mark>

* [V2Box](../../setup-guides/ios-android/v2box.md)

<mark style="color:purple;">**iOS:**</mark>

* [V2Box](../../setup-guides/ios-android/v2box.md)
* [Potatso](../../setup-guides/ios-android/potatso.md)

<mark style="color:purple;">**Linux:**</mark>

* proxychains-NG + go-tun2socks
* redsocks-ng

<mark style="color:purple;">**Android:**</mark>

* Clash for Android
* SocksDroid
* [Super Proxy](../../setup-guides/ios-android/super-proxy.md)
* [V2Box](../../setup-guides/ios-android/v2box.md)

{% hint style="info" %}
The current list of applications is available in the [Setup guide](../../setup-guides/getting-started.md).
{% endhint %}
