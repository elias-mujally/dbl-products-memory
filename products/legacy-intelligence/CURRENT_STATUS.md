# Legacy Intelligence — Current Status

**26 ديسمبر 2026 · Wave 5B.4** — [تجربة M004 وهويتها](engineering/m004-20261226/README.md) جاهزة للمراجعة المحلية على 0.2.0.16. تعذّر بدء الفحوص البعيدة لطلب المنتج 57 بسبب الفوترة. يبقى M003 آخر أساس مدمج للمنتج. قبول الخدمة الذاتية المستقل مفتوح.

### السجل السابق حتى 20 ديسمبر 2026

**20 ديسمبر 2026 · Wave 5B.3** — دُمج [تأهيل M003](engineering/m003-20261220/README.md) في المنتج عند `f9d7082`. المرشح الداخلي 0.2.0.15 جاهز لتسليم الاختبار بعد تهيئة QA. تأجل اختبار الخدمة الذاتية لعدم توفر مختبِر مستقل. لا إطلاق تجاري.

### السجل السابق حتى 19 ديسمبر 2026

**[إغلاق جولة 5B.2 · 19 ديسمبر 2026](engineering/m002-20261218/WAVE5B2_CLOSURE_20261219.md)** — انتهت الجولة بنجاح وظيفي بمساعدة. إعداد الاتصال المستقل غير مجتاز. اعتمد المالك الإغلاق الهندسي المشروط وأبقى الاستثناءات الموثقة مفتوحة.

### سياق سابق للإغلاق

## 19 ديسمبر 2026 · قرار المالك للمختبر المحلي

[القرار والإثبات](engineering/m002-20261218/LAB_SECURITY_20261219.md). MEM-003 مقبولة المخاطر ضمن الجولة المحدودة وحدها، والأثر التاريخي غير محسوم. MEM-004 أُبطل السر على الخادم وتحقق البديل في المرجع المحمي. يلزم تقييم استخدام العميل بصورة مستقلة. بدأ رصد 5B.2 المحلي بتفويض المالك. لا قبول نهائي ولا إطلاق تجاري. توقف عند أي كتابة غير مفسرة.

### السجل السابق قبل التفويض والتدوير

## M002 · 18 ديسمبر 2026

**NO-GO** لاستئناف 5B.2. [دليل M002 وحدوده](engineering/m002-20261218/README.md) يميز اختبار المحرك عن قبول العميل. مصدر التطوير عند `67a558e55724e6c28f508370b009ded8efd70ba2`، والمرشح التاريخي 0.2.0.14 باقٍ دون التغيير الجديد. ما يلي سجل سابق.

## 18 ديسمبر 2026 · DBL-LI-M001

**Wave 5B.2 معلّقة.** أكّد المالك أن تدوير اعتماد المختبر لم يُنفّذ. لا يُستخدم الاعتماد المكشوف لأي غرض. يلزم إغلاق [MEM-003 وMEM-004](OPEN_ISSUES.md) قبل طلب إذن جديد لتجربة العميل.

[نتائج المصالحة](engineering/m001-20261218/README.md) تفصل مصدر التطوير الحالي عن المرشح المجمّد 0.2.0.14. القبول الاصطناعي يخص الحزمة المؤهلة فقط. [التسليم](AI_HANDOFF.md) يحدد العمل المتاح الآن.

---

> **HISTORICAL** · تُقرأ الأقسام التالية في تاريخها وحدودها. تعليمات الاستئناف القديمة لا تمنح إذن تشغيل.

## 18 ديسمبر 2026 — اعتماد إغلاق PCMR-002

اعتمد المالك [نتائج الحفظ والاستعادة وحدود التغطية](engineering/pcmr-002-20261218/README.md) للمرشح 0.2.0.14. اجتازت نسخة USB والنسخة المنزّلة من Google Drive اختبارات الاستعادة كلٌّ ضمن نطاقها. لا يشمل الاعتماد قبول رحلة العميل. تبقى بوابتا السلامة MEM-003 وMEM-004 مفتوحتين بأولوية P0، والاستئناف الحي معلّق. لم تبدأ PCMR-003.

## Wave 5B.2 — آخر تقدم موثّق في 15 ديسمبر 2026

أبلغ العميل بنجاح اختبار الاتصال في معالج المصدر داخل مختبر المتكامل بلس. أثبت [الرصد المستقل](engineering/wave5b2-20261208/README.md) تشفير ثلاثة اتصالات لقارئ المنتج عبر Shared Memory. تسجيل المصدر والاقتناء والحفظ في هذه الرحلة ما زالت غير مؤكدة. بقي أثر إشارة `INSERT` على ERP غير محسوم. لا يوجد قبول نهائي أو تفويض ببدء 5C.

## Wave 5B.1 — المرشح الداخلي المجمد

**WAVE 5B.1 FULLY QUALIFIED — READY FOR OWNER REVIEW AND LIVE CUSTOMER JOURNEY ACCEPTANCE.** اكتمل تأهيل 0.2.0.14 في QA المعزولة على Windows Server 2019 Desktop Experience وSQL Server 2014 Express SP3 (12.0.6024.0)، مع SQL فعلية وبيانات اصطناعية. أثبت Desktop المثبّت التسجيل وعرض خمسة أصناف والاقتناء الكامل لـ10,000 صنف والقبول في SQLite والتدقيق وإعادة الفتح مع توقف SQL. طابق رصد SQL المستقل تشفير جلسات الاقتناء الكامل عبر Shared Memory مع معرّفات اللقطات. نجح تدوير الاعتماد ورفض القديم، وتسجيل مصدر B وتعطيله مع بقاء تاريخه وتطابق حالة A. ثبتت استعادة الترقية والإزالة، ورفضت طبقة Native المثبّتة حالات SQL والأمان العشر وفق نطاقها. آخر فحص للإغلاق أثبت SQL ‏Stopped.

