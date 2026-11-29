# حالة التنفيذ وأدلة التأهيل

## إغلاق الموجات 1–3 — 2026-11-29 بتوقيت عدن

**Implementation Status** — دُمج المنتج عبر [PR #51](https://github.com/elias-mujally/dbl-legacy-intelligence/pull/51) عند [`28bfd803d5b15df2d1e28af5a4b341a678e8eb2d`](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/28bfd803d5b15df2d1e28af5a4b341a678e8eb2d). شملت المراجعة الأولى 28 مسارًا ثم أصبح الفرق 29 مسارًا بعد تصحيح تجهيز فحص Windows. تضمنت السلسلة `d54028c` و`91245a5` و`6941adf`. تطابقت شجرة الدمج `4f88aeee239e4a52bf16d66fe92e9307723759a4` مع شجرة المرشح بعد تحقق جميع ملفات المصدر الـ551 من Git.

**Evidence Status — محلي.** سجلت معالجة ما قبل الدمج 1,141 نجاحًا و75 تجاوزًا و0 فشل في اختبارات مساحات العمل. تعلّق 68 تجاوزًا بأدلة خاصة اختيارية، وواحد بتوصيل SQL حي، وستة بقدرات مسارات Windows. اجتازت خطوة Native المعدلة 7 فحوص وNative Preview أربعة محليًا. حزمة الشجرة المدمجة اجتازت 11 فحصًا اصطناعيًا في Electron وWorker، وحالات إيصال DISPLAYED وEMPTY وCANCELLED وFAILED. تطابقت بصمة الحالة الاصطناعية بعد الإغلاق وكشف الفحص الضابط التغيير المتعمد. تحققت بصمات 8,440 مدخلة ZIP.

**Evidence Status — GitHub Actions.** نجحت تسع مهام على رأس الطلب بعد التصحيح، منها Architecture Watch وفحوص Windows وUbuntu. نجحت مهمتا Windows وUbuntu أيضًا على commit الدمج نفسه. نفذت خطوة Windows الاختبارين الفعليين Native وNative Preview في كلتا الجولتين. سبق ذلك تعثّر مسار الاختبار المؤقت ثم انتهاء مهلة تجهيز الاعتماد الاصطناعي. ثُبت المسار العادي على قرص محلي ثم أُنتج الاعتماد بواسطة Windows PowerShell 5.1 في خطوة CI نفسها، مع بقاء فحص DPAPI وACL وقواعد الإنتاج. تأهيل حزمة Electron مسار محلي مستقل. [CI قبل الدمج](https://github.com/elias-mujally/dbl-legacy-intelligence/actions/runs/46296285040) · [CI بعد الدمج](https://github.com/elias-mujally/dbl-legacy-intelligence/actions/runs/46297034210)

**Authorization Status** — مرشح جانبي غير موقع، مؤهل Offline على المضيف ببيانات اصطناعية. لم يُنقل هذا البناء أو يُشغّل في VM. تشغيل SQL، اتصال ERP، وتوزيع المرشح تحتاج تفويضًا مستقلًا. أدلة المعاينة الحية السابقة تنتمي إلى حزمة أخرى.

تضم التبعية المجمعة تعريفات V1 التاريخية، ومنها معرّف قارئ قديم غير سري. بقيت هذه التعريفات خارج مسار المعاينة. فحص النطاق لم يجد ملف اعتماد أو قاعدة حالة ضمن الحزمة.

| أصل التأهيل في `outputs/waves-1-3-official-integration` | SHA-256 |
|---|---|
| `desktop-preview-waves-1-3-offline-final.zip` | `815c8b2e019fdea5f71c0587b939ac167f3b0c1e212f5811f9818be53a4977f8` |
| Manifest | `c80f2f0fd6836d37b62814c5a67f558837758cc91485eb094cb78dad0f1a16e1` |
| Native Preview EXE | `acdcc428dcacbfd0c605d2a62bf371e68c41e9899b809d035d26570014275eb2` |
| Native Preview EXE.config | `f7d392e55d67293ca77b32c6e7750f253dc893b8db04ecfada88d34274ef76d5` |
| `electron-final-head/QUALIFICATION.json` | `1d6749c3503ba0bbe7a9fe5bf669a7035d392e19ac2102ada4c64f6977d7e0d6` |

### نتائج المراجعة الـ18

| المعرّف | الحالة | النطاق | الدليل أو الحد المتبقي |
|---|---|---|---|
| DBL-AUD-001 | DEFERRED | رحلة Desktop الدائمة مع حفظ وتدقيق وإعادة فتح | نقطة استئناف الموجة الرابعة |
| DBL-AUD-002 | DEFERRED | تأهيل التسليم والاستعادة والتوزيع | اختبار المضيف لحزمة غير موقعة |
| DBL-AUD-003 | DEFERRED | قياس تشفير جلسة قارئ المنتج نفسها | الاتصال التشخيصي التاريخي مستقل |
| DBL-AUD-004 | FIXED | UTC ميلادي مستقل عن ثقافة PowerShell | خط أساس ar-SA واختبار PowerShell على Windows |
| DBL-AUD-005 | FIXED | إلغاء PowerShell وانتظار إغلاق الطفل | اختبار طفل اصطناعي وحالات المهلة والإلغاء |
| DBL-AUD-006 | FIXED | ملكية تبويب الصنف للمصدر واللقطة | انحدار Renderer لمسار C0 |
| DBL-AUD-007 | FIXED | هوية وصف المصادر من عقد Worker | انحدار Renderer للأسماء والسياق |
| DBL-AUD-008 | FIXED | ترتيب UTF-8 وSQLite BINARY وبصمة القراءة | انحدار Unicode وترتيب SQLite |
| DBL-AUD-009 | FIXED | تثبيت رأس قارئ اللقطة وعزل مرجع المصدر | انحدار القارئ على SQLite معزولة |
| DBL-AUD-010 | FIXED | بناء وفحص Native وNative Preview | Windows CI قبل الدمج وبعده، مع تأهيل Electron محلي مستقل |
| DBL-AUD-011 | FIXED | ربط حالة وأدلة تأهيل الحزم بإصداراتها | بصمات الحزمتين ونطاق كل اختبار |
| DBL-AUD-012 | FIXED | استكمال تسلسل CA وleaf والثقة والربط وNative | إحالات الأدلة المؤرخة من ADR |
| DBL-AUD-013 | FIXED | تحديد نطاق Stage C وS1–S5 | حدود الإثبات الاصطناعي في سجل Stage C |
| DBL-AUD-014 | FIXED | مرجع حالة واحد وفصل التنفيذ والإثبات والتفويض | اتساق الحالة والاستئناف والقرار والتاريخ |
| DBL-AUD-015 | DEFERRED | سياسة إعادة تسجيل مصدر أو مساعد | يلزم قرار مستقل |
| DBL-AUD-016 | DEFERRED | مصدر إيصال FAILED التاريخي الإضافي | الدليل المتاح لا يحدد العملية |
| DBL-AUD-017 | NOT_A_DEFECT | قيود الملفين في مسار V1 | بقي عقد صلاحيات قاعدة البيانات كما كان |
| DBL-AUD-018 | FIXED | بناء Preview من مساحة نظيفة وربط المدخلات والمخرجات | اختبارات المخرجات القديمة وأصول Renderer والقفل ثم تحقق الحزمة |

يحفظ `outputs/unified-remediation-20261129/FINDINGS_RESOLUTION_MATRIX.json` تفاصيل المرحلة المحلية. تتضمن أدلة الدمج النهائية `qualified-final-tree.json` و`product-ci-before.json` و`product-ci-after.json` و`final-head-archive.json`. القيود المؤرخة أدناه تصف جولاتها الأصلية.

## حزمة Desktop المدمجة على المضيف — 2026-11-28 بتوقيت عدن

**Implementation Status** — دمج PR #49 وPR #50. أساس الحزمة هو [`0a3e97d51202503fa182f844af217c2ab710b3cb`](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/0a3e97d51202503fa182f844af217c2ab710b3cb). [CI على Windows وUbuntu](https://github.com/elias-mujally/dbl-legacy-intelligence/actions/runs/46185281785) · [سجل الدمج](../desktop-live-catalog-preview-20261128/MAIN_INTEGRATION_20261128.md).

**Evidence Status** — PASS على Windows 11 المضيف. شغلت الحزمة المجمعة Electron وWorker عبر المسار الفعلي مع نقل اصطناعي. نجحت 11 حالة شملت خمسة أصناف وإيصال العرض، والإلغاء والفراغ وفشل الهوية. تطابقت بصمة ثلاثة ملفات حالة اصطناعية، وكشف التحقق تعديل الملف الضابط. تطابقت 8,438 مدخلة في ZIP. تأهيل هذه الحزمة على الضيف والتأهيل الحي لم يُنفّذا. تحفظ [جولة المختبر السابقة](../desktop-live-catalog-preview-20261128/README.md) أدلتها مستقلة، ومنها فجوة قياس تشفير جلسة المنتج.

**Authorization Status** — اقتصر التفويض لهذه الحزمة على التأهيل Offline على المضيف. يتطلب النقل إلى الضيف والتشغيل الحي والتوزيع موافقات مستقلة.

| الأصل المحلي من جذر مساحة المراجعة | SHA-256 |
|---|---|
| `outputs/desktop-preview-main-offline-0a3e97d/desktop-live-catalog-preview-main-0a3e97d.zip` | `3938d0f01275ab4cc04a80368b51ddd940f06105cad416925a3fc5b8006144c3` |
| Manifest | `3384c7502761a860177cf6d09cff3dc9be4d9a05e4fa7e05cb22f9df8cd773a6` |
| Native Preview EXE | `51c22bd5c23452de32803836a5810a030a27b55526186644c89dc391c69491c2` |
| `packaged-electron-offline/QUALIFICATION.json` داخل مجلد التأهيل | `abebdb05864dfa1e44342ee8b839e52475a8e7c388e6312e2aae906fae736004` |

التفصيل المحلي في `outputs/desktop-preview-main-offline-0a3e97d/REPORT_AR.md` وفهرس `EVIDENCE_SHA256.json`. البصمة المجمعة لملفات الحالة قبل الاختبار وبعده `5a2bca038fe23f5de1d4d508b2def47b6f64fabc46ce718809f8ff462904447f`.

## انتقال التنفيذ بعد سجل ADR بتاريخ 16 نوفمبر

| المرحلة | الدليل المحفوظ وحدوده |
|---|---|
| قبول CA في 16 نوفمبر | [قبول CA وحفظ الحالة في المرحلة الأولى](../self-contained-lab/PKI_PHASE1_20261116.md). يصف الحالة حينذاك. |
| إصدار leaf في 16 نوفمبر | `review/sql-leaf-execution-20261116/7f313498062e4262bbb4a7c3a3fe72bb/08-issued-host-result.json`، SHA-256 `85c14bacd7d9b792ebb0be54505de6d1f68b4387861d42f1bd2a89bddc8da1f9`. تحقق التوقيع والسلسلة قبل تثبيت Root. |
| ثقة Root وربط SQL وتحميل الشهادة في 21 نوفمبر | `review/sql-tls-trust-binding-execution-20261121/ed7fa3aa7e7a454080ba0a0027830827/11-independent-final-verification.json`، SHA-256 `e67b3fa43f11453a80e7e9250efc52ede6d515c429d131e9b8bc9679212e0bb8`. دليل التحميل مستقل عن نجاح اتصال قارئ. |
| قارئ LPC تشخيصي في 21 نوفمبر | `review/guest-reader-strict-tls-20261121/a9e9673fbd6e4f4da8a435537bf22789/07-reader-test-result.json`، SHA-256 `6710cbb6bde6c67833acca7bd6cca456bb873895653314c1b5f060d21052f0ac`. يعود `encrypt_option=TRUE` لتلك الجلسة، دون قراءة صفوف أعمال. |
| Native Helper ثم العرض | [اقتناء v5 في 22 نوفمبر](../native-catalog-acquisition-20261122/README.md) · [عرض 23 نوفمبر والفحص اللاحق](../desktop-live-catalog-preview-20261128/README.md) · [دمج المنتج في 28 نوفمبر](../desktop-live-catalog-preview-20261128/MAIN_INTEGRATION_20261128.md). تبقى أدلة الحزم التجريبية منفصلة عن `main`. |

تعيد هذه الإحالات ترتيب حالة التنفيذ فقط. يبقى [ADR-001](../../DECISIONS/ADR-001-SQL-SERVER-DUAL-TRANSPORT.md) مرجع قرار النقل، مع TCP وShared Memory والاختيار الصريح والتحقق من الثقة دون fallback. لا تمنح الإيصالات تفويضًا بتكرار تلك العمليات.
