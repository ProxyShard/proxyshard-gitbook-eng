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
