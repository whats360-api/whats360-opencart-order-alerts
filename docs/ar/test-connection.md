# اختبار الاتصال

زرار **Test connection** في شاشة الإعدادات بيتأكد من التوكن والجهاز على API بتاعة Whats360 قبل ما التاجر يعتمد على التنبيهات.

## الطلب اللي بيتبعت

```
GET {api base URL}/instances/status?token={token}&instance_id={instance_id}
```

مهلة الاتصال 10 ثواني، والمهلة الكلية 20 ثانية، والتحقق من شهادة TLS مفعّل.

## الردود

| الحالة | الرسالة |
| --- | --- |
| HTTP 200 والـAPI مش راجعة `success: false` | Connection OK: the token and device answered. ورد الـAPI الخام بيظهر تحت الرسالة. |
| HTTP 401 | التوكن مرفوض (401). راجعه في لوحة Whats360. |
| أي 4xx/5xx تانية | `Whats360 answered HTTP <code>: <error>` |
| `success: false` جوه رد 200 | نص الخطأ اللي راجع من الـAPI |
| فشل شبكة | `Could not reach Whats360: <curl error>` |
| التوكن أو معرّف الجهاز فاضي | Fill the API token and the device ID first. |

نجاح الاختبار معناه إن البيانات بترد، مش معناه إن التسليم على واتساب شغال. اعمل طلب حقيقي عشان تتأكد من الأول للآخر.
