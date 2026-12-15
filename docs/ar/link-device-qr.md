# ربط جهاز الواتساب (QR)

زرار **Open QR to link device** بيرجّع صفحة الـQR التفاعلية للجهاز المضبوط، ويفتحها في تاب جديد:

```
GET {api base URL}/instances/qr-page?token={token}&instance_id={instance_id}
```

امسح الكود من الموبايل اللي شايل رقم الواتساب: **WhatsApp ← Settings ← Linked devices ← Link a device**. بعد الربط، تنبيهات الطلبات بتتبعت من الرقم ده.

الزرار محتاج التوكن ومعرّف الجهاز في الشاشة الأول، وإلا بيرد «Fill the API token and the device ID first.».

ده بيربط جهاز بحساب Whats360 بتاع التاجر نفسه. مفيش Meta Cloud API ومفيش تكلفة لكل رسالة من Whats360.
