# Desktop Live Catalog Preview — الدمج في main

**READY FOR OFFLINE QUALIFICATION** — أصبح `main` في مستودع المنتج عند `0a3e97d51202503fa182f844af217c2ab710b3cb` بعد دمج الموصل ثم معاينة Desktop والإيصال الآمن. تحققت حالة الفرع على GitHub في 28 نوفمبر 2026، ونجح CI على Windows وUbuntu لكل commit دمج. [main المثبّت](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/0a3e97d51202503fa182f844af217c2ab710b3cb)

| المرحلة | النطاق والـcommit المعتمد | نتيجة CI بعد الدمج |
|---|---|---|
| Native Shared Memory · 28 نوفمبر، 21:19:50 عدن | 22 ملفًا في حزمة الموصل. ضم الدمج `259772c` و`90f43c4`، وأصبح أساس المنتج `88170e3eb5ffc733c83c86651ce155ebf3187d8d`. يضيف المسار Native المحدود ويفصل `TOP (5)` عن مسار Catalog الكامل ويحافظ على TCP وPowerShell. [PR #49](https://github.com/elias-mujally/dbl-legacy-intelligence/pull/49) | **Windows PASS / Ubuntu PASS** للـSHA `88170e3` نفسه. [تشغيل CI](https://github.com/elias-mujally/dbl-legacy-intelligence/actions/runs/46175262248) |
| Desktop Live Catalog Preview · 28 نوفمبر، 23:13:43 عدن | 32 ملفًا من `45f7699` فوق `88170e3`. يضيف المعاينة في الذاكرة والإيصال الاختياري بأربعة حقول وأداة بصمة الحالة. بقي Workspace Persistence خارج النطاق. [PR #50](https://github.com/elias-mujally/dbl-legacy-intelligence/pull/50) | **Windows PASS / Ubuntu PASS** للـSHA `0a3e97d` نفسه. [تشغيل CI](https://github.com/elias-mujally/dbl-legacy-intelligence/actions/runs/46185281785) |

القابل للتأهيل Offline هو الإصدار المثبّت أعلاه. يشمل التأهيل اللاحق مرشحًا مبنيًا من هذا الـSHA واختبار المعاينة والإيصال ببيانات اصطناعية والتحقق من الحزمة وسلامة ملفات الحالة. نجاح CI يثبت فحوص الدمج لهذه الشجرة، ويبقى قبول الحزمة المقصودة مرتبطًا بأدلتها وبصماتها.

**LIVE QUALIFICATION NOT PERFORMED** لهذا الإصدار. يظل عرض خمسة أصناف حقيقية بإيصال `DISPLAYED` وتطابق بصمة 254 ملف حالة دليلاً تاريخيًا للحزمة الجانبية التي شُغّلت يوم 23 نوفمبر وفُحصت بعد الإغلاق يوم 28 نوفمبر. بقي تشفير جلسة قارئ المنتج ومصدر إيصال `FAILED` الإضافي **NOT VERIFIED** في تلك الجولة. أي تشغيل حي للإصدار المدمج يحتاج تفويضًا مستقلًا. [سجل الجولة السابقة المثبّت في الذاكرة](README.md)
