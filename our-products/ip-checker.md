---
description: "Check an IP address, geolocation, ISP, network type, leak risks, and proxy quality with ShardX IP Checker."
icon: magnifying-glass
---

# IP Checker

<mark style="color:purple;">ShardX IP Checker</mark> is a free tool for checking your IP address, geolocation, browser data, WebRTC leaks, and browser profile quality.

{% embed url="https://shardx.com/ip-checker" %}

<figure>
  <picture>
    <source srcset="../.gitbook/assets/ip-checker-overview_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/ip-checker-overview_white.png" alt="IP Checker overview">
  </picture>
</figure>

***

## Main fields

### My IP address

Your current external IP address that all websites see. A country flag and copy button are shown next to it. If the proxy is connected correctly, this should be the <mark style="color:purple;">proxy server IP</mark>, not your real address.

### Risk score

A numeric risk score based on the detected anonymity issues. **The lower, the better.**

{% hint style="info" %}
Open the detailed diagnostics to see a report for each parameter.
{% endhint %}

***

## General info

### Provider

The name of the internet provider (ISP) that owns your IP. For example: `WYOCORE TECHNOLOGIES LLC`. If you use a proxy, this field will show the proxy server provider.

### WebRTC IP

{% hint style="danger" %}
This is the most important field. If **"WebRTC is leaked"** is displayed, your real IP is visible to websites while the proxy is active. More details: [How a WebRTC leak works](about-udp/how-webrtc-leak-works.md)
{% endhint %}

<mark style="color:purple;">WebRTC</mark> is a browser protocol for p2p connections. It can expose the real IP by bypassing proxies and VPNs. This field shows the IP detected by <mark style="color:purple;">WebRTC</mark>. If it differs from **My IP address**, there is a leak.

| Status              | What it means                         |
| ------------------- | ------------------------------------- |
| `WebRTC is leaked`  | A leak was detected; the real IP is visible |
| `WebRTC is blocked` | WebRTC is blocked; there is no leak   |
| _(empty field)_     | WebRTC was not detected; there is no leak |

{% hint style="warning" %}
Under normal conditions, <mark style="color:purple;">WebRTC</mark> should display the proxy IP address itself.
{% endhint %}

### Fake ISP

Checks whether the provider details match the actual owner of the IP address. Some VPN services may mask the address origin. `No` means the provider was identified as genuine.

### Host

Reverse DNS record for your IP (PTR record). Shows which domain name is linked to the address.

### Anonymizer

Determines whether your IP belongs to known anonymizing infrastructure: VPN, proxy, or Tor. `No` means the IP is not listed in anonymizer databases.

***

## Browser Status Report

<figure>
  <picture>
    <source srcset="../.gitbook/assets/ip-checker-diagnostics_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/ip-checker-diagnostics_white.png" alt="Detailed IP Checker diagnostics">
  </picture>
</figure>

The detailed diagnostics show browser and network analysis results grouped by severity. To view information about a detected issue, click **View troubles** on the corresponding card.

| Level        | What it means                                      |
| ------------ | -------------------------------------------------- |
| **Critical** | Critical leak; real data is definitely exposed     |
| **High**     | Serious issue; high deanonymization risk           |
| **Medium**   | Medium risk; suspicious parameter                  |
| **Low**      | Low risk; minor mismatch                           |
| **Info**     | Informational; does not affect anonymity           |

### Checked parameters

#### ISP / Connection type

Determines the IP address type: `residential` (home), `datacenter/hosting` (data center), or `mobile`. Datacenter addresses are marked as `medium` because they are easily detected by websites with strict anti-bot policies.

> Example: `ISP: IP 156.226.202.211 - datacenter/hosting (WYOCORE TECHNOLOGIES LLC), ASN AS214413`

{% hint style="info" %}
#### This is typical for Datacenter proxies. If you use ISP\Residential\Mobile proxies, this parameter should not show anything related to Datacenter.
{% endhint %}

