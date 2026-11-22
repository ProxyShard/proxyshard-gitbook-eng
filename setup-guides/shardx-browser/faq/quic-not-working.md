---
description: Check Chromium flags, Windows policies, WebRTC settings, and UDP support when QUIC does not work in a ShardBrowser profile
icon: globe
---

# Why doesn't QUIC work when the proxy supports UDP?

If QUIC works in a regular Google Chrome profile but not in a ShardBrowser profile, check the browser flags and Windows policies. A policy can block QUIC even when it is enabled in `chrome://flags`.

{% hint style="info" %}
Before launching a profile, ShardBrowser checks for `SOCKS5 UDP_ASSOCIATE` support. If UDP is available, QUIC stays enabled automatically; you normally do not need to change the flag manually. Use this guide if the UDP check passes but the QUIC test still fails.
{% endhint %}

## 1. Check QUIC in regular Chrome

Open Google Chrome with a regular profile and go to:

```text
chrome://flags/#enable-quic
```

Set **Experimental QUIC protocol** to **Default** or **Enabled**. If it is set to **Disabled**, change it to **Enabled** and restart the browser.

<figure><img src="../../../.gitbook/assets/shardbrowser-quic-chrome-flag.png" alt="Experimental QUIC protocol setting in Chrome"><figcaption>Experimental QUIC protocol must be enabled</figcaption></figure>

Then open the [NGINX QUIC test](https://quic.nginx.org/quic.html), click **Run**, and wait for the result. Requests counted under **Success with QUIC** mean that QUIC is working.

<figure><img src="../../../.gitbook/assets/shardbrowser-quic-nginx-test.png" alt="Successful result from the NGINX QUIC test"><figcaption>Successful requests under Success with QUIC</figcaption></figure>

## 2. Repeat the check in ShardBrowser

Open the same address inside the affected ShardBrowser profile:

```text
chrome://flags/#enable-quic
```

Select **Default** or **Enabled**, restart the profile if necessary, and repeat the NGINX test.

For an accurate comparison, use the same network connection in both browsers. For example, first test both with no browser-level proxy configured.

{% hint style="warning" %}
If the test passes in Chrome but not in ShardBrowser, one possible cause is a Windows policy that blocks QUIC.
{% endhint %}

## 3. Check policies with PowerShell

Open PowerShell and run:

```powershell
reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Chromium" /v QuicAllowed
reg query "HKEY_CURRENT_USER\SOFTWARE\Policies\Chromium" /v QuicAllowed
reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome" /v QuicAllowed
reg query "HKEY_CURRENT_USER\SOFTWARE\Policies\Google\Chrome" /v QuicAllowed
```

How to read the result:

* **`QuicAllowed REG_DWORD 0x0`** - QUIC is blocked by policy.
* **`QuicAllowed REG_DWORD 0x1`** - QUIC is allowed by policy.
* A message that the specified key or value cannot be found means that the setting is absent from that branch; this does not indicate a block by itself.

Regular Chrome and ShardBrowser may use different policy branches: `Google\Chrome` and `Chromium`. A restriction in the `Chromium` branch can therefore affect ShardBrowser without affecting regular Chrome.

## 4. Remove the detected restriction

If `QuicAllowed = 0x0` is found specifically in `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Chromium`, open **PowerShell as administrator** and run:

```powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Chromium' -Name 'QuicAllowed' -Value 1
```

If the restriction is found in another branch, use the corresponding path in the command.

{% hint style="warning" %}
Do not change policies yourself on a work computer or a device managed by an organization. Contact your system administrator instead. A centrally managed policy may restore the previous value.
{% endhint %}

Close all ShardBrowser profiles completely, start them again, and repeat the NGINX test. You do not need to restart Windows.

{% hint style="info" %}
If the check already returns `QuicAllowed REG_DWORD 0x1`, QUIC is allowed in that branch and you do not need to change the setting again.
{% endhint %}

## 5. If QUIC works without a proxy but not with one

1. Make sure the profile uses a **SOCKS5** proxy. Sending QUIC through a proxy requires SOCKS5 UDP relay support.
2. Check UDP support and the WebRTC route:
   * in [IP Checker](https://shardx.com/ip-checker), check the **WebRTC IP** field. With the correct configuration, it must show the proxy IP address rather than your real public IP address;
   * in [Proxy Tester](https://shardx.com/proxy-tester), a green **Success (UDP)** result confirms UDP relay support.

<figure><img src="../../../.gitbook/assets/shardbrowser-proxy-tester-udp-result-safe.png" alt="Green Success UDP result in Proxy Tester"><figcaption>Proxy Tester confirms UDP support</figcaption></figure>

3. Open the ShardBrowser profile settings and, on the **Fingerprint** tab, set **WebRTC** to **Auto**.

<figure><img src="../../../.gitbook/assets/shardbrowser-webrtc-auto.png" alt="WebRTC Auto mode in a ShardBrowser profile"><figcaption>WebRTC is set to Auto</figcaption></figure>

After changing the settings, close the profile completely and start it again so ShardBrowser can retest the proxy.

## 6. If QUIC still does not work

Open the following page inside the affected profile:

```text
chrome://policy
```

Click **Reload policies** and find `QuicAllowed`. If there is no policy blocking QUIC, check the profile launch parameters, the proxy's UDP support, and the browser network log.

If QUIC is unavailable in only one browser, that alone does not prove there is a problem with the proxy or VPN.

{% hint style="warning" %}
QUIC can also fail because of Windows Firewall, firewall rules on your router, the way a VPN handles traffic, or restrictions imposed by your ISP. Some VPNs do not pass QUIC traffic or block UDP entirely. Such restrictions are also more common in countries where internet traffic is heavily regulated or filtered: an ISP or network filter may block UDP traffic on port `443` or block QUIC itself. In this case, the problem is at the network level and is unrelated to the ShardBrowser settings.
{% endhint %}
