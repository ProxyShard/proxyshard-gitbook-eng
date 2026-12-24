---
description: "Build a ShardX residential proxy connection string with location, ISP, session lifetime, and UDP options."
icon: code
---

# Residential proxy connection string

If you configured your proxy in the dashboard, click `Generate proxy` and copy the string from `Proxy List`. To build strings in your app or edit individual parameters, start with this example for an upgraded order.

```text
relay-eu.shardx.com:8080:mylogin-country-us-region-texas-city-dallas-sid-shop01-ttl-30m:aaaBBBccc123
```

This string selects Dallas and sets a 30-minute lifetime for session `shop01`. Replace the sample username `mylogin` and password `aaaBBBccc123` with your order credentials.

## What to enter in your app

If your app has separate fields, split the string at each colon.

| Field | Example value |
| --- | --- |
| Server | `relay-eu.shardx.com` |
| Port | `8080` for HTTP or `1080` for SOCKS5. |
| Username | `mylogin-country-us-region-texas-city-dallas-sid-shop01-ttl-30m` |
| Password | `aaaBBBccc123` |

The server address depends on `Relay`. Here you connect through a European server and the website sees a US exit IP in the selected location.

The dashboard string includes the username and password. The API returns them in [order details](../../proxyshard-api/residential/README.md) as `proxy_username` and `proxy_password`. For a [sub-user](users.md), use their `username` and `proxy_password`. Keep the API key out of the connection string.

## Change location and session settings

In the standard format, append each parameter to the username as `-key-value`. Values cannot contain hyphens. To specify just the country, append `-country-us`.

| Username | Proxy behavior |
| --- | --- |
| `mylogin-country-any` | The proxy selects the country automatically. The IP can change on each new connection. |
| `mylogin-country-us` | US IPs only, with no fixed session. |
| `mylogin-country-us-sid-shop01` | Connections with this username share a Sticky session. |
| `mylogin-country-us-sid-shop01-ttl-30m` | The session lasts up to 30 minutes. |
| `mylogin-country-us-region-texas-city-dallas-sid-shop02-ttl-1800` | A separate session in Dallas with the duration in seconds. |

The session ID `sid` is 1–64 characters long. Use Latin letters, digits, and underscores. IDs are case-sensitive, so `shop01` and `Shop01` identify different sessions. To reuse a session, keep the same `sid` and settings.

Set `ttl` to 60–86,400 seconds. Enter seconds or use `h`, `m`, and `s` for hours, minutes, and seconds. Both `-ttl-1800` and `-ttl-30m` mean 30 minutes. In the dashboard, `0` in `TTL` means 24 hours. To specify one day in the string, use `-ttl-86400`.

## Choose an ISP and OS on Premium

Use the [API directories](../../proxyshard-api/residential/README.md) for country, region, city, and provider codes. To specify a city, include its country and region. You can select an ISP and network type without a region or city.

| Goal | Example username |
| --- | --- |
| Use Comcast in the US | `mylogin-country-us-isp-comcast_cable-sid-shop03` |
| Use a US mobile operator | `mylogin-country-us-type-mobile-sid-shop04` |
| Use Windows devices in any country | `mylogin-country-any-sid-shop05-os-windows` |

After `-isp-`, enter the provider's `code`. The OS filter accepts `windows`, `macos`, `linux`, `android`, and `ios`.

## Set the speed threshold

On Standard and Premium, `speed` sets the target speed. The `fallback` parameter controls what happens when only slower devices are available. Append the fragments below after the session ID.

| Speed | Fallback | Append to the username | If no device meets the threshold |
| --- | --- | --- | --- |
| `Medium` | `Best` | `-speed-medium-fallback-best` | Uses the closest available speed below 10 Mbps |
| `Medium` | `Off` | `-speed-medium` | Connection fails if no device reaches 10 Mbps |
| `High` | `Best` | `-speed-high-fallback-best` | Uses the closest available speed below 25 Mbps |
| `High` | `Off` | `-speed-high` | Connection fails if no device reaches 25 Mbps |

Selecting `Speed → High` and `Fallback → Best` in the dashboard produces a username like this one.

```text
plan-premium-country-any-sid-demo06-speed-high-fallback-best
```

To require at least 25 Mbps, remove `-fallback-best`. You don't need to add `-fallback-off`.

```text
plan-premium-country-any-sid-demo06-speed-high
```

Removing `-speed-high` as well turns off speed filtering. Without `speed`, the `-fallback-best` parameter has no effect. See [how different settings affect device selection](how-to-use-residential-proxies.md).

## Enable Static IP on Premium

Add `-session_mode-2` to a username containing `sid`. If the device goes offline, the connection can drop, but the session stays tied to that IP. The default `-session_mode-1` mode allows a different IP when the device goes offline.

If the dashboard username starts with `plan-premium`, keep that prefix. This `Static IP` example uses automatic country selection.

```text
relay-eu.shardx.com:8080:plan-premium-country-any-sid-demo07-session_mode-2:aaaBBBccc123
```

If you use a [profile](profiles.md) username starting with `rp_…`, edit the settings in the profile.

## Request UDP support

Append `-udp` with no value. The flag works with `Sticky`, `Rotating`, and `Static IP`. It selects only UDP-capable devices. Without it, you can get devices with or without UDP support.

For example, with `Static IP` in the US, you can specify an ISP, OS, and UDP support without choosing a region or city.

```text
relay-eu.shardx.com:1080:plan-premium-country-us-isp-comcast_cable-sid-demo08-os-windows-session_mode-2-udp:aaaBBBccc123
```

The `-udp` flag controls device selection. To send UDP traffic, use SOCKS5 with an app that supports `UDP ASSOCIATE`. Error `4004` means the device lacks UDP support. Check the [plan and location restrictions](../restrictions.md) and try a new `sid`.
