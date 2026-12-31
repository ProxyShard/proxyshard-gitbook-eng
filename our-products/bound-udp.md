---
description: "How Bound UDP carries HTTP/3 and WebRTC traffic through ShardX proxies. Compare it with SOCKS5, set up ShardBrowser or Vision, or add support to your app."
icon: network-wired
---

# Bound UDP

**Bound UDP** lets an app exchange [UDP packets](about-udp/) with multiple servers through a single tunnel on an HTTP proxy. The proxy assigns a public IP address and UDP port to the tunnel. For example, if the app contacts several servers over IPv4, they all send their replies to the same IP address and port on the proxy.

In the diagram, a browser opens a site over [HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html#section-2). HTTP/3 uses QUIC, which runs over UDP. The browser sends QUIC packets to the proxy through an HTTP tunnel over TCP. The proxy then forwards them to the site over UDP.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/bound-udp-http3_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/bound-udp-http3_white.svg" alt="The browser sends QUIC packets to the ShardX proxy through a Bound UDP tunnel over TCP. The proxy communicates with the site over UDP.">
  </picture>
</figure>

## Why we added UDP support to HTTP proxies

You can use the same proxy address, port, username and password for HTTP/3 and WebRTC video calls as you do for regular web requests. Even if your network only allows TCP connections to the proxy, the browser can still send UDP packets through it.

**Time to first reply.** With SOCKS5, the app negotiates an authentication method, sends its username and password, then requests a UDP relay. Each step takes a separate round trip. With Bound UDP, the app includes its credentials in the request to open the tunnel. This saves two round trips to the proxy before the app can send its first packet.

**Encryption between the app and the proxy.** When you connect to an HTTPS proxy, [TLS protects](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00#section-5.2) your credentials, destination addresses and UDP payloads. Plain HTTP and SOCKS5 with username and password authentication do not encrypt this part of the connection on their own.

**Ports and router load.** With SOCKS5, an app typically needs a separate UDP socket alongside the TCP control connection. With Bound UDP over HTTP/1.1, a single TCP connection carries both commands and data.

Suppose an app connects to 100 different proxies and opens one relay or tunnel on each. With SOCKS5, the router tracks 100 TCP connections and 100 UDP flows. With Bound UDP, it tracks just 100 TCP connections. If the router keeps one entry per flow in its network address translation (NAT) table, that saves 100 entries in this example.

<details>

<summary>Why UDP can fail through a proxy and how Bound UDP helps</summary>

When an app connects to a [SOCKS5 proxy](https://www.rfc-editor.org/rfc/rfc1928.html#section-7), it authenticates and sends the `UDP ASSOCIATE` command over TCP. The UDP packets travel separately. If the network only allows TCP traffic to the proxy, authentication can succeed even though the UDP packets never reach the proxy.

**Bound UDP** carries those packets through an HTTP tunnel over TCP. Only the connection between the proxy and the destination server needs to support UDP.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/bound-udp-transport_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/bound-udp-transport_white.svg" alt="Only TCP traffic can reach the proxy. The SOCKS5 control connection works, but the UDP packets do not get through. With Bound UDP, the browser sends them through an HTTP tunnel over TCP, and the proxy forwards them over UDP.">
  </picture>
</figure>

**What happens when UDP is unavailable**

* In [Discord](https://support.discord.com/hc/en-us/articles/115001310031), text chat may work while the connection to a voice channel gets stuck on `RTC Connecting`.
* [Google Meet](https://knowledge.workspace.google.com/admin/meet/prepare-your-network-for-meet-meetings-and-live-streams?hl=en) switches to TCP, which can reduce audio and video quality.
* In [Roblox](https://en.help.roblox.com/hc/en-us/articles/203312880-General-Connection-Problems), the game page may load, but joining the game server can return a `Could Not Connect` error.
* A messaging app may miss an incoming call notification if it receives [SIP call signaling over UDP](https://www.mizu-voip.com/Support/Wiki/tabid/99/Default.aspx?topic=Android+SIP+all-time+availability).
* [Chrome Remote Desktop](https://support.google.com/chrome/a/answer/16364503?hl=en) switches to TCP to stream the remote screen.

Both the app and the proxy must support Bound UDP. Your browser’s proxy settings do not apply to a separate game client or messaging app.

**WebRTC example**

Before a call, the browser asks a STUN server which address its packets come from. The other participant’s browser uses that address to check connectivity. In the diagram, both the STUN server and the other participant see `203.0.113.8:51025`. The proxy keeps that IPv4 address and port for the lifetime of the tunnel.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/bound-udp-webrtc_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/bound-udp-webrtc_white.svg" alt="The browser sends data to the proxy through an HTTP tunnel. Both the STUN server and the other participant see the same public address, 203.0.113.8:51025.">
  </picture>
</figure>

</details>

## What we added to the base protocol

Our [first implementation](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-motivation-00#section-1.1) used CONNECT-UDP. Each new destination required a separate tunnel. The [MASQUE working group’s Bound UDP draft](https://datatracker.ietf.org/doc/html/draft-ietf-masque-connect-udp-listen-16#section-1) lets an app add destinations to an existing tunnel, but the app needs to know their IP addresses in advance.

Our team [added support for domain names](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00#section-4.1). For example, a browser can send the proxy the hostname `example.com` and port `443` and immediately start sending packets. The proxy buffers those packets while it looks up the IP address in DNS. Once it gets a reply, it forwards the packets to the site. The browser no longer has to wait for a separate DNS reply through the tunnel.

Our [IETF draft on extensions](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00) also describes how to choose between IPv4 and IPv6, report why a request failed and restore a tunnel with the same IP address and port. Support for these features depends on the [client and proxy implementations](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00#section-12).

## Bound UDP vs. SOCKS5

We [measured the time to the first reply from a UDP server](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-motivation-00#section-3.2) when connecting by domain name. We did not measure page load time.

**RTT** is the round-trip time between the client and the proxy. The chart shows the median of 20 runs. Both clients used a username and password without TLS. Bound UDP ran over HTTP/1.1. The `Bound UDP + ShardX` row shows the results with our domain name extension.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/bound-udp-first-reply_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/bound-udp-first-reply_white.svg" alt="Time to first reply on a new connection. At 50 ms RTT, SOCKS5 took 270 ms, base Bound UDP took 220 ms and Bound UDP with the ShardX extension took 170 ms. At 230 ms RTT, the times were 1170, 940 and 710 ms, respectively.">
  </picture>
</figure>

**On a new connection**, the SOCKS5 client needed four round trips to the proxy before it could send data. Bound UDP needed two. At 50 ms RTT, the first reply arrived **100 ms sooner**. At 230 ms RTT, it arrived **460 ms sooner**. With an HTTPS proxy, a [full TLS 1.3 handshake](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-motivation-00#section-1.3.1) adds one round trip.

**On an existing connection**, SOCKS5 and Bound UDP with the ShardX extension took the same amount of time. At 230 ms RTT, a request to a new domain took **250 ms**. Base Bound UDP took **480 ms** because it needed a separate DNS lookup through the tunnel.

<details>

<summary>Test setup and time to first reply</summary>

We ran the tests on Linux and used `netem` to set the latency between the client and the proxy. The round trip from the proxy to the server took 10 ms. The DNS lookup took another 10 ms. We used fresh domain names for each run to avoid cached DNS replies.

The Bound UDP column shows results with the ShardX domain name extension.

| Test conditions | SOCKS5 | Bound UDP |
| --- | --- | --- |
| New connection, 50 ms RTT | 270 ms | 170 ms |
| New connection, 230 ms RTT | 1170 ms | 710 ms |
| Existing connection, 50 ms RTT | 70 ms | 70 ms |
| Existing connection, 230 ms RTT | 250 ms | 250 ms |

[Test methodology and results](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-motivation-00#section-3)

</details>

## Which proxies and browsers support Bound UDP?

ShardX supports Bound UDP on [residential](residential-proxies/), [Datacenter](datacenter-proxies.md) and [ISP](isp-proxies.md) proxies. Select the appropriate proxy type in your browser profile. The browser then enables Bound UDP automatically.

| Browser | Proxy type for Bound UDP |
| --- | --- |
| [ShardBrowser](shardx-launcher.md) | `HTTP` or `HTTPS` |
| [Vision Browser](../setup-guides/antidetect-browsers/vision-browser.md) | `HTTP` only, in [Chrome-based profiles](https://browser.vision/news/update-4-0-28) |

To check WebRTC, start the profile and open [ShardX IP Checker](https://shardx.com/ip-checker). Both `My IP address` and `WebRTC IP` should show the proxy’s IP address.

## How to add Bound UDP to your app

The [project repository](https://github.com/Kr1tos/bound-udp-ext) includes a [patch for Chromium 158](https://github.com/Kr1tos/bound-udp-ext/tree/75fb09a797c75ce5361c26a3ef7dbde66b0b8bde/chromium) and [sample client and proxy implementations in Rust](https://github.com/Kr1tos/bound-udp-ext/tree/75fb09a797c75ce5361c26a3ef7dbde66b0b8bde/rust). The patch implements Bound UDP over HTTP/1.1. Your app decides which sockets to route through the proxy.

1. **Prepare the request.** For HTTPS, establish a TLS connection and verify the proxy’s certificate first. Include the following headers in the [HTTP/1.1 request](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00#appendix-A.1). The last header is required for domain name support.

   ```http
   Connection: Upgrade
   Upgrade: connect-udp
   Capsule-Protocol: ?1
   Connect-UDP-Bind: ?1
   Connect-UDP-Bind-Hostnames: ?1
   ```

2. **Check the proxy’s response.** Bound UDP requires a `101 Switching Protocols` response with the `Connect-UDP-Bind: ?1` header. If the proxy also returns `Connect-UDP-Bind-Hostnames: ?1`, you can send the server’s hostname and port along with the first packets. If the tunnel opens without confirmation of hostname support, use IP addresses.
3. **Connect your UDP sockets.** In Chromium, create a `MasqueUdpTunnel` for each socket. Send packets via `SendTo()` and use `on_datagram` to deliver replies to the correct socket. In ShardBrowser, we open a separate tunnel for each QUIC connection.

If your app uses a single gateway, [HTTP/2](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00#section-5.1) lets you open multiple tunnels on separate streams within one TCP connection. The gateway must support Extended CONNECT.

[Base Bound UDP draft](https://datatracker.ietf.org/doc/html/draft-ietf-masque-connect-udp-listen-16) · [ShardX extensions](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00) · [Rust tests](https://github.com/Kr1tos/bound-udp-ext/tree/75fb09a797c75ce5361c26a3ef7dbde66b0b8bde/rust/tests)
