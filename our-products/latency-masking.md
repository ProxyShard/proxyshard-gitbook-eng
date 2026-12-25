---
description: "How latency masking works on ShardX datacenter and ISP proxies. See test results for an ISP proxy in Spain and learn how to manage masking per IP in the dashboard or via the API."
icon: timer
---

# Latency masking for datacenter and ISP proxies

ShardX developed its own latency masking technology for [datacenter proxies](datacenter-proxies.md) and [ISP proxies](isp-proxies.md). You can manage it in the dashboard or through the API.

Latency masking adjusts the proxy’s response time to match that of your browser. It works the same way with HTTP and SOCKS5.

## Why response times differ

Suppose you’re in Europe and both the proxy and the website’s server are in the US. The server measures the time between sending data and receiving a reply. This is the round-trip time (RTT).

At the **TCP** level, the proxy acknowledges the data. In this example, the proxy is close to the server, so the acknowledgment takes 20 ms.

Your browser responds to **HTTP/2 PING** over the encrypted TLS connection. The request travels through the proxy to your computer in Europe. The reply takes the same route back. The round trip takes 100 ms.

With a direct connection, your device sends both replies. On a stable network, the two measurements are usually close. In this example, the proxy introduces an 80 ms gap that an IP checker can use to identify a proxy connection.

## How latency masking works

The proxy delays its TCP acknowledgment to account for the time it takes to reach your device. From the website’s perspective, the proxy is now as far away as your computer. In the diagram, the proxy’s response time increases from 20 to 100 ms. The browser’s response time stays at 100 ms.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/latency-masking_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/latency-masking_white.svg" alt="Without masking, the website receives the TCP acknowledgment in 20 ms and the browser’s reply in 100 ms. With masking, both take 100 ms in this example.">
  </picture>
</figure>

When the two times match, the website can no longer identify a proxy from the difference in latency alone.

{% hint style="info" %}
The farther your device is from the proxy, the longer the website waits for acknowledgments. If latency is high, masking may slightly reduce download speeds.
{% endhint %}

## Test results for an ISP proxy in Spain

We tested an ISP proxy in Spain on [proxydetect.live](https://proxydetect.live/) before and after enabling latency masking. All five latency tests returned `Clean` on the second run.

| Test | Before | After |
| --- | --- | --- |
| TLS / TCP RTT Ratio Test | `Proxy` | `Clean` |
| HTTP/2 PING Ratio Test | `Proxy` | `Clean` |
| Latency vs Ping Test | `VPN` | `Clean` |
| Latency Test | `Proxy` | `Clean` |
| High Latency Test | `Clean` | `Clean` |

<figure>
  <img src="../.gitbook/assets/latency-masking-isp-spain-off.png" alt="With masking off, TLS / TCP RTT Ratio and HTTP/2 PING Ratio returned Proxy. Latency vs Ping returned VPN.">
  <figcaption><p>Masking off. Part of the proxydetect.live report</p></figcaption>
</figure>

<figure>
  <img src="../.gitbook/assets/latency-masking-isp-spain-on.png" alt="With masking on, all latency tests returned Clean.">
  <figcaption><p>Masking on. Results of the second test</p></figcaption>
</figure>

## How many slots to buy

Latency masking is a paid add-on. Each slot covers one IP address. If you have ten proxies and only need masking on three of them, buy three slots.

When you buy [datacenter proxies](../site-navigation/buying-and-renewing/buying-datacenter-proxies.md) or [ISP proxies](../site-navigation/buying-and-renewing/buying-isp-proxies.md), `Enable latency masking` is on by default under `Optional add-ons`. Your order includes one slot per IP.

To change the number of slots, click the pencil icon next to `Total slots` under `Enable latency masking` and enter the new quantity. If you don’t need masking, turn it off before you pay.

After payment, ShardX automatically enables masking on one IP for each slot you purchased.

## How to enable masking on an existing order

Open your order and go to the p0f and latency masking settings. You can buy more slots, choose which IPs use masking, and move slots between IPs in the same order.

1. If all slots are in use, turn off masking on an IP that no longer needs it.
2. Turn on masking for the IP you want to use.
3. Wait a few seconds and reconnect. Existing connections keep their previous settings.

You can also [turn masking on or off for one or more IPs through the ShardX API](https://docs.shardx.com/eng/shardx-api/datacenter-and-isp-proxies#post-user-api-orders-order_id-latency-mask-set).
