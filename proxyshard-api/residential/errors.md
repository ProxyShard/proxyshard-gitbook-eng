---
description: "Diagnose ShardX API and proxy connection errors and retry a request without changing a quota twice."
---

# Errors and retries

Identify where the failure occurred. If you were reading an order or changing settings via `user-api.shardx.com`, check the API response. If an app couldn't connect through the proxy, check the proxy server response.

## The API rejected a request

Check `Content-Type`. In JSON, `message` usually explains the problem. Some errors include a `code` field. Some `400` responses are plain text.

| Response | What to check |
| --- | --- |
| `400 Invalid proxy type` | Check `proxy_type`. Use `standart` for Standard or `premium` for Premium. |
| `400 User don't have active order with this proxy type` | Make sure the selected plan has an active order. |
| `400 profiles_not_for_plan` | Profiles require Standard or Premium. |
| `400` with `speed_off`, `isp_off`, `type_off`, or `os_off` | The API rejected a profile parameter. Check [order details](README.md) and remove the unsupported parameter. |
| `401` | Send a valid API key in `Authorization: Bearer <API_KEY>`. |
| `403` when filtering by device count | Check access to the reseller filters `min_count` and `max_count`. |
| `404` for profiles | Check `features_new`. If `false`, profiles become available after the order upgrade. |
| `409` when saving a profile | If the response includes `idempotency_state`, check the earlier request as described below. For an address conflict, check `allowed_ips` for addresses or subnets that overlap another profile’s list on the same port. Remove the overlap or create a new profile. |
| `409` when changing the username format | If `message` contains `revision_conflict`, [fetch the current settings](resellers.md) and retry with the updated `expected_revision`. |

## An app can't connect through the proxy

When the HTTP proxy rejects a connection, the response body is empty. Check `X-Error-Code` for the ShardX error code and `X-Error-Message` for the reason. For example, with HTTP `503`, code `4001` means no device matched, while `4004` means the session device lacks UDP support.

| ShardX code | Cause | Action |
| --- | --- | --- |
| `1001` | Invalid credentials | Check the proxy username and password or allowed IPs |
| `1003` | Invalid username parameters | Check location codes, separators, and `sid` against the [string format](../../our-products/residential-proxies/connection-string.md) |
| `1004` | Traffic exhausted | Check the order balance and the user or profile limit |
| `2001` | Connection limit reached | Close unused connections and check [statistics](statistics.md) |
| `4001` | No matching device | Remove the ISP filter or select the entire region instead of one city |
| `4002` | Device stopped responding | Reconnect. If the IP can change, start a session with a new `sid`. |
| `4004` | Session device lacks UDP support | Check [UDP restrictions](../../our-products/restrictions.md) and enable `UDP`. For a new Sticky session, change `sid`. |
| `9001` | Service overloaded | Reconnect after 2 seconds |

SOCKS5 omits the error text. For example, `1001`, `1003`, and `1004` produce the same authentication status. To find the cause, try the HTTP port with the same credentials. See the [API reference](https://docs.shardx.com/eng/shardx-api/residential-proxies) for all codes.

If the proxy connected successfully and the destination site returned the error, ShardX codes don't apply.

## Retry after a lost connection

Suppose you add 1 GB to a user's quota and receive no response. The change may already have taken effect. To avoid adding another 1 GB when retrying, send `Idempotency-Key` **with the first request**.

1. Generate a unique operation key, such as a UUID. Send it in `Idempotency-Key`.
2. If the response is lost, repeat the same request with the same body and key before the key expires.
3. Generate a new key for each new top-up, even for the same amount.

For sub-user creation and quota changes via `data/add` or `data/subtract`, keys last 24 hours. A `409` response indicates the operation is still running or the same key was sent with different data.

For profile operations and traffic purchases, keys are kept for 7 days. The `Idempotency-Replayed: true` header means the API returned a saved result. If a `409` response includes `idempotency_state`, check its value. With `in_progress`, the operation is still running. With `unknown`, check the profile or order before starting another operation. Code `422` means the key was used for a different request.

If rate limiting returns `429`, the key remains unused. Wait for the specified interval and retry with the same key.
