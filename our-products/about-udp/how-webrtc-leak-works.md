---
description: "How WebRTC establishes connections, why a real IP can leak over UDP, and how a proxy prevents the leak."
icon: wave-square
---

# How a WebRTC leak works

A site sees the IP address used to load the page. A WebRTC connection can reveal another address. If the page loads through a proxy but WebRTC packets travel directly, the second address may be your network’s public IP.

### How the check works

In this example, the browser loads a page over TCP and uses UDP for WebRTC.

1. The browser loads the page through a SOCKS5 proxy. The site sees the proxy IP.
2. A script on the page creates an `RTCPeerConnection` and specifies a STUN or TURN server in `iceServers`.
3. The browser starts gathering ICE candidates and sends a **STUN Binding Request over UDP** to that server.
4. The STUN server returns a `Binding Response` with an `XOR-MAPPED-ADDRESS` attribute. This attribute contains the public address of the packet source. The browser converts it into a **srflx candidate**.
5. The script receives the candidate through `onicecandidate`, extracts its IP address, and compares it with the address of the TCP session.

How the request in step 3 reaches the server depends on the browser settings and whether the proxy supports UDP.

<br>

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/webrtc-leak_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/webrtc-leak_white.svg" alt="WebRTC behavior through a proxy">
  </picture>
</figure>

### Scenario 1: The proxy carries UDP and the addresses match

1. The TCP session goes through the SOCKS5 proxy, so the website sees `198.51.100.7`.
2. The page runs a WebRTC check.
3. The browser opens a UDP association through the same proxy (`UDP ASSOCIATE`, RFC 1928) and sends the Binding Request through it.
4. STUN sees the proxy address and returns that same value in `XOR-MAPPED-ADDRESS`: `198.51.100.7`.
5. The script compares the values. The TCP session IP and the srflx candidate match.

In this example, the site and the STUN server see the same proxy IP.

This requires a proxy that supports `UDP ASSOCIATE` and a browser that routes WebRTC traffic through it.

***

### Scenario 2: UDP bypasses the proxy and exposes the real address

1. The TCP session goes through the proxy, so the website sees `198.51.100.7`.
2. The page runs a WebRTC check.
3. The browser sends the Binding Request **directly from the network interface**, bypassing the proxy.
4. STUN sees the real address `113.22.13.2` and returns it as a srflx candidate.
5. The script sees two addresses. The page loaded through `198.51.100.7`, but the STUN request came from `113.22.13.2`.

The site can now see your network’s public IP even though the page loaded through a proxy.

UDP may bypass the proxy for several reasons:

* the proxy supports **TCP only**: an HTTP proxy using `CONNECT` carries only TCP, as does SOCKS5 without `UDP ASSOCIATE`;
* the proxy supports UDP, but **the browser does not route UDP through it**: by default, Chrome does not send WebRTC traffic through the configured proxy and sends it directly instead;
* the proxy is configured only for a specific profile or extension, while WebRTC operates at the process level.

If the site runs its own STUN or TURN server, that server can read the source IP from the UDP packet.

Local addresses such as `192.168.*` and `10.*` are less relevant here. Starting with Chrome 80, host candidates are represented as mDNS names such as `<uuid>.local`, making local network details harder to obtain through WebRTC. In this scenario, the public srflx address is what gets exposed.

***

### Scenario 3. The browser blocks WebRTC

1. The TCP session goes through the proxy, so the website sees `198.51.100.7`.
2. The page runs a WebRTC check.
3. The browser blocks `RTCPeerConnection` because of a setting or an extension. It sends no request to the STUN server.
4. The script receives no IP to compare.

In this case, the WebRTC test cannot tell you how UDP traffic is routed.
