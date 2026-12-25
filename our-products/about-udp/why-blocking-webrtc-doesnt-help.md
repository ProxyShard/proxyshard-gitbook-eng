---
description: "Why a WebRTC test may show no IP address when WebRTC is disabled and how to check whether traffic goes through the proxy."
icon: arrow-down-right
---

# What happens when you block WebRTC

If you disable WebRTC, the IP field on the test page may be blank. The browser did not provide an address for the connection. This result cannot tell you whether UDP traffic goes through the proxy.

To check whether WebRTC traffic goes through your SOCKS5 proxy, enable WebRTC and [compare the IP addresses](webrtc-leak-check-tools.md). Both the app and the proxy must support `UDP ASSOCIATE`.

UDP is available across all ShardX product lines, with restrictions for certain products, locations and devices. See the current summary on the [About the UDP protocol](README.md#products-with-udp-support) page and compatible applications under [Software solutions for enabling WebRTC](webrtc-software-solutions.md).
