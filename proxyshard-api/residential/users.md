---
description: "Give a user proxy access, adjust their quota, check remaining traffic, and reset their password."
---

# Users and proxy access

Create a sub-user to issue separate credentials and track individual usage. In the dashboard, open `Users`.

A quota limits how much traffic a user can consume. If you assign 2 GB to a user when the order has 10 GB left, all 10 GB remain available. Once that user consumes 0.5 GB, their quota has 1.5 GB left. The order has 9.5 GB left if nobody else used it.

Use a [profile](profiles.md) to store location and session settings under one username or connect by IP.

## Grant access

This example creates a Premium user with a 2 GB quota. Send your [API key](../getting-started.md) and a unique operation ID. If the connection drops, retry with the same `Idempotency-Key`.

```http
POST /user/api/proxies/sub-user?proxy_type=premium
Authorization: Bearer <API_KEY>
Idempotency-Key: <OPERATION_UUID>
Content-Type: application/json

{"name": "Anna", "data": 2}
```

Find the user in the `data` array. Save `user_id` to manage the user. The `first_name` field is their display name. For upgraded orders, use the user’s `username` and `proxy_password` in the [connection string](../../our-products/residential-proxies/connection-string.md).

## Find a user and check remaining traffic

```http
GET /user/api/proxies/sub-users?proxy_type=premium&search=Anna&limit=20&offset=0
GET /user/api/proxies/sub-user/{user_id}?proxy_type=premium
```

The first request searches by name or username. The `count` field counts matches across all pages. For the next page, increase `offset` by `limit`. The second request returns the user in the `data` array, which is empty if the user doesn't exist.

In the user record, `data` is the quota, `data_spent` is the amount used, and `data_remain` is the amount left. All three are in bytes. Upgraded orders also include `is_active`. Check [statistics](statistics.md) for usage by day and domain.

## Adjust the quota

To increase the quota by 0.25 GB, substitute the `user_id` from the user list.

```http
POST /user/api/proxies/sub-user/{user_id}/data/add?proxy_type=premium
Authorization: Bearer <API_KEY>
Idempotency-Key: <OPERATION_UUID>
Content-Type: application/json

{"data": 0.25}
```

To decrease the quota, use `POST /user/api/proxies/sub-user/{user_id}/data/subtract?proxy_type=premium`. Pass a positive amount in both cases. Adding 0.25 GB to 2 GB raises the quota to 2.25 GB.

Choose a unit when creating a user or adjusting the quota.

| Field | Value |
| --- | --- |
| `data` | 0.01 to 100,000 GB with up to two decimal places. |
| `data_bytes` | A whole number of bytes. For example, 0.25 GB is 268,435,456 bytes. |

Send one field. If both are present, `data_bytes` takes precedence. After a quota change, `order.data_remain` shows how many bytes the sub-user has left. If `order` is missing or `null`, fetch the user by ID.

If you get no response when creating a user or changing a quota, [retry with the same key](errors.md). These operations keep the key for 24 hours.

## Rename or delete a user

To rename a user, send `PATCH /user/api/proxies/sub-user/{user_id}?proxy_type=premium` with the body `{"name": "Anna 2"}`.

To delete a user, send `DELETE /user/api/proxies/sub-user/{user_id}`. Deleting the same user again also succeeds.

## Change a password

| Password owner | Request |
| --- | --- |
| One sub-user | `POST /user/api/proxies/sub-user/{user_id}/password?proxy_type=premium` |
| Order owner | `POST /user/api/proxies/password?proxy_type=premium` |

Update the password in apps using these credentials. Find the new password in `proxy_password`. If missing, fetch the user by ID or get [order details](README.md) for the owner.

In the dashboard, `Regenerate password` changes the order password. New connections can no longer use the old password. Sub-users keep their own passwords.
