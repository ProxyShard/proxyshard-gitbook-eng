---
description: "Create a residential proxy profile, allow IP authentication, limit traffic, and issue an IP rotation link."
---

# Profiles and IP rotation

ShardX stores connection settings in a profile. If you change the city from Dallas to another location, new connections use the new location. Your apps can keep the same connection string.

Upgraded Standard and Premium orders support profiles. Check `features_new` and `features.profiles` in [order details](README.md).

## Create or update a profile

1. Generate and save a UUID for your profile. This example uses `4a60327b-5306-4f66-8175-2a733426a521`.
2. Put the UUID in the path, the plan in `proxy_type`, and the settings in the request body. Each profile requires a `name`.
3. Read `profile.connection` in the response for the server, authentication method, and ports.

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

The example sets a 30-minute session. With `"udp": true`, only devices that support UDP qualify. With `"udp": false`, the proxy skips the UDP check. If you omit `sticky`, it defaults to `false`.

To update the profile, send `PUT` with the same UUID and all desired settings. Repeating the same body has no further effect. The API ignores unknown fields and `null` values. Check `profile` or list your profiles.

```http
GET /user/api/proxies/profiles?proxy_type=premium
```

In the `profiles` array, find the entry whose `profile` field holds your UUID. The profile supplies the location and session settings. Leave them out of the profile username.

## Speed and session mode

To filter devices by speed, set `"sticky": true` and specify `speed`. Use `medium` for at least 10 Mbps or `high` for at least 25 Mbps. To allow slower devices when needed, add `"fallback": "best"`.

```json
{
  "name": "Germany High",
  "country": "de",
  "sticky": true,
  "speed": "high",
  "fallback": "best"
}
```

Here the proxy looks for a device in Germany with at least 25 Mbps. If the only speeds are 12 and 17 Mbps, it picks 17 Mbps. Without `speed`, speed is ignored and `fallback` has no effect.

On Premium, `os` works with both `Rotating` and `Sticky`. With `"sticky": false` and `"os": "windows"`, every new connection uses a Windows device.

On Premium with `"sticky": true`, set `session_mode` to control failover. With `1`, the IP may change if the device disconnects. With `2`, equivalent to `Static IP` in the dashboard, the session keeps the same IP even if the device is temporarily offline.

## Connect by password or IP

When `allowed_ips` is empty, use the profile username `rp_…` and order password `proxy_password`. The `connection` object contains `auth: "password"`, `host`, `login`, and the ports `http_port` and `socks5_port`.

If your app can't send credentials, list the clients' public IPs in `allowed_ips`. You can enter individual addresses or CIDR subnets. This body enables IP access for the same profile.

```json
{
  "name": "Dallas",
  "country": "us",
  "region": "texas",
  "city": "dallas",
  "sticky": true,
  "ttl_secs": 1800,
  "udp": true,
  "allowed_ips": ["203.0.113.7", "198.51.100.0/24"]
}
```

Replace the examples with the public IPs your app uses to connect to ShardX. The profile still determines the exit country.

With `connection.auth: "ip"`, use `connection.host` and the assigned `connection.port` for HTTP or SOCKS5. No password is required. All devices sharing an allowed public IP can connect.

The port stays the same when you edit the list. If an address or subnet overlaps another profile's list on that port, the API returns `409`. Remove the overlap or create another profile with a new UUID.

## Traffic limit

When creating a profile, you can set a traffic limit by passing the byte count as a decimal string. For example, `"cap_bytes": "1073741824"` sets a limit of 1 GB. All traffic still counts against the order.

To raise the limit by 0.5 GB, replace `{profile_id}` with the profile UUID and send a unique [Idempotency-Key](errors.md).

```http
POST /user/api/proxies/profiles/{profile_id}/data/add?proxy_type=premium
Authorization: Bearer <API_KEY>
Idempotency-Key: <OPERATION_UUID>
Content-Type: application/json

{"data": 0.5}
```

To lower the limit, replace `add` with `subtract` and use a new key. For an exact byte count, pass `data_bytes`. If you send both fields, the API uses `data_bytes`.

Check `profile.traffic` in the response. The `own_limit` flag indicates a separate limit. The API returns the limit, usage, and remainder in bytes as strings in `cap_bytes`, `spent_bytes`, and `left_bytes` respectively.

## Rotate the IP using a link

In `Sticky` mode, you can change the IP before the session ends by calling the existing rotation link. Issuing a new link disables the previous one in every app.

1. Find the profile in the response to `GET /user/api/proxies/profiles?proxy_type=premium`. If `rotation.url` contains a link, copy it into your app and go to step 3.
2. If `rotation` is `null`, the profile has no link. If `url` is `null`, the API can’t display the link. In either case, issue a link by sending `POST /user/api/proxies/profiles/{profile_id}/rotation?proxy_type=premium` with your API key. Copy `profile.rotation.url` from the response into your app.
3. To change the IP, send one request to the copied URL. Use either `GET /user/api/rotate/{token}` or `POST /user/api/rotate/{token}`. Active connections for this profile will reconnect. The server returns `204` with an empty body on success.

{% hint style="warning" %}
Anyone with the link can change the IP without an API key. Even opening it in a browser triggers rotation. Keep it private and avoid using it for availability checks.
{% endhint %}

Use the link at most once per second. After `429`, wait before retrying. A `404` response indicates an unknown or revoked link. For `503`, try again later.

To revoke the link, send `DELETE /user/api/proxies/profiles/{profile_id}/rotation?proxy_type=premium` with your API key. The profile’s `rotation` field becomes `null`.

## Delete a profile

`DELETE /user/api/proxies/profiles/{profile_id}?proxy_type=premium` disables the profile username and port and closes its connections. To revoke only the link, use the path ending in `/rotation`.
