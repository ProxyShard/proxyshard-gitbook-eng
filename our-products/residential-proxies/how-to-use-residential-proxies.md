---
description: "Choose an ISP and session mode, configure Speed, Fallback, and UDP, and decide when to use Presets, Profiles, or Users."
icon: book-open-lines
---

# Residential proxy sessions and filters

Choose a country under `Country` or leave `Random` if any country will do. You can set a speed and enable `UDP` without specifying a country.

Each filter narrows the pool. Berlin may have many IPs, but none on your chosen ISP's network may run the OS you need.

## ISP and ISP type

With [Premium Residential](premium-residential.md), you can choose a provider and network type without specifying a region or city. For a particular US provider, select the United States under `Country` and the provider under `ISP`. Leave `Region` and `City` set to `Random`.

If any provider will do, leave `Random` in `ISP`. Under `ISP type`, choose `Any` for any residential ISP or `Mobile` for a mobile operator. Only Premium has the `ISP type` filter.

Some ISPs offer both residential and mobile internet access. The [ISP list returned by the API](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-isps) labels these providers as `both`.

## When the IP changes

### Sticky

Use this mode when your app opens multiple connections that need the same IP during a session. Save and reuse the connection string. The session ID follows `-sid-` in the username.

`TTL` sets the session lifetime in seconds. Leaving `0` in the dashboard gives you 24 hours (86,400 seconds). You can enter 60 to 86,400 seconds. For 30 minutes, enter `1800`.

Even with `TTL = 0`, the device may go offline sooner. In `Sticky` mode, the session can then switch to another IP.

### Rotating

Each new connection can use a different IP. Apps can send multiple requests over one open connection, so refreshing a page may keep the same IP.

### Static IP

On Premium, choose `Static IP` if you need to keep the same IP throughout the session. If the device goes offline, the connection drops and the proxy waits for that device to come back online.

Suppose the `TTL` is 30 minutes and the device goes offline after 10 minutes. In `Sticky` mode, the proxy may switch to a different IP. In `Static IP` mode, the session stays tied to the original device for the remaining 20 minutes. If the device comes back online 15 minutes into the session, you can reconnect with the same IP. If it stays offline, you cannot reconnect during this session. When the original 30 minutes are up, the proxy selects a different device for the next connection.

In the [connection string](connection-string.md), `Static IP` corresponds to `-session_mode-2`. This applies for the life of the session. For one address throughout the rental period, see [ISP proxies](../isp-proxies.md) and [datacenter proxies](../datacenter-proxies.md).

## Speed and Fallback

On Standard and Premium, `Speed` sets a speed threshold for selecting devices. The order's maximum speed stays the same. Speed selection works in `Sticky` and `Static IP`. In `Rotating`, every connection gets a new IP, so `speed` and `fallback` in the username have no effect.

| Speed | How the proxy selects a device |
| --- | --- |
| `Off` | Picks a random device matching the other filters regardless of speed |
| `Medium` | Looks for at least 10 Mbps |
| `High` | Looks for at least 25 Mbps |

### What if no device meets the threshold?

When you choose `Medium` or `High`, the dashboard shows `Fallback`. This setting determines whether you can connect through a slower device.

Say you select `High`. Three devices match the other filters at 8, 12, and 17 Mbps. All three are below 25 Mbps.

| Fallback | Result in this example |
| --- | --- |
| `Best` (default) | The proxy picks 17 Mbps, the closest available speed to 25 Mbps. |
| `Off` | The connection fails. Only devices with at least 25 Mbps qualify. |

If 10 Mbps is enough, choose `Medium` and `Fallback → Off`. Both the 12 and 17 Mbps devices qualify.

### What each Off setting does

* `Fallback → Off` keeps the threshold in force. For example, the [connection string](connection-string.md) keeps `-speed-high` and drops `-fallback-best`.
* `Speed → Off` turns off speed filtering. The dashboard disables `Fallback`. Even if the username contains `-fallback-best`, it has no effect without `speed`.

## UDP toggle

Find `UDP` under `Connection` next to `Amount`. It is available in `Sticky` and in `Static IP` on Premium. In `Rotating`, every connection gets a new IP, so the `-udp` flag has no effect and UDP support is not checked.

* Enable `UDP` before clicking `Generate proxy` to select only devices with UDP support. The username will include `-udp`.
* Leave it off to allow any matching device, whether or not it supports UDP.

To send UDP traffic, choose `SOCKS5` and configure your app to use `UDP ASSOCIATE`.

Error `4004` means the device assigned to this session does not support UDP. Check the [city, device, and port restrictions](../restrictions.md). Start a new session with `UDP` enabled. For manual setup, change the `sid`.

## Save settings or share access

| Goal | What to use in your order |
| --- | --- |
| Reuse the same generator settings | `Presets`. Fill in the fields and click `Save preset`. |
| Keep settings under one username or connect from your IP without a password | [Profiles](profiles.md). Set a traffic limit and get a link for IP rotation. |
| Give someone a separate password and track their usage | [Users](users.md). Each user gets individual credentials and a quota. |

Copy the string from `Proxy List` into your app. See the [setup guides](../../setup-guides/getting-started.md) for examples for different devices and apps.
