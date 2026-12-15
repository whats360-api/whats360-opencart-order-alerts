# Order alerts

Two OpenCart events send the message, both registered when the module is installed and removed when it is uninstalled.

| Event | OpenCart 4.x trigger | OpenCart 3.x trigger |
| --- | --- | --- |
| New order | `catalog/model/checkout/order.addOrder/after` | `catalog/model/checkout/order/addOrder/after` |
| Status change | `catalog/model/checkout/order.addHistory/after` | `catalog/model/checkout/order/addOrderHistory/after` |

## New order

Fires after the order is created, when **Status** and **Send on new order** are enabled.

## Status change

Fires after a history row is added, when **Status** and **Send on order status change** are enabled.

- If **Only these statuses** is filled, only those status IDs are sent.
- When **Send on new order** is also on, the first history row is skipped: that row carries the status the order was created with, so the merchant does not get the same order twice.

## Who receives it

1. The **Alert number**, if filled.
2. The customer's telephone from the order, if **Also message the customer** is enabled.

Numbers are normalised to a WhatsApp JID: digits only plus `@s.whatsapp.net`. A value that already contains `@` is used as given. Duplicates are dropped, so one order never messages the same number twice.

## Sending

```
GET {api base URL}/send-text?token={token}&instance_id={instance_id}&jid={jid}&msg={message}
```

Connect timeout 5 seconds, total timeout 15 seconds. The request runs from the merchant's own server.

## Failures

A failed send is written to the store error log as `Whats360 Order Alerts: order <id> to <jid> failed: <reason>`. The checkout is never blocked or delayed by a failed alert.

## What a sent alert proves

A successful API answer means Whats360 accepted the request. It does not prove the message was delivered or read.