#### WebRTC Leak

Checks whether the browser exposes the real IP through the <mark style="color:purple;">WebRTC</mark> API. If an IP different from the proxy is detected, the level is `critical`.

#### Timezone

Compares the browser time zone (`Intl.DateTimeFormat`) with the IP geolocation. If they do not match (for example, the IP is from Germany while the browser shows UTC+3), this indicates proxy usage.

#### Language

Shows the browser’s interface language and list of preferred languages (`navigator.language` and `navigator.languages`). They can differ from the main language of the country associated with the IP.

#### Screen Resolution

Analyzes screen resolution and aspect ratio. Non-standard values may indicate a virtual machine or a headless browser.

#### Canvas Fingerprint

Draws a hidden element on the page and reads its pixel hash. Each device renders it slightly differently, which creates a unique fingerprint. A modified or empty Canvas is a sign of an antidetect browser.

#### WebGL / GPU

Reads graphics card information through the WebGL API: `RENDERER` and `VENDOR` (for example, `ANGLE (NVIDIA GeForce RTX...)`). This can expose real hardware and help identify the device.

#### Audio Fingerprint

Generates an audio signal through `AudioContext` and reads its hash. It works on the same principle as Canvas: it creates a unique fingerprint for each device. Antidetect browsers replace this value.

#### Automation / WebDriver

Checks automation indicators:

* `navigator.webdriver` - this flag is set by Selenium, Puppeteer, and Playwright
* `chrome.runtime` and other CDP artifacts
* Non-standard `window` properties

If detected, the level is `high` or `critical`.

#### Fonts

Detects the list of installed fonts through CSS and Canvas. The font set is unique for each OS and user and is used for identification even when the IP changes.

#### Cookies / localStorage

Checks whether cookies and `localStorage` are enabled in the browser. Disabled storage is atypical behavior, usually seen in special configurations.

#### Do Not Track (DNT)

Reads the `DNT` header value. It is not critical by itself, but it is part of the overall browser fingerprint.

#### Geolocation API

Checks whether `navigator.geolocation` is available and how it correlates with IP geolocation. Permission to determine geolocation is not requested; the mere presence of the API is already informative.

#### Hardware Concurrency

`navigator.hardwareConcurrency` is the number of logical CPU cores. Non-standard values (for example, `1`) are typical for virtual machines.

#### Device Memory

`navigator.deviceMemory` is the amount of RAM in GB (rounded value). Together with `hardwareConcurrency`, it helps detect a VM or headless environment.

#### Platform

The check compares `navigator.platform` (`Win32`, `MacIntel`, `Linux x86_64`) with the `User-Agent`. A mismatch may indicate that the browser’s reported settings have been modified.

#### Ad Blocker

Detects an ad blocker (uBlock, AdGuard, etc.) by attempting to load known advertising scripts. This is part of the overall fingerprint profile.

#### Dark Mode

Reads `prefers-color-scheme` - the dark or light OS theme. This is a small but stable fingerprint parameter.

#### Touch / Pointer

Checks `navigator.maxTouchPoints` and pointer type (`mouse`, `touch`, `pen`). If the User-Agent indicates a mobile device but no touchscreen is detected, this is a sign of emulation.

***

## How to read the result

{% hint style="success" %}
**Everything is fine:** My IP address = proxy IP, WebRTC is not detected or is blocked, Risk score = 0, ISP type = `residential`.
{% endhint %}

{% hint style="warning" %}
**Normal for Datacenter proxies:** ISP type = `datacenter/hosting`. This is expected and is not a problem for most tasks.
{% endhint %}

{% hint style="danger" %}
**Problem:** If WebRTC shows an IP different from the proxy, the leak must be fixed immediately.&#x20;

For most tasks, we recommend this universal setup:\
ISP proxies + a good antidetect browser: [Vision](../setup-guides/antidetect-browsers/vision-browser.md) or the free [ShardBrowser](shardx-launcher.md)
{% endhint %}
