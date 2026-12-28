---
description: "Give each user separate proxy credentials, set up connections, check usage, and adjust traffic limits."
icon: users
---

# Users

If several people share an order, use `Users` to give each person a proxy username, password, and traffic limit. You can track each person's usage here.

To connect from a specific IP without a password or change the exit IP using a link, create a [profile](profiles.md).

## Add a user

In your Premium order, open [Users](https://dashboard.shardx.com/en/residential-premium?tab=users) and click `Add user` in the upper right.

<figure><img src="../../.gitbook/assets/residential-users-list.png" alt="Users tab showing Add user, the proxy password, traffic usage, and the user's limit"></figure>

Fill in both fields in `Create user`.

| Field | What to enter |
| --- | --- |
| `Name (required)` | Enter a display name so you can find the user in the list. |
| `Traffic limit (GB)` | Set the maximum usage in GB with the slider or enter a number on the right. |

<figure><img src="../../.gitbook/assets/residential-users-create.png" alt="Create user dialog with the name field, slider, and traffic limit in GB"></figure>

The screenshot shows a limit of `0`. Enter the amount you want, for example `2` for 2 GB, and click `Create user`. The new user appears in the list.

## Set up a proxy for a user

Click `Open` in the user’s row. The display name appears next to `sub-user` at the top. On this page, `Traffic remaining` shows the user’s remaining quota.

<figure><img src="../../.gitbook/assets/residential-users-proxy-settings.png" alt="User page showing remaining traffic, User Settings, and proxy generation options"></figure>

1. Under `Location`, choose a country, region, and city. Leave `Random` if location doesn't matter. On Premium, you can also choose an ISP and network type.
2. Under `Session & filters`, select a session mode. For `Sticky`, set the session duration in `TTL`. With `Rotating`, the IP can change on each new connection. Premium also offers `Static IP`. See [Sessions and filters](how-to-use-residential-proxies.md) for details about these modes and the `Speed`, `Fallback`, and `Device OS` settings.
3. Under `Connection`, select the protocol (`Protocol`), server (`Relay`), and port (`Port`). The server address appears in `Host`. Set `Amount` to the number of strings you need. Enable `UDP` to select devices that support UDP.
4. Click `Generate proxy` and share the [connection string](connection-string.md) from `Proxy List` with the user. It already contains their username and password.

You can copy the password separately from the `Proxy password` column on the `Users` tab. Changing the order password leaves the user's password unchanged.

## Check usage and remaining traffic

Click `Back to users` to return to the list. The `Used(GB)` column shows how much traffic the user has consumed, and `Allocated` shows their limit.

Setting a limit doesn't reserve traffic. In the first screenshot, the user's limit is 23 GB and the order has 5 GB left. Even though the user's page shows `23.00 of 23.00 GB`, they can use at most 5 GB until you top up.

Suppose only this user consumes traffic. After they use 1 GB, they have 22 GB left under their limit, but the order has only 4 GB left.

## Change a user's name or limit

In `Users`, open the `⋮` menu next to `Open`. If you're on the user's page, click `User Settings`. Change `Name` or `Traffic limit (GB)` and save.

If the order has run out of traffic, raising the user's limit won't restore access. Click `Add Traffic` at the top of `Users` and [top up the order](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

Use the API to [create a user](https://docs.shardx.com/eng/shardx-api/residential-proxies#post-user-api-proxies-sub-user), [list users](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-sub-users), [increase](https://docs.shardx.com/eng/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-data-add) or [decrease](https://docs.shardx.com/eng/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-data-subtract) a traffic limit, and [check usage by day and domain](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind).

## User profiles for resellers

With a reseller account, you can use the API to create profiles for your users. Each profile stores a location and session mode and connects with its own username and password or from an allowed IP. Without reseller status, the API returns `403` with the code `reseller_only`.

1. Get the `user_id` from the [user list](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-sub-users).
2. Generate a UUID for the profile and send a [PUT request](https://docs.shardx.com/eng/shardx-api/residential-proxies#put-user-api-proxies-sub-user-user_id-profiles-profile_id). The fields are the same as for a [regular profile](profiles.md). The profile in this example can use 1 GB.

```http
PUT /user/api/proxies/sub-user/{user_id}/profiles/{profile_id}?proxy_type=premium
Authorization: Bearer <API_KEY>
Content-Type: application/json

{
  "name": "Dallas",
  "country": "us",
  "sticky": true,
  "ttl_secs": 1800,
  "cap_bytes": "1073741824"
}
```

3. Take the profile's `proxy_username` and `proxy_password` from the response. The profile list includes them too. You can also [get the password](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-profiles-profile_id-password) separately or [change it](https://docs.shardx.com/eng/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-profile_id-password).
4. Give them to the user along with the host and port from `connection`. If you set `allowed_ips`, `host` and `port` are enough to connect.

The profile limit works inside the user's limit. Profile traffic is counted against the profile, the user, and your order. When the user runs out of traffic, their profiles stop working too, even if the profiles have traffic left in their own limits.

The user and their profiles share connections and speed. The user's limits cover all of them together.

You can [create or delete up to 100 profiles](https://docs.shardx.com/eng/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-bulk) in one request. A profile limit is [changed with a separate request](https://docs.shardx.com/eng/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-profile_id-data-op). To see the user's usage together with their profiles, add `include_profiles=true` to the [analytics request](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind).

To see the usage of your whole account in one request, add `include_sub_users=true` to the [account analytics request](https://docs.shardx.com/eng/shardx-api/residential-proxies#get-user-api-proxies-analytics-kind). It covers you, all your users and all their profiles, including deleted ones. You don't need to list the users, and their number is not limited.

The whole account:

```http
GET /user/api/proxies/analytics/overall?proxy_type=premium&start=2026-12-01&end=2026-12-27&include_sub_users=true
Authorization: Bearer <API_KEY>
```

One user with their profiles:

```http
GET /user/api/proxies/sub-user/{user_id}/analytics/overall?proxy_type=premium&start=2026-12-01&end=2026-12-27&include_profiles=true
Authorization: Bearer <API_KEY>
```
