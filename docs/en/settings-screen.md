# Settings screen

OpenCart 4.x: **Extensions → Modules → Whats360 Order Alerts → Install**, then **Edit**.
OpenCart 3.0.x: **Extensions → Modules → Whats360 Order Alerts → Install**, then **Edit** (it is listed under Modules after installation).

The screen is one page with the fields below. The intro line on the page says messages are sent from the WhatsApp device linked to the merchant's own Whats360 account, with no Meta Cloud API and no per-message fee.

## Fields

| Field | Setting key | Type | Default |
| --- | --- | --- | --- |
| Status | `module_whats_order_alerts_status` | Enabled / Disabled | Disabled |
| Whats360 API token | `module_whats_order_alerts_token` | text | empty |
| Device (instance) ID | `module_whats_order_alerts_instance_id` | text | empty |
| Alert number | `module_whats_order_alerts_admin_number` | text | empty |
| Send on new order | `module_whats_order_alerts_new_order` | Enabled / Disabled | Enabled |
| Send on order status change | `module_whats_order_alerts_status_change` | Enabled / Disabled | Enabled |
| Only these statuses | `module_whats_order_alerts_statuses` | multi-select of the store's order statuses | empty (all) |
| Also message the customer | `module_whats_order_alerts_customer_notify` | Enabled / Disabled | Disabled |
| Message template | `module_whats_order_alerts_template` | textarea | new-order template below |
| API base URL | `module_whats_order_alerts_api_url` | text | `https://whats360.live/api/v1` |

## Default message template

```
New order #{order_id} at {store}
Customer: {firstname} {lastname}
Total: {total}
Status: {status}
Items:
{products}
```

Placeholders: `{order_id}` `{store}` `{firstname}` `{lastname}` `{telephone}` `{total}` `{status}` `{products}` `{date}`.

## Validation

- While the module is enabled, the API token and the device ID are required.
- The alert number must contain digits only, 8 to 20 digits, with the country code. Leave it empty to only message customers.
- Leave **Only these statuses** empty to alert on every status change.

## Where the token lives

The token is stored as a store setting in the merchant's own database and is sent only to the Whats360 API. It is never sent anywhere else by this extension.
