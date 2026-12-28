---
description: "How to configure a proxy in the dashboard, copy the connection string from Proxy List, and use it in your browser or app."
icon: code
---

# Residential proxy connection string

Open your residential proxy order and go to `Configuration`. Choose your settings and the dashboard will generate a connection string with the server address, port, username, and password.

## Generate a connection string in the dashboard

1. Under `Location`, select a country in the `Country` field. Leave it set to `Random` if you have no preference.
2. Under `Session & filters`, choose `Sticky` to keep one IP during a session or `Rotating` to allow a different IP on each new connection. Premium also offers `Static IP`.
3. Under `Connection`, select the `Protocol`, `Relay`, and `Port`. The server address appears in `Host`. Set `Amount` to the number of strings you need. Leave it at `1` for one string.
4. Click `Generate proxy`. The `Proxy List` appears below the settings.
5. Under `Format`, choose a format your app accepts, such as `ip:port:login:password`. Click `Copy all` and paste the string into your [browser or app](../../setup-guides/getting-started.md).

If `Amount` is greater than one, `Copy all` copies every string in the list. Click `Export All` to save the list to a file. To reuse these settings later, click `Save preset` under `Proxy settings`.

Click `Check IP` to see the exit IP, its location, and the ISP.

## What to enter in your app

Here is a sample connection string for Premium with `Country → Random`, `Session → Sticky`, `Protocol → HTTP`, `Relay → Europe`, and port `8080`.

```text
relay-eu.shardx.com:8080:plan-premium-country-any-sid-demo01:aaaBBBccc123
```

The username and password shown here are fictional. Use the credentials from your own `Proxy List`. If your app has separate fields, select `HTTP` for this example and enter the values as shown below.

| Field | Example value |
| --- | --- |
| Server | `relay-eu.shardx.com` |
| Port | `8080` |
| Username | `plan-premium-country-any-sid-demo01` |
| Password | `aaaBBBccc123` |

Copy the entire username, including everything after `-sid-`. In this example, `Relay → Europe` selects a server in Europe. `Country` controls the location of the exit IP. With `Random`, the device may be outside Europe.

## Change location and session settings

Change the fields in `Configuration`, click `Generate proxy` again, and copy the new string. For example, use the following settings for a 30-minute session in Dallas.

| Dashboard field | What to select | Example in the username |
| --- | --- | --- |
| `Country` | `United States` | `-country-us` |
| `Region` | `Texas` | `-region-texas` |
| `City` | `Dallas` | `-city-dallas` |
| `Session` | `Sticky` | `-sid-demo02` |
| `TTL` | `1800` | `-ttl-1800` |

The dashboard generates the ID after `-sid-`. Reuse the saved string to reconnect to the same session. Setting `TTL` to `0` sets the session duration to 24 hours. If the device goes offline sooner, the IP can change in `Sticky` mode.

If you connect with a profile username, change the settings in the [profile](profiles.md). The connection string will stay the same.

## Choose an ISP and OS on Premium

Under `Location`, select a provider in `ISP` or a network type in `ISP type`. You can leave the region and city set to `Random`. To specify an operating system, choose it in the `Device OS` field under `Session & filters`. Here are three separate examples.

| Dashboard field | What to select | Example in the username |
| --- | --- | --- |
| `ISP` | `Comcast` | `-isp-comcast_cable` |
| `ISP type` | `Mobile` | `-type-mobile` |
| `Device OS` | `Windows` | `-os-windows` |

## Set the speed threshold

On Standard and Premium, select `Sticky`, then choose `Medium` (at least 10 Mbps) or `High` (at least 25 Mbps) under `Speed`. The `Fallback` field appears. Keep `Best` if a slower device is acceptable. Choose `Off` to enforce the speed threshold.

