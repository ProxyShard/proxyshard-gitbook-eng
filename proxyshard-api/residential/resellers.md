---
description: "Filter locations by device count and customize proxy usernames for ShardX reseller accounts."
---

# Reseller settings

## Find locations by device count

In `countries`, `regions`, `cities`, and `isps` responses, `devices` shows the number of devices currently available. A value of `null` means the count is unknown. Parent objects such as a city's `country` omit the count.

For US regions with at least 50 devices, set `min_count=50`.

```http
GET /user/api/proxies/regions?proxy_type=premium&country_code=us&min_count=50
Authorization: Bearer <API_KEY>
```

Add `max_count` for an upper bound. For example, `min_count=50&max_count=100` includes both endpoints. Use nonnegative integers. The maximum must be at least the minimum.

Upgraded orders hide locations with no devices by default. Pass `min_count=0` to include them. Before the upgrade, only Premium supports device-count filters. Accounts without permission receive `403` when using these filters.

## Customize the username format

You can rename parameters and customize separators. A client using `shop24-country-us-region-texas` could then send the same parameters as `shop24_c-us_state-texas`. The username must still come first.

Changes affect the reseller and all sub-users. Check which formats they currently use first.

### 1. Read the current settings

```http
GET /user/api/proxies/login-format?proxy_type=premium
Authorization: Bearer <API_KEY>
```

If the API returns `{"success": true, "available": false}`, check that you have a reseller account and the order has [new features](README.md) enabled. If `available: true`, save the current `revision` for the next request.

| Field | Purpose |
| --- | --- |
| `original` | Whether strings starting with `plan-` are accepted |
| `standard` | Whether the standard `login-key-value` format is accepted |
| `definition` | Custom separators and parameter names. `null` means the standard format. |

### 2. Set separators and parameter names

In this example, `revision` is `"0"`. Replace it with the value from your response. Omit `original` and `standard` to keep their current values.

```http
PUT /user/api/proxies/login-format?proxy_type=premium
Authorization: Bearer <API_KEY>
Content-Type: application/json

{
  "expected_revision": "0",
  "definition": {
    "between": "_",
    "equals": "-",
    "names": {
      "country": "c",
      "region": "state"
    }
  }
}
```

Here `between` separates the username and successive parameters. The `equals` separator goes between each parameter name and its value. Choose one character from `- _ . ~ ; , =` for each separator. Each name in `names` must be unique and contain 1–16 lowercase Latin letters, digits, or underscores.

### 3. Test a new connection

In the `PUT` response, check `definition` and the new `revision`. Connect with the updated string. Existing connections stay open. Clients using a disabled format on their next connection receive `407`.

If a `409` response contains `revision_conflict` in `message`, the settings have changed since your last request. Repeat the `GET` and compare the latest settings with your edits. In the next `PUT`, set `expected_revision` to the `revision` from that response.

To restore the standard format, send `PUT` with the current `expected_revision`, `"definition": null`, and `"standard": true`. Disabling the standard format requires a custom format.
