---
description: "Check residential proxy usage by day, domain, and user. Choose a reporting period and count open connections."
---

# Residential proxy statistics

Open `Statistics` in the dashboard. The `Traffic Statistics` chart and `Requests Statistics` table have separate date ranges. Set the same dates to compare them.

Choose the API report that answers your question.

| Question | Report | Data in `results` |
| --- | --- | --- |
| When did usage rise? | `overall` | Start of each interval (`timestamp`), bytes transferred (`data`), and request count (`requests`) |
| Which sites used traffic? | `domains` | Domain `hostname`, bytes, and requests, sorted by usage from highest to lowest |
| How many connections are open? | `connections` | Connection count by group. No date range required. |

## Weekly usage

By default the report covers only the owner. Pass `include_sub_users=true` to include all sub-users. This example covers December 1 through 7 inclusive for an upgraded Premium order.

```http
GET /user/api/proxies/analytics/overall?proxy_type=premium&start=2026-12-01T00:00:00Z&end=2026-12-08T00:00:00Z&include_sub_users=true
Authorization: Bearer <API_KEY>
```

For upgraded orders, the API counts whole UTC days and includes the start date. If `end` is exactly midnight, that day is excluded. To include December 7, set the end to midnight at the start of December 8. The API ignores `timezone` for these orders.

If you omit `end`, the reporting period ends today. If you omit `start`, the report covers seven days up to the end of the period. Divide `data` by 1,073,741,824 to convert bytes to GB.

For periods over 31 days, `overall` returns daily usage and sets `requests` to `0`. To count requests, split the period into ranges of up to 31 days each. The `domains` report also has a 31-day limit.

## Domains for a single user

Use the `user_id` from the [user list](users.md). This example requests the first 20 domains for the same seven days.

```http
GET /user/api/proxies/sub-user/{user_id}/analytics/domains?proxy_type=premium&start=2026-12-01T00:00:00Z&end=2026-12-08T00:00:00Z&limit=20&offset=0
```

Follow `next` for the next page. It is `null` on the last page. Use `previous` to go back. The `domains` report omits the total `count`.

Set `limit` to 1–1024. Without it, `overall` covers the full period and `domains` returns up to 1024 domains.

## Open connections

```http
GET /user/api/proxies/analytics/connections?proxy_type=premium
```

For upgraded orders, top-level `connections` counts all open connections. In `results` the same field counts connections in each group. Use `server_ip` to match groups across requests. It doesn't reveal the exit IP.

For one user, call `GET /user/api/proxies/sub-user/{user_id}/analytics/connections?proxy_type=premium`. This is a live count. The `start`, `end`, and `timezone` parameters have no effect.