| أثر المرشح 0.2.0.14 | SHA-256 |
| --- | --- |
| مثبّت Windows x64 غير الموقّع | 2f21f016ffc8b4e422ea6e32a81c1b07484a35e7527728abe6d589661a4a7ecd |
| Payload ZIP | 9b9577c1606f4d2c326af68554c5493fe6bb08378edc8c8293d4f2aef0c808b3 |
| Manifest | 8911b33d4e65599f90087333f330978a0fd2d0821eff2e4b311ee223f9951b18 |
| ختم بيان المصدر المعياري (585 ملفًا) | 6b0880fdc4837926461715c7cc84f4e75a25b1bae826123f0466a85a85211a1c |

المرشح مبني من العمل التطويري المحلي فوق الأساس المدمج de82b403، ونتائج التحقق تخص الشجرة المجمدة وحزمة التقييم. بقي إصدار TLS ومجموعة التعمية غير مقيسين، وارتباط معرّف معاينة الواجهة بجلسة SQL مستندًا إلى الوقت. يتطلب التأهيل على ERP العميل وإصدارات Windows/SQL الأخرى دليلًا مستقلاً. بدأت 5B.2 بتفويض المالك للمرشح ورحلة العميل، وتبقى 5C للتوقيع والتوزيع وحماية الحالة والاستعادة. [سجل Wave 5B.1](engineering/wave5b1-20261203/README.md) · [القبول والقيود](engineering/wave5b1-20261203/OPERATIONS_AND_HANDOFF.md) · [البصمات والإيصالات](engineering/wave5b1-20261203/EVIDENCE_INDEX.json)

## Wave 5B — خط الأساس التاريخي في 2 ديسمبر 2026

قدّم 0.2.0.5 مثبّت Windows x64 داخليًا ومعالج إعداد المصادر والتشخيص. ثبت تشغيل المكونات بلا مصدر ودورة تثبيت جانبية تحت حساب عادي. ظل تأهيل Windows النظيفة وSQL الاصطناعية الفعلية مفتوحًا حينها وأُغلق لاحقًا للمرشح 0.2.0.14. [سجل 5B](engineering/wave5b-20261202/README.md) · [تطور الإصدارات](engineering/wave5b1-20261203/RELEASE_EVOLUTION.md)

## الموجة 5A — الحالة المعتمدة 2026-11-30

