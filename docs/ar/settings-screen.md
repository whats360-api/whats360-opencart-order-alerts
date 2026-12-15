# شاشة الإعدادات

أوبن كارت 4.x: **Extensions ← Modules ← Whats360 Order Alerts ← Install**، وبعدها **Edit**.
أوبن كارت 3.0.x: نفس المسار، والإضافة بتظهر تحت Modules بعد التركيب.

الشاشة صفحة واحدة فيها الحقول اللي تحت، وفوقها سطر بيقول إن الرسايل بتتبعت من جهاز الواتساب المربوط بحساب Whats360 بتاع التاجر نفسه، من غير Meta Cloud API ومن غير تكلفة لكل رسالة.

## الحقول

| الحقل | مفتاح الإعداد | النوع | الافتراضي |
| --- | --- | --- | --- |
| Status | `module_whats_order_alerts_status` | Enabled / Disabled | Disabled |
| Whats360 API token | `module_whats_order_alerts_token` | نص | فاضي |
| Device (instance) ID | `module_whats_order_alerts_instance_id` | نص | فاضي |
| Alert number | `module_whats_order_alerts_admin_number` | نص | فاضي |
| Send on new order | `module_whats_order_alerts_new_order` | Enabled / Disabled | Enabled |
| Send on order status change | `module_whats_order_alerts_status_change` | Enabled / Disabled | Enabled |
| Only these statuses | `module_whats_order_alerts_statuses` | اختيار متعدد من حالات الطلب في المتجر | فاضي (الكل) |
| Also message the customer | `module_whats_order_alerts_customer_notify` | Enabled / Disabled | Disabled |
| Message template | `module_whats_order_alerts_template` | نص متعدد السطور | قالب الطلب الجديد اللي تحت |
| API base URL | `module_whats_order_alerts_api_url` | نص | `https://whats360.live/api/v1` |

## القالب الافتراضي

```
New order #{order_id} at {store}
Customer: {firstname} {lastname}
Total: {total}
Status: {status}
Items:
{products}
```

المتغيرات: `{order_id}` `{store}` `{firstname}` `{lastname}` `{telephone}` `{total}` `{status}` `{products}` `{date}`.

## التحقق

- طول ما الإضافة مفعّلة، التوكن ومعرّف الجهاز مطلوبين.
- رقم التنبيهات أرقام بس، من 8 لـ20 رقم، ومعاه كود الدولة. تسيبه فاضي معناه إن التنبيهات للعميل بس.
- تسيب **Only these statuses** فاضي معناه تنبيه على أي تغيير حالة.

## التوكن بيتخزن فين

التوكن بيتخزن كإعداد في قاعدة بيانات المتجر عند التاجر نفسه، وبيتبعت لـAPI بتاعة Whats360 بس. الإضافة مش بتبعتّه لأي جهة تانية.
