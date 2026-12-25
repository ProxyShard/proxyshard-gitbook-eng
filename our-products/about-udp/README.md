---
description: "When to use UDP, how to connect through SOCKS5 and how to check the IP address WebRTC uses."
icon: shield-exclamation
---

# About the UDP protocol

### **Contents**

* [How WebRTC can expose an IP address](how-webrtc-leak-works.md)
* [How to check for WebRTC leaks or WebRTC functionality](webrtc-leak-check-tools.md)
* [What happens when you block WebRTC](why-blocking-webrtc-doesnt-help.md)
* [How to install Tampermonkey and the WebRTC debug script](tampermonkey-webrtc-debug.md)
* [Results of our field tests](field-test-results.md)
* [Software solutions for enabling WebRTC](webrtc-software-solutions.md)
* [Products with UDP support](#products-with-udp-support)
* [FAQ](../../faq-and-support/faq/)

## Why UDP support matters

Many online games use UDP, as does QUIC, the transport protocol behind HTTP/3. Browsers can also send WebRTC traffic over UDP. If an app sends those packets directly, the service may see your network’s public IP even when the page loads through a proxy.

Check whether your game or app supports UDP over SOCKS5 and [whether your plan allows the destination port it uses](../restrictions.md).

## Products with UDP support

| Product | UDP support |
| --- | --- |
| [Datacenter](../datacenter-proxies.md) | Available in all locations |
| [ISP](../isp-proxies.md) | Available in all locations |
| [Mobile](../mobile-proxies.md) | Available |
| [Standard Residential](../residential-proxies/standard-residential.md) | Yes, with [port restrictions](../restrictions.md) |
| [Unlimited Residential](../residential-proxies/unlimited-residential-proxy.md) | Yes, with [port restrictions](../restrictions.md) |
| [Premium Residential](../residential-proxies/premium-residential.md) | Yes, [except in certain cities and in some sessions on macOS and iOS](../restrictions.md) |

To carry UDP traffic, use SOCKS5 and an application that supports `UDP ASSOCIATE`. Compatible options are listed under [Software solutions for enabling WebRTC](webrtc-software-solutions.md).

See [Limitations](../restrictions.md) for the complete list of exceptions and blocked ports.