دُمجت الموجة 5A في [PR #53](https://github.com/elias-mujally/dbl-legacy-intelligence/pull/53) وأصبح أساس المنتج [de82b403d95ff94b83fbae8b1c44bda8813e5979](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/de82b403d95ff94b83fbae8b1c44bda8813e5979). نجح CI على Windows وUbuntu قبل الدمج وبعده. طابقت ملفات التشغيل مصدر الحزمة الجانبية المؤهلة حيًا. اقتصر اختلاف شجرة الدمج على ملفّي اختبار اصطناعي خارج الأرشيف.

ثبتت رحلة المعاينة والاقتناء والقبول والتحديث وإعادة فتح الرأس ضمن مصدر المختبر المأذون، وثبت التشفير في جلسات القارئ التابعة للتطبيق. تخص هذه النتيجة حزمة 5A ومصدرها المأذون. تتناول الأقسام التالية نتائج المراحل في تواريخها. [سجل التأهيل والدمج](engineering/wave5a-20261130/README.md)

## الموجة الرابعة — الحالة المعتمدة 2026-11-30

دُمجت الموجة الرابعة في [PR #52](https://github.com/elias-mujally/dbl-legacy-intelligence/pull/52) وأصبح أساس المنتج [`271735e760206d716a6b24f8b5bce8bb7f426732`](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/271735e760206d716a6b24f8b5bce8bb7f426732). نجح CI على Windows وUbuntu قبل الدمج وبعده. تأهل المرشح الجانبي Offline ببيانات اصطناعية وطابقت شجرته الشجرة المدمجة بعد تسوية نهايات الأسطر في Git. [سجل التثبيت والدمج](engineering/direct-catalog-wave4-20261130/STABILIZATION.md)

يشمل النطاق دليل الأصناف والقبول والحفظ وإعادة الفتح والتحديث والمقارنة واستمرارية التسجيل. أُدمج تنفيذ DBL-AUD-001 وDBL-AUD-015 وثبت Offline. يبقى الإثبات الحي مفتوحًا ويتطلب تفويضًا مستقلاً. [عقد Desktop Direct Catalog](engineering/direct-catalog-wave4-20261130/README.md)

## الأساس التاريخي — 2026-11-29

| القدرة | Implementation Status | Evidence Status | Authorization Status |
|---|---|---|---|
| Native Shared Memory وDesktop Preview | مدمجان بعد الموجات 1–3 في [`28bfd803d5b15df2d1e28af5a4b341a678e8eb2d`](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/28bfd803d5b15df2d1e28af5a4b341a678e8eb2d) | CI ناجح على Windows وUbuntu قبل الدمج وبعده. تأهيل Offline اصطناعي على المضيف للحزمة المطابقة. اختبار الضيف والحي لهذا البناء معلقان. | الموجة الرابعة هي نقطة الاستئناف، وتحتاج موافقة تنفيذ منفصلة. |
| هدف الإصدار التجاري الأول | Desktop مباشر إلى Motakamel Plus مع حفظ محلي. المعاينة الجزئية الحالية في RAM، ورحلة الحفظ وإعادة الفتح من Desktop مؤجلة. | عرض مختبري سابق لحزمة مختلفة، مع بقاء قياس جلسة المنتج غير متحقق. | اعتمد المالك الاتجاه والموجات 1–3. لا تفويض لتشغيل SQL أو VM أو تنفيذ رحلة الحفظ. |
| الاستيراد الملفي وStage C | الاستيراد الملفي قدرة إضافية مدمجة. S1–S5 مدمجة ضمن عقد قبول اصطناعي. | سجل V1 للملفات يثبت نطاقه المحدود. قبول مصدر ERP حقيقي عبر Stage C غير مؤهل. | أي قبول تشغيلي أو اعتماد مصدر يحتاج تفويضًا مستقلًا. |

[الأدلة المؤرخة والبصمات](engineering/post-audit-20261129/EXECUTION_EVIDENCE.md) · [Stage C](engineering/stage-c-admission/README.md). الأقسام التالية تحفظ نتائج مراحلها التاريخية.

## الحالة المرجعية للمنتج المدمج — 2026-11-28

**VERIFIED:** دمج PR #49 وPR #50، ونجاح CI بعد كل دمج على Windows وUbuntu. أصبح `main` عند `0a3e97d` **جاهزًا للتأهيل Offline**. **LIVE QUALIFICATION NOT PERFORMED** لهذا الإصدار. [سجل الدمج ونتائج CI](engineering/desktop-live-catalog-preview-20261128/MAIN_INTEGRATION_20261128.md)

## دليل الحزمة الجانبية السابقة — 2026-11-28

**VERIFIED:** عرض Desktop Live Catalog Preview خمسة أصناف حقيقية عبر الحزمة الجانبية المحدودة بـ`TOP (5)` في 23 نوفمبر، وثبته إيصال `DISPLAYED`. في الفحص القرائي يوم 28 نوفمبر، انتهت عمليات النسخة الجانبية، وكانت SQL في حالة `Stopped`، وتطابقت البصمة المجمعة لـ254 ملف حالة. [سجل العرض والفحص والأدلة](engineering/desktop-live-catalog-preview-20261128/README.md)

**NOT VERIFIED:** التشفير بقياس مستقل لجلسة قارئ المنتج، ومصدر إيصال `FAILED` الإضافي. يقتصر الإنجاز على المعاينة الجانبية الجزئية داخل المختبر. تأهيل Catalog كاملة وتدفق Workspace المحفوظ والقبول الإنتاجي مراحل مستقلة.

## الحالة التاريخية — 2026-11-22

**VERIFIED — تنفيذ محفوظ:** أول Native Catalog محدود داخل VM: TOP(5) → خمسة منتجات Canonical في RAM، دون Workspace/SQLite/Audit persistence أو head؛ SQL عادت Stopped عند آخر قياس 07:38:13 عدن. [التسلسل والضمانات والبصمات وحدود الإثبات](engineering/native-catalog-acquisition-20261122/README.md) هي المرجع الوحيد للتفصيل.

**FAILED تاريخيًا:** v3 توقفت قبل استدعاء المنتج بسبب JSON datetime، وv4 الحية فشلت برمز هوية عام. سببها الحي المحدد وصفوفها وrollback فيها تبقى **NOT VERIFIED**؛ عيب Int16/Int32 أُعيد إنتاجه وتصحيحه Offline ثم نجحت v5. لم تُحذف تلك الإخفاقات أو يعاد تصنيفها.

**NOT VERIFIED / التالي المقترح:** Desktop Live Catalog Preview غير منفذ؛ لا Catalog كاملة أو قبول إنتاجي أو تدفق Workspace داخل VM من هذه التجربة. تنفيذ الحزمة تطوير محلي غير مدمج في main. لم تُشغّل SQL أو VM أو اختبارات المنتج في مهمة تحديث هذه الذاكرة؛ حالة 16 نوفمبر أدناه مرجع تاريخي، لا حالة تشغيلية حالية.

## الحالة المرجعية — 2026-11-16

هذه الحالة مبنية على الكود والسجل والإيصالات المحفوظة؛ **لم تُشغّل اختبارات المنتج أو SQL أو VM في جولة التوثيق**. آخر قياس تشغيلي للضيف هنا 13:49:48UTC، وقبول CA13:49:49UTC/16:49:49 عدن. [التسلسل](PROGRESS_HISTORY.md) · [تعريف التصنيفات وفهرس الأدلة والتعارضات](engineering/memory-consolidation-20261116/README.md) · [PKI المفصل](engineering/self-contained-lab/PKI_PHASE1_20261116.md).

| المسار | الحالة وحد الإثبات |
|---|---|
| الرؤية | **DOCUMENTED:** Local-first intelligence بجانب ERP، مفيد دون AI/إنترنت؛ read-only أولًا. Read→Understand→Explain ثم طبقات مستقبلية، وليست أفعالًا منفذة. [VISION](VISION.md) محفوظة دون تغيير. |
| main المنتج | **VERIFIED، كود:** `2f24efa…`/PR48؛ Workspace عربي و Main/Preload/عامل Node و ContractC0، no-source افتراضي و Catalog fixture في RAM. لا workflow ERP/import/persistence متصل في **هذه الشريحة المدمجة**؛ لا تنسب إليها التطوير المحلي اللاحق. |
| المحرك المشترك | **VERIFIED، كود وتاريخ اختبارات:** Canonical مغلق الحقول، ImportOrchestrator، SQLite snapshots، Audit، SnapshotReader و Query/Insights و ApplicationService؛ exact decimals/currency وقراءات pinned. وجود واجهة لا يعني اكتمال كل خدماتها. |
| اقتناءات تاريخية | **DOCUMENTED، نتائج محفوظة:** AlMuhaseb1 صادرات 5 مجالات قابلة للتكرار مع gaps لسطور البيع/المرتجع؛ Motakamel frozen ItemA عبر SQL في 13 أكتوبر؛ رصيد 37 وحدث وارد+37 حقيقتان مختلفتان؛ V1 manual-file acquisitions/refresh/history. لا مخزون حالي أو ترحيل مالي عام أو بيانات عميل إنتاجية مؤهلة. |
| Host TCP READ_WRITE | **VERIFIED، إيصالات محلية E05/E06:**15 نوفمبر، قارئ محدود لعمودي Catalog، 3 التقاطات accepted لصنف مختبري واحد، حفظ/تدقيق/عرض/refresh وإعادة فتح دون السر. لا source business writes، ولا توسيع لمخزون أو sales؛ هذا تطوير محلي غير مدموج ولا نجاح داخل VM. |
| Shared Memory/C# | **DECIDED + VERIFIED، تطوير محلي:** Dual-transport ADR مقبول؛ PS helper و C#net48 candidate يتشاركان pipeline، مصدر/صلاحيات قبل وبعد، DPAPI، pins و nonce. **UNVERIFIED:** تشغيل C#ERP candidate و SQL/TLS/acquisition داخل VM؛ لا إزالة PS أو TCP ولا استبدال التثبيت القديم. |
| اتصال SQL داخل V1 | **VERIFIED، فشل سابق E10/E11:** Open صارم عبر LPC فشل 0x80090325 قبل queries؛ لا تثبت منه مصادقة Reader أو قاعدة جلسة ERP. لم يُختبر اتصال ناجح بعد معالجة الثقة. |
| PKI داخل V1 | **VERIFIED، E25–E29:** CA بديلة واحدة accepted في 16 نوفمبر؛ RSA3072/SHA256/CSP24/KeySpec2، KU حرجة و UTC مطابقة، مفتاح جديد NonExportable و Admin-only، association/selfsig=true. القديمة محفوظة؛ LM\My=2، RootLM/CU=15 لكل منهما unchanged. |
| حالة SQL/VM المحفوظة | **VERIFIED:** YSEDU Stopped، binding فارغ، ForceEncryption0، SM1/TCP0/NP0؛ لا leaf/Root/binding/start/TLS بعد قبول CA. checkpoint قبلالشهادتين unchanged. لا إعادة فحص للبيئة في التوثيق. |
| الإنتاج والتوزيع | **UNVERIFIED:** ERP داخل VM end-to-end، current inventory/outbound/generalized posting، helper signing/distribution، نشر Workspace جانبي مؤهل، clean supported Windows/A16/accessibility/pilot. main أو نجاح CA أو fixtures لا يغلق هذه البوابات. |

### اختبارات وقيود لا تختزل إلى «كل شيء أخضر»

**VERIFIED، إيصالات مختلفة النطاق:** سجل التشغيل على المضيف يصرح بأن full parallel verify فشل 19 اختبار تخزين بمهلة 5 ثوان؛ نجحت إعادة اختبارات storage بالتشغيل المتسلسل: 394 PASS / 2 SKIP / 0 FAIL دون تغيير المهلة، والملخص التجميعي latest-by-suite1008pass/75skip ليس إعادة نجاح للأمر الموازي. سجلات مرحلة parity:269pass/29skip للموصل، 178/178Desktop، 94/94C#fake sessions؛ الـ skips والـ fakes ليست SQL حية. CA v2 قبول تنفيذي حقيقي مستقل. [E05/E07/E09/قسم التعارضات](engineering/memory-consolidation-20261116/README.md).

### حدود الخطوة التالية

**PLANNED:** مراجعة المالك للأدلة، ثم موافقات منفصلة للمرحلة المطلوبة من leaf90/الثقة/SQL binding-start/TLS، وتأهيل المصدر والقارئ، ثم نشر جانبي واكتساب/حفظ/إعادة فتح/refresh. لا تفويض متبقٍ للتنفيذ في هذه الوثيقة. راجع[ROADMAP](ROADMAP.md). الفقرات أدناه **historical / superseded as current navigation**؛ تبقى نتائجها المحددة صحيحة ضمن زمنها ومصدرها، ولا تُمحى حالات STOP.

## الحالة الحالية المزامنة — 2026-10-15

**CONTROLLED OUTBOUND EXPERIMENT 001 — PLAN ONLY = PARTIAL / MISSING PREREQUISITES.** [الخطة ومصفوفة التأهيل](CONTROLLED_OUTBOUND_EXPERIMENT_001_PLAN.md) و[بوابة الموافقة](CONTROLLED_OUTBOUND_EXPERIMENT_001_APPROVAL_GATE.md): اقتُرحت تجربة صرف داخلي واحدة5 UA/ItemA/B1/W1/package1، لكن التنفيذ محجوب قبل Add/Save. راجعت الخطة أصل S2 وكود PR17 و11 بصمة؛ أعادت إثبات Save1 وربط السطر/+37 دون اتصال أو import. النواقص: طريقة أدلة قبل/بعد على المصدر القابل للكتابة، stock حالي، العائلة/الحالات والحساب المقابل، وتسمية المشغل. المشغل البشري المسمى من المالك وحده ينفذ Save لاحقًا بعد موافقة إعداد منفصلة ثم تنفيذ/تأكيد فعلي؛ لا grants/admin/account creation أو report side effects بالتخمين.37 تاريخية وليست رصيد اليوم، ولا32 كشرط نجاح. لا SQL/ERP/UI/مصدر/منتج/SQLite في مهمة التخطيط؛ Draft توثيقي فقط، STOP دون merge.

**OUTBOUND SCHEMA & LINKAGE QUALIFICATION 001 = BLOCKED / METADATA INACCESSIBLE.** [التقرير والبصمات](OUTBOUND_SCHEMA_LINKAGE_001_REPORT_2026-10-15.md) و[القرار التالي](OUTBOUND_SCHEMA_LINKAGE_001_NEXT_DECISION_2026-10-15.md): اتصال Reader فعلي واحد مع TLS صارمة إلى Post-S2/DB10/READ_ONLY نجح، وطابقت الصلاحيات المسجلة.3 batches metadata فقط؛9 جداول معروفة ظاهرة،8 أسماء مرشحة objectId=NULL وSELECT/VIEW DEFINITION=0، فلا تفسرها كعدم وجود أو كجداول صرف مؤكدة. لم تنفذ columns/keys/FKs أو قراءات أعمال أو UDF/SP أو retry. فحص offline مستقل للبصمات والصفوف/query hash نجح؛48 اختبارًا محليًا للأداة قبل الاتصال، لا تأهيل معاملات. الربط/status/date/cardinality ما زال غير مؤهل؛ **لا استئناف اقتناء منصرف**. التوصية حزمة metadata موثوقة من حافظ المصدر/الموفر بتفويضها المحدد، لا grants/admin fallback أو تكرار المسار نفسه.37/+37 باقيتان، و5 غير محفوظة؛ STOP، Draft توثيقي دون merge.

**ONE EXISTING OUTBOUND — BOUNDED READ-ONLY ACQUISITION 001 = BLOCKED / NO QUALIFYING EVENT، في Phase A قبل SQL/ERP.** [التقرير](ONE_EXISTING_OUTBOUND_ACQUISITION_001_REPORT_2026-10-14.md) و[القرار المحدد التالي](ONE_EXISTING_OUTBOUND_ACQUISITION_001_NEXT_DECISION_2026-10-14.md): التفويض الحي مقبول، لكن شرط ربط مستند الصرف من schema مؤهلة سابقة غير متحقق. Reader المثبت تاريخيًا يخص Post-S2/DB10/READ_ONLY وتسعة SELECT objects؛ لا دليل أنه يغطي المصدر الأصلي/جداول الصرف. S3 counts لا تثبت header/line/movement أو حالة التأثير. SQLAttempts=0، businessQueries=0، exports=0؛ لا نتيجة بحث حي ولا ادعاء بفشل الوصول أو خلو ERP. تحتاج metadata أصلية مؤهلة من حافظ الأدلة أو قرار metadata-only linkage qualification محدود، دون grants/admin fallback/إنشاء حدث.37/+37 محفوظتان و5 لم تحفظ؛ **STOP، Draft توثيقي فقط دون merge.**

**OFFLINE OUTBOUND EVIDENCE HANDOFF 001 = BLOCKED / EVIDENCE UNAVAILABLE.** [نتيجة التسليم المحدود](OFFLINE_OUTBOUND_EVIDENCE_HANDOFF_001_REPORT_2026-10-14.md) و[قرار الاستحواذ التالي المقترح](OFFLINE_OUTBOUND_EVIDENCE_HANDOFF_001_NEXT_DECISION_2026-10-14.md): فهرس21 ملفًا عامًا ضمن مصادر المتكامل على المضيف؛ جميعها ضمن الأدلة السابقة، ولا حزمة منصرف محفوظ إضافية متاحة. طابقت5 بصمات أصلية بفحصين مستقلين وبقيت SaveCalls=0 لمسودة S3. لم تُكرر Discovery كاملة؛ لا SQL/ERP/SQLite أو تنفيذ منتج. النقص هو header/line/movement/status/reconciliation/source manifest لمنصرف حقيقي، وليس فسادًا أو إثباتًا لعدم وجوده في ERP عمومًا. نحتاج مسار حزمة أصلية من المالك/حافظ الأدلة، أو تفويض استحواذ مستقل إذا احتاج اتصالًا جديدًا؛ لا إنشاء حدث أو استئناف S3 تلقائيًا. الرصيد التاريخي37 والوارد+37 باقيان؛ المنصرف المجهول ليس صفرًا، ولا32 مثبتة. **STOP؛ Draft PR توثيقي فقط دون merge.**

**OUTBOUND EVIDENCE DISCOVERY 001 = COMPLETED؛ المنصرف NOT QUALIFIED في مجموعة الأدلة المفحوصة.** [التقرير والمصفوفة والبصمات](OUTBOUND_EVIDENCE_DISCOVERY_001_REPORT_2026-10-14.md) و[طلب الموافقة التالي المحدود](OUTBOUND_EVIDENCE_DISCOVERY_001_NEXT_APPROVAL_2026-10-14.md): فُحصت 33 ملفًا محليًا؛ طابقت 13 بصمة سابقة و4 بصمات إضافية من manifests القديمة. ظهرت 64 نسخة محفوظة لصفوف الحركات، لكنها تعود لهويتين فقط: صفر و+37. مسودة الصرف 5 أُلغيت بلا Save؛ لا رصيد32 مثبت ولا تفسير للمنصرف المجهول بأنه صفر.

تحقق مستقل من البصمات والحساب ومقارنات S3، دون SQL/ERP أو تنفيذ منتج. التوصية حزمة offline لمستند منصرف محفوظ بالفعل إن وُجد، بتفويض مستقل؛ لا استئناف تشخيصات الحسابات أو إنشاء حدث تلقائيًا. الوارد والرصيد المؤهلان أدناه باقيان. تقرير توثيقي فقط ينتظر مراجعة المالك، ولا يغير main المنتج.

DONE: PR13/14/16/15/17 مدمجة؛ main=415ad8acef5f5754487b83408bad6c9b9c58028e. FIRST HISTORICAL INBOUND MOVEMENT 001 PASSED؛ live inventory qualification تبقى NOT PROVEN، ولا يثبت ذلك اكتمال FIRST INVENTORY INSIGHT بصيغته الحية القديمة.

[الحالة والقبول والمخاطر](MERGED_STATE_2026-10-14.md) · [PRs/milestones/evidence](EVIDENCE_REGISTER_2026-10-14.md) · [NEXT](OUTBOUND_EVIDENCE_DISCOVERY_001_PLAN.md) · [تدقيق الملفات](MEMORY_AUDIT_2026-10-14.md)

## السياق السابق المحفوظ — historical, superseded where inconsistent

الفقرات التالية تعكس زمن تدوينها، حتى حيث تقول «أحدث» أو «التالي» أو STOP. لا تتجاوز الحالة الحالية أعلاه؛ فشل SQL/identity السابق لم يُعَد تصنيفه.

آخر تحديث توجيهي: **2026-10-13**. تفاصيل milestones الأساسية أدناه تاريخية؛ الحالة الأحدث في الفقرة التالية.

## First Business Insights — الحالة الأحدث

**FIRST LIVE DATA #001 = PASSED** عند `1810349` لقراءة هوية الصنف الحقيقي فقط. **INVENTORY READINESS REVIEW = COMPLETED؛ FIRST INVENTORY INSIGHT #001 = NOT TESTED / NOT PASSED.** [الأدلة وخطة الاختبار والموافقات اللازمة](DBL_FIRST_INVENTORY_INSIGHT_001_READINESS_2026-10-13.md). الرصيد التاريخي المتاح37 مؤهل لنطاق الصورة المجمدة؛ صرف5 لم يُحفظ، فلا32 مثبتة. Connector الحالي identity-only/inventory=false؛ التوسيع المحدود والقراءة الجديدة ينتظران تفويضًا. المرحلة التالية Sales & Inventory مؤجلة حتى نجاح Inventory؛ لم تبدأ دراستها التنفيذية. لا SQL حي أو تغيير كود/Canonical/SQLite/صلاحيات/مضيف في هذه المراجعة. STOP.

## الحالة

**BUILD IN PROGRESS — Motakamel Plus Evidence Acquisition is active; installation, official provisioning, launch, and the pre-login architecture baseline are proven, but connector evidence gates remain incomplete.**

مستودع البناء:

`elias-mujally/dbl-legacy-intelligence`

آخر `main` موثق:

`95bf225e1523e0fd0f72cdf3da8393df18d635cc`

## Milestones المندمجة

### 1. Foundation Hardening Round 2

- PR #5
- Merge commit: `ab3db09c5afebaea1db741087af146c9771b32cc`

### 2. Persistent Audit + Deterministic Insight Foundation

- PR #6
- Merge commit: `1db738aae59c8b61e95cac99975d9864ab306947`

### 3. Local Query Foundation

- PR #7
- Merge commit: `54301b5ea3e0756b9935e6a3df31f954118c1c10`

### 4. V1 Application Service Boundary

- PR #8
- Merge commit: `4d2e8fa59914c371c21b2176663dda38e39fd67f`
- Final verified CI: Run #173 على Ubuntu وWindows.

### 5. V1 Real Connector Foundation + SQL Reference Adapter

- PR #9
- Merge commit: `5028dc48db331574168c2658afee2c8206913a52`
- Final verified CI before merge: Run #192 على Ubuntu وWindows.

أضاف:

- `@dbl/connector-test-kit`.
- `accepted / smoke-passed / rejected` semantics.
- observed capability evidence.
- read-only batched Reference SQLite connector.
- lifecycle-neutral health probe.
- keyset paging.
- database-specific snapshot/isolation proof.
- early cancellation cleanup/restart coverage.
- bounded chunking لخطوط الفواتير بدل N+1.
- end-to-end SQL reference path إلى Application Service / Query / Insights.

### 6. Closed-world Canonical Validation Remediation

بعد مراجعة معمارية مستقلة للكود، تم اكتشاف defect فعلي: unknown canonical fields كان يمكن أن تمر runtime validation ثم تُسقط بصمت عند SQLite persistence/fingerprinting.

تم تنفيذ remediation واحد فقط وإبقاؤه focused:

- PR #10 — `Close canonical validation against silent field loss`
- PR head: `0fb18e982e90ae09b5e68f306c406ee97a7f29ff`
- Final verified CI: Run #194 على Ubuntu وWindows.
- Squash merge commit: `95bf225e1523e0fd0f72cdf3da8393df18d635cc`

#### ما تم إصلاحه

- Exact-key validation للـSnapshot / SnapshotHeader / SourceRef / Batch / Product / Customer / Sale / SaleLine / Money.
- unknown enumerable own keys تُرفض الآن بخطأ ثابت `UNKNOWN_CANONICAL_FIELD`.
- unknown fields لا تصل إلى staging أو fingerprint.
- Buffered import يفشل بدون committed snapshot عند field مجهول.
- Batched import يعمل abort/cleanup ولا يجعل snapshot جزئية مرئية.
- لا Canonical Model expansion.
- لا ERP-specific fields.
- لا architecture redesign.
- fingerprint algorithm وschema/migrations لم تتغير.

## نتيجة المراجعة المعمارية المستقلة — 2026-08-25

الحكم: **Needs targeted fixes**, وليس re-architecture.

القرارات الأساسية التي بقيت صحيحة:

- Local/offline-first.
- Read-only V1.
- SQLite local store.
- Exact decimal strings.
- Currency-bound Money ولا implicit FX.
- Atomic staged import.
- Database-specific isolation tests.
- No free-form SQL.
- AI ليست execution authority.
- Pinned read scopes.
- Source-specific connectors.
- Implement first, abstract second.

أهم gap كشفته المراجعة:

> Contract/structural correctness ليست كافية لإثبات business/accounting correctness.

لذلك readiness لأول market connector يجب أن يُفهم على ثلاث طبقات بدون بناء framework عام مبكر:

1. **Contract Conformance** — ما يثبته test kit الحالي بدرجة كبيرة.
2. **Semantic Reconciliation** — mapping evidence + source totals/counts/status/currency/timezone semantics.
3. **Operational Qualification** — read-only enforcement، isolation، cancellation، Windows lifecycle، performance/resource behavior.

`result="accepted"` في test kit لا يجب تفسيره وحده كـproduction readiness.

## First Connector Target الحالي

تم اختيار **YemenSoft Motakamel Plus ERP** كـPrimary First Connector Target، بشرط evidence acquisition ناجحة على product/version/schema محدد.

لم يتم بعد بناء Motakamel connector.

ما ثبت سوقيًا/تقنيًا حتى الآن:

- Motakamel Plus مناسب جدًا لـProducts / Inventory / Customers / Sales.
- تم الحصول على حزمة `EFA6_EDU` التعليمية الحقيقية وتثبيتها في مختبر Windows معزول وقابل للتخلص.
- تم إثبات SQL Server 2014 Express instance `YsEDU` وقواعد `Multi_Lang` و`DbRepDes` و`EFA12026` و`EFAARC10`.
- تم إثبات مسار pre-login: `GL.exe → YsEDU → FMMA → Multi_Lang`، من دون ادعاء أن `EFA12026` تُستخدم قبل الدخول.
- لا يوجد schema رسمي عام لدينا، ولم يبدأ Source Schema Inventory بعد.
- لا نفترض أسماء الجداول أو semantics.
- لا نبني `YemenSoftConnector` عام.

مسار التنزيل القديم ومراسلة YemenSoft أصبحا سياقًا تاريخيًا وليسا blocker حاليًا. `AlMuhaseb1` يبقى acquisition/evidence lab فقط، وليس بديلًا لـMotakamel Plus أو مصدرًا لـschema الخاصة به.

## Motakamel Plus evidence milestone — 2026-09-02

- `GL.exe` build `8.03.0812` ومسار التثبيت `C:\EFA` مثبتان.
- فشل provisioning الأول أعيد إنتاجه في VM نظيفة؛ المسار الرسمي `Maintenance Create` أكمل `FMMA` وأنشأ `EFAARC10` مع mutations مرجعية موثقة.
- تم إثبات نجاح التشغيل والوصول إلى شاشة الدخول.
- `FMMA` SQL login ممكّن وعضو `sysadmin` و`dbcreator`؛ لا يوجد database principal مستقل له في `EFA12026`، وسلوك `dbo` مفسّر بعضوية `sysadmin`.
- **DBL must not assume FMMA is an appropriate connector identity.**
- التفاصيل وتصنيف الأدلة في `MOTAKAMEL_PLUS_EVIDENCE_MILESTONE_2026-09-02.md`.

### Access and frozen-backup qualification — reviewed 2026-09-03

- هوية SQL مستقلة ذات CONNECT وobject-level SELECT نجحت في القراءات المحددة دون FMMA؛ منع CONTROL SERVER مثبت بفحوص الصلاحية الفعلية الآمنة. هذا ليس allowlist كاملة لـV1.
- live READ COMMITTED أظهر blocking وغياب transaction-wide repeatability؛ لم تتغير RCSI/SNAPSHOT options على المصدر.
- **BACKUP-RESTORE SNAPSHOT QUALIFIED** داخل المختبر لقاعدة EFA12026 واحدة: COPY_ONLY+CHECKSUM، restore إلى DB/files مستقلة، READ_ONLY، ثلاث قراءات متطابقة مع تغيّر المصدر الاصطناعي بعد backup.
- المسار أصبح مرشحًا حقيقيًا لـoffline/fallback acquisition باستخدام backup يوفره العميل/DBA ونسخة قراءة يجهزها مسؤول مستقل؛ ليس قرارًا بأن DBL سينفذ backup/restore بصلاحيات مرتفعة عند العميل.
- Read-only Access & Isolation يبقى **PARTIAL**: حدود قواعد V1 الدلالية، الأداء التمثيلي وفصل صلاحيات التشغيل لم تكتمل. حُللت لاحقًا91 dependency rows إلى63 HMS مشروطة،22 master helpers،3 Multi_Lang و3 XML-alias artifacts؛ لا تعني ضرورة أخذ كل القواعد.
- Source Schema Inventory وMapping وBusiness Reconciliation تبقى **NOT STARTED**. البيانات الاصطناعية لهذا الاختبار ليست Motakamel Golden Dataset.
- لا Connector implementation ولا Canonical Model change. Motakamel Plus يبقى Primary First Connector Target، وAlMuhaseb1 مختبر أدلة فقط.

## Artifacts المطلوبة قبل Motakamel connector coding

آخر قرار نطاق — 2026-09-03: **DATABASE BOUNDARY STILL REQUIRES GOLDEN DATASET**. `EFA12026` REQUIRED و`Multi_Lang` OPTIONAL للحد الأدنى الحالي فقط، وكذلك `DbRepDes` و`EFAARC10` OPTIONAL. لا يوجد required semantic decoder ثبت اعتماده الحتمي على S_FLAGS؛ full payment labels ليست شرطًا، لكن raw payment codes قد تكون جزءًا من هوية/ربط السجلات ويجب الحفاظ عليها عند الحاجة. هذا تضييق للنطاق لا إثبات لكفاية EFA12026 الكاملة ولا إكمال لأي gate.

راجِع `MOTAKAMEL_PLUS_V1_SEMANTIC_SCOPE_2026-09-03.md`: عشرة مفاهيم دلالية لازمة، وثماني مجموعات features غير مطلوبة، وأربع مجموعات flags غير محسومة. كل end-to-end business proof ما زال يحتاج بيانات مضبوطة؛ لا شراء/تصنيع/HR/GL export مضافًا. **Bills.Bill_Type != journal.doc_type dictionary unless independently proven**.

1. System and Version Profile.
2. Read-only Access & Isolation Record.
3. Source Schema Inventory.
4. Mapping Evidence Table.
5. Reconciliation Baseline.
6. Unsupported / Unresolved Semantics List.
7. Dataset Size & Performance Profile.
8. Exact V1 Connector Scope Decision.

Mapping/Reconciliation يجب أن يثبت، حسب ما يوجد فعليًا في المصدر:

- source table/column + joins؛
- filters؛
- status/type semantics؛
- returns/cancellations؛
- sign conventions؛
- currency semantics؛
- timezone conversion؛
- null/default policy؛
- excluded/rejected rows؛
- counts/totals against source reports؛
- golden records قابلة للتتبع.

لا Generic Mapping DSL في هذه المرحلة.

## ما أصبح موجودًا فعليًا الآن في `main`

1. Core contracts + Canonical Model.
2. Connector contract + mock connector.
3. Import Orchestrator.
4. Durable local SQLite storage.
5. Bounded batched imports + staging + recovery.
6. Persistent Audit.
7. Streaming SnapshotReader.
8. Deterministic Insight Engine.
9. Local Query Engine.
10. Shared exact decimal arithmetic.
11. V1 Application Service Boundary.
12. Pinned Application Read Scopes.
13. Runtime connector isolation.
14. Explicit query/insight provenance.
15. Real Connector contract validation/acceptance test kit.
16. Read-only batched Reference SQLite Legacy Connector.
17. Proven SQL-to-canonical mapping reference path.
18. Proven end-to-end SQL reference path.
19. Exact-key closed-world persisted canonical validation.
20. Stable rejection of unknown canonical fields.
21. Cross-platform CI on Ubuntu + Windows.

## Invariants لا يجب كسرها

- no free-form SQL.
- read-only first.
- database-enforced read-only حيث يدعم المصدر ذلك.
- exact-key closed-world validation على persisted canonical boundary.
- currency-safe financial semantics.
- exact decimal arithmetic.
- streaming/bounded-memory behavior.
- snapshot-bound pagination.
- pinned read-scope consistency.
- explicit connector/snapshot provenance.
- strict package/runtime boundaries.
- upper layers لا تتجاوز Application Service للقراءة الطبيعية.
- smoke validation ليست full contract acceptance.
- contract acceptance ليست وحدها production readiness.
- SQL isolation assumptions database-specific.
- implement first, abstract second.

## ما لا نصلحه الآن بدون Motakamel evidence

- إضافة warehouse/status/returns/tax/UOM/branch إلى Canonical Model.
- Generic mapping DSL.
- Generic schema inspector.
- AI semantic mapping.
- Universal SQL layer.
- Generic query pushdown framework.
- Generic incremental import framework.
- Reference SQLite performance cleanup غير المفيد مباشرة لـMotakamel.
- package consolidation.
- Audit redesign.

## قبل أول Pilot يجب حسم

- Semantic reconciliation completed.
- Read-only enforcement وSQL Server isolation مثبتان.
- Cancellation/deadline behavior.
- UI responsiveness/non-blocking behavior.
- Snapshot retention أو تعطيل recurring unbounded imports.
- Disk-growth budget.
- Storage forward-version guard.
- Backup/restore + credential/config handling.
- Packaging/clean-machine verification.
- Representative performance + Windows lifecycle.

## Milestone التالي

**Motakamel V1 Targeted Golden Dataset Qualification.**

الـDatabase Boundary والـFocused Flag Lookup ثم Required Semantic Codes Scope أُنجزت كفحوص محدودة؛ لا نعيدها. الخطوة المقترحة الوحيدة هي إثبات المفاهيم المطلوبة بسجلات GUI رسمية داخل المختبر وقراءة مستقلة من snapshot لـEFA فقط. لم تبدأ Golden Dataset أو full Schema Inventory أو Mapping؛ يلزم إذن قبل إدخال أي بيانات، ولا Connector coding أو Canonical Model change.
