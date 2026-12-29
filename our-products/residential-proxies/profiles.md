---
description: "Create a proxy profile, connect with credentials or an IP address, set a traffic limit, and change the IP using a link."
icon: sliders
---

# Profiles

On Standard and Premium, a profile works much like a [mobile proxy](../mobile-proxies.md). Add the proxy to your app once. If you later need an IP from a different city, change the city in the profile. The new setting takes effect on the next connection. The connection string in your app stays the same.

In `Profiles`, you can save settings as you would with a preset and set a traffic limit as you would for a [sub-user](users.md). Each profile has its own connection details. You can require a username and password or allow connections from specific IPs. In `Sticky` mode, each profile has a link for changing the IP.

## Create a profile

Open the [Profiles](https://dashboard.shardx.com/en/residential-premium?tab=profiles) tab in your order and click `Add profile` in the upper right. In `Create profile`, enter a name, configure the session, and choose how to connect.

The screenshot shows one form in two parts. The fields at the top (1–10) are on the left. The remaining fields and the `Create` button (11–16) are on the right.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-profiles-setup_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-profiles-setup_white.png" alt="Create profile form. The left side shows the name, quantity, location, and session settings. The right side shows filters, IP authentication, traffic limit, and the Create button.">
  </picture>
</figure>

| No. | Field | What to enter or select |
| --- | --- | --- |
| 1 | `Name` | Enter a name you can find in the list, such as `Test AL`. |
| 2 | `Quantity` | Leave `1` for a single profile or enter the number of profiles to create with the same settings. You can create up to 100 at once. |
| 3 | `Country` | Choose the country of the exit IP. Leave `Random` selected if any country will do. |
| 4 | `Region` | Select a region in the chosen country. |
| 5 | `City` | Select a city or leave `Random` selected if the city doesn’t matter. |
| 6 | `ISP` | On Premium, you can select a provider without specifying a region or city. |
| 7 | `ISP type` | On Premium, select `Any` for any home internet provider or `Mobile` for a mobile carrier. |
| 8 | `Session` | Choose `Sticky` to keep an IP for the session or `Rotating` to change IPs on new connections. Premium also offers `Static IP`. |
| 9 | `Session length (minutes)` | Enter the duration in minutes. Enter `30` for half an hour. On the `Configuration` tab, you would enter the same duration in seconds (`1800`) in the `TTL` field. |
| 10 | `Device OS` | On Premium, select the device operating system. Leave `Unset` selected if any OS will do. |
| 11 | `Speed`, `Fallback` | Choose `Medium` for at least 10 Mbps or `High` for at least 25 Mbps. Choosing `Speed → Off` disables speed filtering and hides `Fallback`. |
| 12 | `UDP` | Turn this on if you only want devices that support UDP. |
| 13 | `Access` | Choose `Login and password` to use a username and password or `IP whitelist` to allow access from specific IPs. |
| 14 | `Allowed IPs` | For `IP whitelist`, enter the public IP addresses or subnets you’ll connect from. You can add up to 64 entries, one per line. |
| 15 | `Traffic limit (GB)` | Set the maximum traffic the profile can use in gigabytes. Leave it blank to let the profile use all available traffic on the order. |
| 16 | `Create` | Click to create the profile. The IP rotation link will appear in the profile list. |

### What happens if the device goes offline

In `Sticky` mode, the proxy may switch to another IP. In `Static IP` mode on Premium, the session stays tied to the original device. You can’t connect through the profile while the device is offline. If it comes back online before the session ends, you can reconnect with the same IP. Once the session expires, the proxy selects another device.

In `Rotating` mode, the proxy selects a device for each new connection. Speed and UDP filters don’t apply in this mode.

### How Speed and Fallback work

If you select `Medium` or `High`, use `Fallback` to choose what happens when no device meets the speed requirement. With `Best`, the proxy picks the device closest to the requested speed. With `Off`, you can only connect through a device that meets the threshold. [See a speed filtering example](how-to-use-residential-proxies.md).

## Connect with a username and password

Under `Access`, select `Login and password` and click `Create`. Copy the profile’s username and password from `Credentials`. The order password won’t work here. You don’t need to append the location or session mode to the username.

To change the password, click `New password`. The old password stops working immediately, and all open connections for the profile close.

## IP authentication

Under `Access`, select `IP whitelist`. In `Allowed IPs`, enter the public IP of the computer or server your app uses to connect to ShardX. You can specify a single address (`203.0.113.7`) or a subnet in CIDR notation (`198.51.100.0/24`). Enter your own addresses and click `Create`.

For example, to use an Albanian IP from your office, select `Albania` under `Country`. Enter your office’s public IP in `Allowed IPs`. Websites will see the Albanian IP. Any device that uses the allowed office IP to access the internet can connect to the profile’s port without a username or password.

## Copy the connection string

Find your profile on the `Profiles` tab. Select the string format and protocol above the table. Click the copy icon next to the address in `Endpoint` and paste the string into your [app](../../setup-guides/getting-started.md).

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-profiles-overview_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-profiles-overview_white.png" alt="Profiles tab with the Test AL profile. The highlights identify Add profile, search, format, protocol, table columns, and the profile menu.">
  </picture>
</figure>

| No. | Control or column | What you can do |
| --- | --- | --- |
| 1 | `Add profile` | Create another profile. |
| 2 | `Search by name or login` | Find a profile by name or username. |
| 3 | String format | Choose the field order for copied strings. |
| 4 | Protocol | Choose `HTTP` or `SOCKS5`. |
| 5 | `Name` | Check the profile name, session mode, and duration. |
| 6 | `Endpoint` | Check the server and port and copy the connection string. |
| 7 | `Credentials` | Check the allowed IP or copy the username and password. |
| 8 | `IP rotation link` | Copy the link for changing the IP. |
| 9 | `Location` | Check the selected location. `Any` means no country is specified. |
| 10 | `Traffic limit (GB)` | Check the profile’s traffic limit. |
| 11 | `⋮` | Open the menu to edit the profile. |

If you selected `IP whitelist` and your app has separate fields, enter the server and port from `Endpoint`. In the example, both protocols use `relay-eu.shardx.com` on port `10000`. Leave the username and password blank.

If the connection fails, compare your current public IP with the addresses in `Credentials`. Your public IP may change when you switch from your office network to your home network.

## Edit a profile

Click `⋮` at the right of the profile row and choose the edit option. Change the fields you need and click `Save`. The updated settings apply to new connections.

For example, if your server’s public IP changes, replace the old address in `Allowed IPs`. The profile’s port stays the same.

## Traffic limits

All profiles share the traffic on one order. `Traffic limit (GB)` caps how much a profile can use without reserving that amount for it. `Traffic remaining` at the top shows the balance for the whole order.

For example, if the order has 1 GB left, a profile with a 44 GB limit can use at most 1 GB until you add more traffic. Other profiles on the order can use that same 1 GB.

If the profile reaches its limit and the order still has traffic, open the profile from `⋮`, increase `Traffic limit (GB)`, and click `Save`. If the order has run out of traffic, click `Add Traffic` to [top up the order](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Change the IP using a link

In `Sticky` mode you can change the IP before the session ends. The link appears in `IP rotation link` once you create the profile.

1. Click the copy icon next to the link. If your app has an IP rotation URL field, paste the link there.
2. When you need another IP, trigger rotation in the app or open the link once in your browser. The profile’s active connections will reconnect.

In `Rotating` mode, the proxy selects an IP for each new connection. You can skip the link.

{% hint style="warning" %}
Anyone with the link can change the profile’s IP. If you shared it by mistake, click `Reissue`. This creates a new link and disables the old one.
{% endhint %}

You can use the link once per minute. This limit applies separately to each profile.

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
