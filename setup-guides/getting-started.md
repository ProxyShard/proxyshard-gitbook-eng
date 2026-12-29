---
description: "Quick start with ShardX proxies: find your order credentials, choose a protocol, and configure a connection."
icon: clipboard-list
---

# Setup guide

Before you set up the proxy in your app, copy the connection string from your order.

{% hint style="info" %}
Datacenter and ISP proxies use the same port for HTTP and SOCKS5. The HTTP / SOCKS5 switch in the order only changes the displayed proxy string and remains for compatibility with older setups. Select the required protocol in your application and use the port shown in the order.
{% endhint %}

## Residential proxies

[Open your order](https://dashboard.shardx.com/en/residential-premium) and go to the `Configuration` tab.

1. Under `Country`, select a country or leave `Random` selected if any country will do.
2. Under `Connection`, click `Generate proxy`.
3. Copy the entire line from `Proxy List` and paste it into your app’s proxy settings.

Reloading the page clears `Proxy List`. To keep all the strings, click `Copy all` or save them to a file with `Export All`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/residential-quick-start_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/residential-quick-start_white.png" alt="Country selection, Generate proxy button, and the connection string in Proxy List.">
  </picture>
</figure>

## Datacenter and ISP proxies

Open [your order](https://dashboard.shardx.com/products) and copy the connection string from `Proxy List`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/static-proxy-setup_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/static-proxy-setup_white.png" alt="Connection details for datacenter and ISP proxies">
  </picture>
</figure>

## Connection string format

The standard format is `server:port:login:password`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/proxy-format-breakdown_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/proxy-format-breakdown_white.png" alt="Proxy connection string structure">
  </picture>
</figure>

| Field | Description |
|---|---|
| `Server / Host` | The proxy server IP address or hostname |
| `Port` | The connection port |
| `Login` | The username. For residential proxies, it may also contain targeting parameters |
| `Password` | The access password |

If the application does not accept a complete connection string, enter these values in separate fields.

## Selecting a protocol

For datacenter and ISP proxies, switch the format in `Proxy List`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/proxy-protocol-toggle_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/proxy-protocol-toggle_white.png" alt="Switching the protocol in Proxy List">
  </picture>
</figure>

For residential proxies, open `Protocol` under `Connection` and select the protocol your app uses (`HTTP` or `SOCKS5`). Then click `Generate proxy`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/residential-protocol_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/residential-protocol_white.png" alt="Protocol field in the Connection section with HTTP selected.">
  </picture>
</figure>

Mobile proxies accept HTTP and SOCKS5 connections on the assigned port. No additional format switch is required in the order.
