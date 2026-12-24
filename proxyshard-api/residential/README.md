---
description: "Check your ShardX order features, look up location codes, and build a residential proxy connection string."
---

# Residential proxies via API

Get the order username and password, choose a location, and build a connection string in your app. To update settings for all clients sharing a username, create a [profile](profiles.md).

The residential proxy API supports Standard and Premium. Set `proxy_type` to `standart` for Standard or `premium` for Premium. For relative paths, use the base URL `https://user-api.shardx.com` and the header `Authorization: Bearer <API_KEY>`. IP rotation links don't require the header.

## Check your order

Send a request with your [API key](../getting-started.md). The `curl` examples read the key from the `SHARDX_API_KEY` environment variable.

```bash
curl -sS 'https://user-api.shardx.com/user/api/proxies/profile?proxy_type=premium' \
  -H "Authorization: Bearer $SHARDX_API_KEY"
```

Use `GET /user/api/proxies/profile?proxy_type=premium` for Premium order details. To list the saved profiles for the same order, use the plural path, `GET /user/api/proxies/profiles?proxy_type=premium`.

| Field | What to check |
| --- | --- |
| `proxy_username` and `proxy_password` | Proxy credentials. If the username is `null`, copy it from a string generated in the dashboard. |
| `data`, `data_spent`, `data_remain` | The order owner's total, used, and remaining traffic in bytes. |
| `plan`, `status`, `expires` | Plan, status, and expiration date, available after the order upgrade. `expires: null` means no expiration date is set. |
| `features_new` | Whether the order has new features. For profiles, check the plan and `features.profiles` too. For the [reseller format](resellers.md), check `available` in the `login-format` response. |
| `features` | Settings the order supports. `null` means the API can't report them yet. |

Check `features.isp` for ISP selection, `features.type` for mobile ISPs, and `features.os` for OS filtering.

The `features.speed` field on the order is a `boolean` flag. It tells you neither the selected threshold nor the actual connection speed. To check the threshold, look for `-speed-medium` or `-speed-high` in the [connection string](../../our-products/residential-proxies/connection-string.md) or inspect `speed` in the [profile](profiles.md). Without a threshold, the proxy ignores speed when selecting a device.

Unsupported filters are ignored in a proxy string. Saving a profile with one returns an error. For example, with `features.os: false`, a profile request containing `os` returns `os_off`.

## Choose a location

For an IP in Dallas, take `code` from the matching entry in `results` at each step. Use `name` as the display label.

```http
GET /user/api/proxies/countries?proxy_type=premium
GET /user/api/proxies/regions?proxy_type=premium&country_code=us
GET /user/api/proxies/cities?proxy_type=premium&country_code=us&region_code=texas
GET /user/api/proxies/isps?proxy_type=premium&country_code=us&region_code=texas&city_code=dallas
```

Stop after the first request if you only need a country. For all providers in a country, pass only `proxy_type` and `country_code` to `isps`. Add `region_code` for a region. Always specify a city's region because city codes can repeat.

Before the upgrade, the ISP directory requires Premium and a country, region, and city. After the upgrade you can query any level. Check `features.isp` separately to see whether you can select an ISP for a connection.

Each of the four endpoints returns the full list. The `count` field gives the number of entries. Upgraded orders hide locations with no available devices by default. If you get `count: 0` and `results: []`, broaden your search from a city to its region. Resellers can [filter by device count](resellers.md).

### Filter mobile providers

```http
GET /user/api/proxies/isps?proxy_type=premium&country_code=us&type=mobile
```

For upgraded orders, `type=mobile` includes `mobile` and `both`, while `type=resi` includes `resi` and `both`. Providers marked `both` appear in both lists. You can also pass `type` to `countries`, `regions`, and `cities`.

The filter only changes the returned list. To use a mobile ISP on Premium, append `-type-mobile` to the username. For an API profile, send `"type": "mobile"` with `country`. ISP and network type selection requires neither region nor city.

## Build the connection string

For HTTP through the European relay, replace `<LOGIN>` and `<PASSWORD>` with the order credentials. In this example, `dallas01` is a session ID you choose.

```text
relay-eu.shardx.com:8080:<LOGIN>-country-us-region-texas-city-dallas-sid-dallas01-ttl-30m:<PASSWORD>
```

To start another session in the same city, replace `dallas01` with `dallas02`. See [connection string parameters](../../our-products/residential-proxies/connection-string.md).

## Top up order traffic

If a pay-per-GB order runs out of traffic, raising a user or profile limit won't help. Top up the order. Get `order_id` from the [order list](https://docs.shardx.com/eng/shardx-api/general) and substitute it for `{id}`.

{% hint style="warning" %}
This request charges your balance. Check the order ID and amount before sending. Include a unique [Idempotency-Key](errors.md) on the first attempt.
{% endhint %}

```http
POST /user/api/orders/{id}/add-bandwidth
Authorization: Bearer <API_KEY>
Idempotency-Key: <OPERATION_UUID>
Content-Type: application/json

{"amount": 1}
```

The example buys 1 GB. Set `amount` to a whole number of gigabytes up to 100,000. Enter any promo code in `promo_code`.

A `502` response means payment succeeded but the traffic wasn't added. Check `order_id` and `refunded`. If `true`, the payment was refunded to your balance. If `false`, contact support with the order ID before retrying.

## Manage your order

* [Profiles and IP rotation](profiles.md) covers saved settings, IP access, limits, and rotation links.
* [Users and access](users.md) covers separate credentials and quotas.
* [Statistics](statistics.md) covers traffic usage, requests by domain, and open connections.
* [Errors and retries](errors.md) explains how to diagnose failures and avoid changing a limit twice.

See the [Residential Proxies reference](https://docs.shardx.com/eng/shardx-api/residential-proxies) for full request and response schemas.