| Speed | Fallback | Username fragment | If no device meets the threshold |
| --- | --- | --- | --- |
| `Medium` | `Best` | `-speed-medium-fallback-best` | Uses the closest available speed below 10 Mbps |
| `Medium` | `Off` | `-speed-medium` | Connection fails if no device reaches 10 Mbps |
| `High` | `Best` | `-speed-high-fallback-best` | Uses the closest available speed below 25 Mbps |
| `High` | `Off` | `-speed-high` | Connection fails if no device reaches 25 Mbps |

With `Speed → Off`, the proxy ignores device speed. In this case, `Fallback` has no effect even if the username includes `-fallback-best`. [How speed filtering works](how-to-use-residential-proxies.md)

## Enable Static IP on Premium

Under `Session & filters`, choose `Session → Static IP`, set the `TTL`, and click `Generate proxy`. The username will include `-session_mode-2`.

```text
relay-eu.shardx.com:8080:plan-premium-country-any-sid-demo07-session_mode-2:aaaBBBccc123
```

{% hint style="warning" %}
If the device goes offline, the session stays linked to that device until the `TTL` expires. You can reconnect with the same IP only if the device comes back online during that time. After the `TTL` expires, the proxy selects a different device for the next connection.
{% endhint %}

## Request UDP support

Under `Connection`, select `Protocol → SOCKS5`, turn on `UDP`, and click `Generate proxy`. The username will end in `-udp`. In `Sticky` and `Static IP`, enabling this switch restricts the selection to devices that support UDP. If you leave it off, the selected device may or may not support UDP. In `Rotating`, the `-udp` flag has no effect.

Example for Premium with `Static IP`, Comcast in the US, and `Device OS → Windows`.

```text
relay-eu.shardx.com:1080:plan-premium-country-us-isp-comcast_cable-sid-demo08-os-windows-session_mode-2-udp:aaaBBBccc123
```

Your app must support `UDP ASSOCIATE`. Error `4004` means the device assigned to this session does not support UDP. Check the [restrictions](../restrictions.md), turn on `UDP`, and generate a new string.

## Parameters for integrations

The dashboard string includes the username and password. The API returns them in [order details](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-profile) as `proxy_username` and `proxy_password`. For a [sub-user](users.md), use their own `proxy_username` and `proxy_password`. Keep the API key out of the connection string.

In the standard format, append each parameter to the username as `-key-value`. Values cannot contain hyphens. To specify just the country, append `-country-us`.

Each order, sub-user and profile has its own username. You can use the username of an order or a sub-user instead of `plan-premium` at the start of the string: the password identifies the package. Both strings below connect in the same way. Only reseller accounts can turn off strings that start with `plan-…`.

```text
relay-eu.shardx.com:8080:plan-premium-country-us-sid-demo01:aaaBBBccc123
relay-eu.shardx.com:8080:k2Hd8sLq0aZp-country-us-sid-demo01:aaaBBBccc123
```

The session ID `sid` is 1–64 characters long. Use Latin letters, digits, and underscores. IDs are case-sensitive, so `shop01` and `Shop01` identify different sessions. To reuse a session, keep the same `sid` and settings.

Set `ttl` to 60–86,400 seconds. Enter seconds or use `h`, `m`, and `s` for hours, minutes, and seconds. Both `-ttl-1800` and `-ttl-30m` mean 30 minutes. In the dashboard, `0` in `TTL` means 24 hours. To specify one day in the string, use `-ttl-86400`.

In `Sticky` mode, the dashboard adds a session ID such as `-sid-demo02` to the username and omits `session_mode`. For `Static IP` on Premium, it adds `-session_mode-2` after the session ID, as in `-sid-demo07-session_mode-2`.

Use the ShardX API to look up codes for [countries](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-countries), [regions](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-regions), [cities](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-cities), and [ISPs](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-isps). To specify a city, include its country and region. You can select an ISP and network type without a region or city.

After `-isp-`, enter the provider's `code`. The OS filter accepts `windows`, `macos`, `linux`, `android`, and `ios`.
