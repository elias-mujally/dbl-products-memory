# DBL Portfolio Handoff

هذا الملف هو نقطة الدخول العامة لأي مساعد AI أو عضو فريق يعمل عبر أكثر من منتج داخل DBL.

## كيف تستخدم الذاكرة

1. ابدأ من `README.md` في جذر المستودع.
2. اختر المنتج المطلوب من `products/`.
3. اقرأ `README.md` ثم `AI_HANDOFF.md` داخل مجلد المنتج.
4. لا تستخدم ملفات منتج آخر لتخمين حالة المنتج الذي تعمل عليه.
5. عند الحاجة إلى حالة تنفيذ فعلية، تحقق من مستودع الكود الخاص بذلك المنتج.

## المنتجات الحالية

### DBL Employee AI

المجلد: `products/employee-ai/`

الحالة: منتج قائم له مستودع كود مستقل وتاريخ تنفيذ فعلي.

### Legacy Intelligence

المجلد: `products/legacy-intelligence/`

الحالة: منتج قيد التطوير له مستودع كود مستقل elias-mujally/dbl-legacy-intelligence. أحدث تحديث V1 الهندسي نُشر في [PR الذاكرة8](https://github.com/elias-mujally/dbl-products-memory/pull/8) للمراجعة ولم يُدمج؛ راجع [نقطة الدخول](products/legacy-intelligence/engineering/v1/README.md) وحالة الكود قبل اعتماد أي ادعاء تنفيذ.

### DBL Square Manager

 المجلد: [`products/dbl-square-manager/`](products/dbl-square-manager/)

الحالة: مبادرة قيد التطوير؛ التنفيذ خاص، والرؤية النهائية غير محسومة.

### DBL Flow (`DBL Flow Sales v0.2.0`)

المجلد: [`products/dbl-flow/`](products/dbl-flow/)

الحالة: منتج مستقل قائم في [`elias-mujally/DBL-Flow`](https://github.com/elias-mujally/DBL-Flow) (`main` عند `9fdb90f1b21e4e043dfae2ece98bf48b870e0096` بعد دمج PR #6 `CR-06`) بنسخة `v0.2.0` Native Edition؛ مرشح إصدار تجاري معتمد للتدقيق المستقل `CR-07` من Codex، وبانتظار القبول الحي للقنوات والترخيص النهائي قبل `v1.0.0`.

## قاعدة مهمة

هذا المستودع هو **ذاكرة Portfolio للمنتجات** وليس مستودع كود ولا مصدر حقيقة وحيد لحالة الإنتاج.
