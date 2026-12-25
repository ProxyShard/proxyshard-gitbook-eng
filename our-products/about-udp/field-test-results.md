---
description: "Results of sign-up and sign-in tests across several platforms in Vision, using proxies with and without UDP support."
icon: island-tropical
---

# Results of our field tests

We tested sign-up and sign-in on several platforms in [Vision](../../setup-guides/antidetect-browsers/vision-browser.md) using [ShardX Datacenter proxies](../datacenter-proxies.md) with UDP support. In one test run, we registered 15 accounts in a row without errors.

| Platform | What we observed |
| --- | --- |
| Discord | We signed up and joined servers with additional member verification. |
| X (Twitter) | We completed the image challenge and the follow-up verification. |
| Facebook, Instagram, and Facebook Ads | Registration completed without errors. |

When we repeated these tasks using ISP proxies without UDP, we encountered errors or requests for SMS verification.

Both the proxy type and UDP support differed between the two setups. The sign-up results alone can’t tell us which factor affected verification. To see which IP your browser uses for WebRTC, [compare it with the proxy IP](webrtc-leak-check-tools.md).
