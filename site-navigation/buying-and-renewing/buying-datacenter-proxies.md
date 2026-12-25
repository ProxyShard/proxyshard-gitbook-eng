---
description: "How to purchase or renew ShardX datacenter proxies, including location, billing period, IP quantity, and add-ons."
icon: server
---

# Purchasing Datacenter proxies

## Purchasing proxies

To purchase [Datacenter proxies](https://dashboard.shardx.com/datacenter-proxy):

1. Open `Datacenter Proxy`.
2. Select the proxy country in `Proxy region`.
3. Select a payment period in `Billing cycle`.
4. Enter the number of proxies in `Number of proxies`.
5. Enable `Auto renew` if you want the order to renew automatically.
6. To use p0f, turn on `Enable p0f settings` and enter the number of p0f slots in `Total slots`.
7. Under `Optional add-ons`, review the `Enable latency masking` setting. By default, [latency masking](../../our-products/latency-masking.md) is on for every IP. Each slot costs $0.15 per month. This option is available for all rental periods.
8. To change the number of slots, click the pencil icon next to `Total slots` under `Enable latency masking` and enter the new quantity. Turn off the switch if you don’t need masking.
9. If you have a promo code, enter it in `Promocode` and click `Apply`.
10. Check `Total` in the `Checkout` section. If you selected masking, the `Latency masking` line shows the cost for the full rental period. Click `Buy now`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-purchase-form_white.png" alt="Proxy purchase form">
  </picture>
</figure>

## Paying for the order

After you click `Buy now`, an invoice with the `Unpaid` status opens. Check the `Total amount`, then click `Pay with Wallet`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-invoice-payment_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-invoice-payment_white.png" alt="Paying an invoice with the ShardX balance">
  </picture>
</figure>

After payment, the order appears under `Active products` and in [`My orders`](https://dashboard.shardx.com/products). A paid order has the `Active` status.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-active-products_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-active-products_white.png" alt="Active proxy orders">
  </picture>
</figure>

{% hint style="warning" %}
The proxies will start working within 1-2 minutes while the order is being synchronized.
{% endhint %}

## Renewing an order

You can renew an order automatically or manually.

In the p0f and latency masking settings, you can buy more slots or move a slot to another IP in the same order. Turning off masking frees up the slot. Your renewal price stays the same.

When `Auto renew` is enabled, the system attempts to renew the order 1-2 hours before the paid period ends. If the balance is sufficient, the payment is charged automatically and the proxies continue to work.

If automatic renewal is disabled or the balance is insufficient, the order receives the `On-hold` status. To renew it manually, open the order, click ![](<../../.gitbook/assets/datacenter-renew-button.png>), and pay the new invoice.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-order-details_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-order-details_white.png" alt="Manual order renewal">
  </picture>
</figure>

{% hint style="danger" %}
An order with the `Canceled` status cannot be renewed. After the paid period ends, a monthly order remains available for renewal for three days. An order with a shorter billing period remains available for renewal for up to three hours. The order is then deleted, and neither the order nor the same IP address can be recovered.
{% endhint %}
