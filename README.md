# Whats360 Order Alerts for OpenCart

WhatsApp order alerts for OpenCart, sent from the merchant's own WhatsApp number through the Whats360 API. No Meta Cloud API account and no per-message fee.

The extension is a module: a merchant installs the package, pastes a Whats360 API token and a device ID, links a WhatsApp device by QR once, and every new order (and, if wanted, every status change) arrives as a WhatsApp message on the merchant's phone.

- Version: **1.0.1**
- Platforms: OpenCart **4.x** (`whats_order_alerts.ocmod.zip`) and OpenCart **3.0.x** (`whats_order_alerts_oc3.ocmod.zip`) — both attached to [release v1.0.1](https://github.com/whats360-api/whats360-opencart-order-alerts/releases/tag/v1.0.1)
- Languages: English (`en-gb`) and Arabic (`ar`)
- Author: Whats360 — https://whats360.live

**Icon (256×256):** https://raw.githubusercontent.com/whats360-api/whats360-opencart-order-alerts/main/assets/icon-256.png

**Marketplace listing:** placeholder — the OpenCart Marketplace page goes here once the seller account is approved. Not published yet.

## Download

| Package | File | Size | sha256 | Link |
| --- | --- | --- | --- | --- |
| OpenCart 4.x | `whats_order_alerts.ocmod.zip` | 18,065 bytes | `1b6a8645d5a64b583c76e4357c3f7457f7a5fec567384cf31ac7510fd3827c9b` | [download](https://github.com/whats360-api/whats360-opencart-order-alerts/releases/download/v1.0.1/whats_order_alerts.ocmod.zip) |
| OpenCart 3.0.x | `whats_order_alerts_oc3.ocmod.zip` | 13,594 bytes | `1ca92e3f5b7c0291764eab27e0b057046cbce5a68e733a300424c6e7ca88f703` | [download](https://github.com/whats360-api/whats360-opencart-order-alerts/releases/download/v1.0.1/whats_order_alerts_oc3.ocmod.zip) |

Both files are also the assets of [release v1.0.1](https://github.com/whats360-api/whats360-opencart-order-alerts/releases/tag/v1.0.1). The 4.x package must keep the name `whats_order_alerts.ocmod.zip`: the file name is the extension code that OpenCart 4.1 installs.

## Guide PDF / ملف الشرح

Arabic step-by-step guide, 10 pages.

- File: `docs/whats360-order-alerts-guide-ar.pdf`
- Size: 428,660 bytes
- sha256: `c263fe2dd8bd23ee329508bff4360bee0cb91abdcfadf9768d660873fe936b3d`
- Raw link: https://raw.githubusercontent.com/whats360-api/whats360-opencart-order-alerts/main/docs/whats360-order-alerts-guide-ar.pdf

## License

Proprietary, Copyright (c) 2026 Whats360. Free to download and use on your own OpenCart store. Copying, modifying, merging, publishing, distributing, sublicensing, selling or incorporating it into another product needs prior written permission. Full text: [LICENSE](LICENSE).

## Requirements

- OpenCart 4.x or 3.0.x.
- PHP with the cURL extension (both packages use cURL with TLS verification).
- A Whats360 account with an API token and a device (instance) ID.
- Outbound HTTPS from the store server to `https://whats360.live`.

## Install

**OpenCart 4.x**

1. **Extensions → Installer → Upload** `whats_order_alerts.ocmod.zip`.
2. **Extensions → Modules → Whats360 Order Alerts → Install**.
3. **Edit** it, fill the fields, save.

**OpenCart 3.0.x**

1. **Extensions → Installer → Upload** `whats_order_alerts_oc3.ocmod.zip`.
2. **Extensions → Modules → Whats360 Order Alerts → Install**.
3. **Edit** it, fill the fields, save.

Installing registers two order events. Uninstalling removes those two events; the saved settings stay in the database.

## Configure

| Field | What it is |
| --- | --- |
| Status | Enables the module. |
| Whats360 API token | Token from the Whats360 dashboard. Stored in the store's own database. |
| Device (instance) ID | The linked WhatsApp device that sends the alerts. |
| Alert number | Number that receives the alerts, digits with country code. Empty means customers only. |
| Send on new order | Alert when an order is created. |
| Send on order status change | Alert when a status history row is added. |
| Only these statuses | Limit status-change alerts to the selected statuses. Empty means all. |
| Also message the customer | Send the same message to the order's telephone number. |
| Message template | One message per order, with placeholders. |
| API base URL | Change only if Whats360 gives a different endpoint. |

Use **Test connection** to check the token and the device, and **Open QR to link device** to link the WhatsApp number once.

## Message placeholders

`{order_id}` `{store}` `{firstname}` `{lastname}` `{telephone}` `{total}` `{status}` `{products}` `{date}`

## How the alerts fire

- **New order**: after `order.addOrder` (4.x) / `order/addOrder` (3.x).
- **Status change**: after `order.addHistory` (4.x) / `order/addOrderHistory` (3.x). The first history row is skipped when new-order alerts are on, so one order is never sent twice.
- Recipients: the alert number and, if enabled, the customer's telephone. Numbers are normalised to `<digits>@s.whatsapp.net` and de-duplicated.
- A failed send is written to the store error log and never blocks the checkout.

## API calls used

```
GET {base}/instances/status?token=…&instance_id=…      (Test connection)
GET {base}/instances/qr-page?token=…&instance_id=…     (Link device)
GET {base}/send-text?token=…&instance_id=…&jid=…&msg=…  (Send)
```

Default base: `https://whats360.live/api/v1`.

## Documentation

- [Settings screen](docs/en/settings-screen.md) · [الإعدادات](docs/ar/settings-screen.md)
- [Test connection](docs/en/test-connection.md) · [اختبار الاتصال](docs/ar/test-connection.md)
- [Link the device (QR)](docs/en/link-device-qr.md) · [ربط الجهاز](docs/ar/link-device-qr.md)
- [Order alerts](docs/en/order-alerts.md) · [تنبيهات الطلبات](docs/ar/order-alerts.md)

## Repository layout

```
manifest.json            extension manifest: settings, events, endpoints, packages
docs/en, docs/ar         one page per screen and action
export/                  the two installable packages and the entity export (JSON)
assets/icon-256.png      extension icon, 256x256
docs/whats360-order-alerts-guide-ar.pdf   Arabic guide, 10 pages
```

## Support

Whats360 — https://whats360.live
