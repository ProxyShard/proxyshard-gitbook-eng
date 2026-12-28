---
description: "Create a proxy profile, connect with credentials or an IP address, set a traffic limit, and change the IP using a link."
icon: sliders
---

# Profiles

On Standard and Premium, a profile works much like a [mobile proxy](../mobile-proxies.md). Add it to your app once, then manage its settings in the dashboard. For example, if you change the city, your next connection will use an IP from that city. The connection string in your app stays the same.

The `Profiles` tab combines features from `Presets` and [Users](users.md). Like a preset, a profile saves your location, session mode, and filters. You can also set a traffic limit and track usage for each profile, just as you would for an individual user.

Connect with a username and password or from an allowed IP address. For IP authentication, select `Access → IP whitelist` and add addresses or subnets to `Allowed IPs`. In `Sticky` mode, you can use a link to change the IP before the session expires.

## Create a profile

In your Premium order, open [Profiles](https://dashboard.shardx.com/en/residential-premium?tab=profiles) and click `Add profile` in the upper right.

<figure><img src="../../.gitbook/assets/residential-profiles-empty.png" alt="Profiles tab before you add a profile, with Add profile in the upper right"></figure>

In the `Create profile` window, enter a name and choose your connection settings.

<figure><img src="../../.gitbook/assets/residential-profiles-create.png" alt="Create profile form with location, session, access, and traffic settings"></figure>

| Field | What to enter |
| --- | --- |
| `Name` | A name you can recognize in the list, such as `Chile / Windows`. |
| `Country`, `Region`, `City` | Choose the country, region, and city of the exit IP. Leave `Random` in any field you don't need to specify. |
| `ISP` | On Premium, select a provider after choosing a country. You can skip the region and city. |
| `ISP type` | On Premium, choose `Any` to allow any residential ISP or `Mobile` for a mobile operator. |
| `Session` | Select `Rotating` to allow a different IP on each new connection or `Sticky` to keep one IP for the session. |
| `Session mode` | Appears on Premium when you select `Sticky`. Controls what happens if the device stops responding. |
| `Device OS` | On Premium, choose a device operating system such as `Windows`. Leave `Unset` to allow any OS. |
| `Access` | Choose `Login and password` to use credentials or `IP whitelist` to allow connections from specific IP addresses. |
| `Traffic limit (GB)` | Set the maximum traffic the profile can use in GB. Leave this field blank to let the profile use all the traffic left on the order. |

### What happens if the device goes offline

In a Premium profile, select `Session → Sticky`. The `Session mode` field gives you two options.

* `Default(after 5sec)`. If the device stops responding for more than five seconds, the proxy can switch to another IP.
* `Static`. If the device goes offline, the session stays linked to it until the `TTL` expires. You can reconnect with the same IP only if the device comes back online during that time. After the `TTL` expires, the proxy selects another device for the next connection.

In the main proxy generator, `Static` corresponds to [Static IP](how-to-use-residential-proxies.md).

## Connect with a username and password

Under `Access`, select `Login and password` and click `Create`. Each profile has its own username and password. The order password does not work for it, so you can share one profile without exposing the rest. The password appears right after you create the profile, and you can copy it later from the profile list. Leave the location and session mode out of the username.

To change the password, click `New password`. The old password stops working immediately, and the profile's open connections close.

## IP authentication

To connect without credentials, use the public IP of the computer or server that connects to ShardX. Use `Country` to choose the exit location that websites see.

1. Under `Access`, select `IP whitelist`.
2. In `Allowed IPs`, enter up to 64 addresses or subnets, one per line. You can enter a single IP (`203.0.113.7`) or a subnet in CIDR notation (`198.51.100.0/24`).
3. Click `Create`.

<figure><img src="../../.gitbook/assets/residential-profiles-ip-whitelist.png" alt="Profile for Chile using Besthost Spa, Rotating sessions, Windows devices, and IP authentication"></figure>

With `Rotating` and `Windows` selected, the proxy looks for Windows devices on the Besthost Spa network in Chile. The exit IP can change with each new connection. The address in `Allowed IPs` stays the same.

{% hint style="info" %}
If you allow your office's public IP, every device that uses that IP to reach the internet can connect to the profile port.
{% endhint %}

## Copy the connection string

On the `Profiles` tab, find the profile in the `Name` column. Check the country and provider under `Location`. Above the list, select a string format and a protocol, either `HTTP` or `SOCKS5`. Under `Endpoint`, click `Copy string` and paste the string into your [app](../../setup-guides/getting-started.md).

<figure><img src="../../.gitbook/assets/residential-profiles-list.png" alt="Profile showing the server and port, allowed IP, rotation link, location, and remaining traffic"></figure>

If your app has separate fields and you use IP authentication, enter the server and port from your profile's `Endpoint` column. The screenshot shows `relay-eu.shardx.com` and port `10000`. HTTP and SOCKS5 use the same port. Leave the username and password blank.

If you can't connect, check that your device's public IP is listed under `Access`. It may change when you switch from your office network to your home network.

## Edit a profile

Click `⋮` at the right of the profile row and choose the edit option. You can edit the same fields you filled in when creating the profile. Save your changes. New connections will use the updated settings.

For example, if your server's public IP changes, replace the old address in `Allowed IPs`. The profile’s port stays the same when you edit this list.

## Traffic limits

Profiles share the order’s traffic. Setting a limit caps how much traffic a profile can use without reserving any of it. `Traffic limit (GB)` shows the profile’s remaining traffic and its limit. `Traffic remaining` at the top shows how much traffic remains on the order.

In the screenshot, the profile has 12 GB left out of 12 GB. The order has only 5 GB left, so the profile can use at most 5 GB before the next top-up. If other connections use 1 GB, that leaves 4 GB.

If the profile reaches its limit while the order still has traffic, open the profile via `⋮`, increase `Traffic limit (GB)`, and save. If the order runs out of traffic, click `Add Traffic` and [top up the order](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Change the IP using a link

In `Sticky` mode, you can change the IP before the session ends. The link appears in the `IP rotation link` column after you create the profile.

1. Click the copy icon next to the link. If your app has an IP rotation URL field, paste the link there.
2. When you need a new IP, trigger rotation in the app or open the link once in your browser. Active connections using this profile will be re-established.

In `Rotating` mode, shown in the screenshot, the proxy selects an IP for each new connection. You don’t need to open the link before each connection.

{% hint style="warning" %}
Anyone with the link can change the profile's IP. If you shared it by mistake, click `Reissue`. This creates a new link and disables the old one.
{% endhint %}

Use the link at most once a minute. Each profile has its own counter.

## Manage profiles with the ShardX API

You can create and edit profiles through the API on Standard and Premium without a reseller account.

Copy your [API key](../../proxyshard-api/getting-started.md) from the dashboard. Send requests to `https://user-api.shardx.com`. The examples use `proxy_type=premium` for Premium. For Standard, use `proxy_type=standart`. Check the plan and remaining traffic in [order details](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-profile).

### Create or edit a profile

Generate a UUID and insert it into the [PUT request URL](https://docs.shardx.com/eng/shardx-api/residential-proxies#put-user-api-proxies-profiles-profile_id). Enter the profile name in `name`. This is the only required field in the request body. The example selects a device in Dallas with UDP support for a `Sticky` session lasting up to 30 minutes.

```http
PUT /user/api/proxies/profiles/4a60327b-5306-4f66-8175-2a733426a521?proxy_type=premium
Authorization: Bearer <API_KEY>
Content-Type: application/json

{
  "name": "Dallas",
  "country": "us",
  "region": "texas",
  "city": "dallas",
  "sticky": true,
  "ttl_secs": 1800,
  "udp": true
}
```

On success, the API returns `200`. Check `profile.connection.auth` for the authentication method.

* `password`. Use the profile's `proxy_username` and `proxy_password`. Take the host and either `http_port` or `socks5_port` from `connection`. The profile list includes the same details. You can also [get the password](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-profiles-profile_id-password) separately or [change it](https://docs.shardx.com/eng/shardx-api/residential-proxies#post-user-api-proxies-profiles-profile_id-password). To set your own password, include `proxy_password` in the request.
* `ip`. To connect without a password, include `"allowed_ips": ["203.0.113.7"]` in the request, replacing the example address with your public IP. Connect using `host` and `port` from `profile.connection`.

To [filter by speed](how-to-use-residential-proxies.md), set `"sticky": true` and pass `"speed": "medium"` or `"speed": "high"`. If a lower speed is acceptable, add `"fallback": "best"`. For `Static IP` on Premium, set `"session_mode": 2` with `"sticky": true`. On Premium, the `os` filter works in both `Sticky` and `Rotating` modes. Send `speed`, `fallback`, and `"udp": true` only with `"sticky": true`; otherwise the API returns `400`.

To edit a profile, send a `PUT` request with the same UUID and the full set of updated settings. These apply to new connections. To find an existing UUID, look for the `profile` field in the corresponding entry in the [profile list](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-profiles).

### Change the traffic limit

To set a 1 GB limit on a new profile, include `"cap_bytes": "1073741824"` in the request. This field takes a byte count as a string.

To [change an existing limit](https://docs.shardx.com/eng/shardx-api/residential-proxies#post-user-api-proxies-profiles-profile_id-data-op), replace `{profile_id}` with the profile UUID. Generate a separate UUID for `<OPERATION_UUID>`. This request adds 0.5 GB to the limit.

```http
POST /user/api/proxies/profiles/{profile_id}/data/add?proxy_type=premium
Authorization: Bearer <API_KEY>
Idempotency-Key: <OPERATION_UUID>
Content-Type: application/json

{"data": 0.5}
```

To lower the limit, replace `add` with `subtract`. Generate a new `Idempotency-Key` for each operation. If the response is lost, retry the same request with the same key within seven days to avoid changing the limit twice. Check `profile.traffic.left_bytes` for the remaining bytes.

### Rotate the IP with the API

1. [List profiles](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-profiles) with `GET /user/api/proxies/profiles?proxy_type=premium`. If the profile already has a `rotation.url`, use that link and go to step 3.
2. If `rotation` or `rotation.url` is `null`, [issue a link](https://docs.shardx.com/eng/shardx-api/residential-proxies#post-user-api-proxies-profiles-profile_id-rotation) with `POST /user/api/proxies/profiles/{profile_id}/rotation?proxy_type=premium`. Save `profile.rotation.url` from the response. Issuing a new link invalidates the previous one.
3. To change the IP of a `Sticky` session, send one [`GET /user/api/rotate/{token}`](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-rotate-token) or [POST](https://docs.shardx.com/eng/shardx-api/residential-proxies#post-user-api-rotate-token) request to the saved URL without an API key. A `200` response means the request succeeded. By default, the response is a web page; with the `Accept: application/json` header, you get JSON with `"status": "ok"`. Active connections using this profile will be re-established.

To [revoke the link](https://docs.shardx.com/eng/shardx-api/residential-proxies#delete-user-api-proxies-profiles-profile_id-rotation), send `DELETE` to the URL from step 2 with your API key. The profile stays available. [Deleting the profile](https://docs.shardx.com/eng/shardx-api/residential-proxies#delete-user-api-proxies-profiles-profile_id) disables its login and port and closes its active connections.

### Troubleshoot errors

**Creating or editing a profile**

| HTTP | Example response | What to do |
| --- | --- | --- |
| `400` | `User don't have active order with this proxy type` | Check that you have an active order for the selected plan. This response is plain text. |
| `401` | `{"success":false,"message":"Invalid API key"}` | Check the key in the `Authorization: Bearer <API_KEY>` header. |
| `502` | `{"success":false,"message":"Temporarily unavailable, retry later"}` | Retry the `PUT` request later with the same UUID and settings. |

For a `400` response in JSON, check `code`. For example, `speed_off` means that the speed filter is unavailable for this order. Remove `speed` and `fallback` from the request. For `ip_overlap`, remove from `allowed_ips` the address or subnet that is already used in another list on the same port, or create a new profile. Editing the list keeps the port unchanged. For `password_in_use`, choose another password.

For `409`, check `idempotency_state`. The value `in_progress` means the operation is still running. For `unknown`, check the result in the profile list first.

**Using an IP rotation link**

| HTTP | Example response | What to do |
| --- | --- | --- |
| `404` | `{"status":"invalid_link","message":"This reset link is not valid"}` | Check `rotation.url` in the profile list. Someone may have reissued or revoked the link. |
| `429` | `{"status":"cooldown","message":"The profile was reset too recently. Please wait before trying again.","retry_after":42}` | At least one minute must pass between IP changes of the same profile. `retry_after` shows how many seconds are left. Check whether multiple apps are calling the link at once. |
| `503` | `{"status":"unavailable","message":"Reset service is not responding"}` | IP rotation is temporarily unavailable. Try the same link again in a minute. |

The link opens a page in a browser. To get JSON as in the table, send the `Accept: application/json` header.

If your app can’t connect to the HTTP proxy, check the `X-Error-Code` and `X-Error-Message` headers. A `407` response with code `1004` means no traffic is left. Check the remaining traffic on the order and the profile’s limit.

For `503`, code `4001` means there is no matching device in the selected location. Code `4004` means the device assigned to this session does not support UDP. [All proxy error codes](https://docs.shardx.com/eng/shardx-api/residential-proxies).
