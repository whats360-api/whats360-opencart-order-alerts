# تنبيهات الطلبات

الإضافة بتبعت الرسالة من حدثين في أوبن كارت، بيتسجلوا وقت التركيب وبيتشالوا وقت إلغاء التركيب.

| الحدث | التريجر في 4.x | التريجر في 3.x |
| --- | --- | --- |
| طلب جديد | `catalog/model/checkout/order.addOrder/after` | `catalog/model/checkout/order/addOrder/after` |
| تغيير حالة | `catalog/model/checkout/order.addHistory/after` | `catalog/model/checkout/order/addOrderHistory/after` |

## طلب جديد

بيشتغل بعد إنشاء الطلب، لما **Status** و**Send on new order** مفعّلين.

## تغيير الحالة

بيشتغل بعد إضافة صف في تاريخ الطلب، لما **Status** و**Send on order status change** مفعّلين.

- لو **Only these statuses** فيه اختيار، بيتبعت للحالات دي بس.
- ولما **Send on new order** كمان مفعّل، أول صف في التاريخ بيتخطى: الصف ده شايل الحالة اللي الطلب اتّعمل بيها، فالطلب ما يتبعتش مرتين.

## مين بيستلم

1. **Alert number** لو متملي.
2. تليفون العميل من الطلب، لو **Also message the customer** مفعّل.

الأرقام بتتحوّل لـJID بتاع واتساب: أرقام بس وبعدها `@s.whatsapp.net`. وأي قيمة فيها `@` بتتستخدم زي ما هي. التكرار بيتشال، فالطلب الواحد ما بيبعتش لنفس الرقم مرتين.

## الإرسال

```
GET {api base URL}/send-text?token={token}&instance_id={instance_id}&jid={jid}&msg={message}
```

مهلة الاتصال 5 ثواني، والمهلة الكلية 15 ثانية. الطلب بيخرج من سيرفر التاجر نفسه.

## الفشل

أي إرسال فاشل بيتكتب في لوج أخطاء المتجر بالشكل ده: `Whats360 Order Alerts: order <id> to <jid> failed: <reason>`. والـcheckout ما بيتوقفش ولا بيتأخر بسبب تنبيه فاشل.

## معنى «اتبعت»

رد ناجح من الـAPI معناه إن Whats360 قبلت الطلب. مش معناه إن الرسالة وصلت أو اتقرت.
