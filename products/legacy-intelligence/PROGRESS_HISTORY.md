# Legacy Intelligence — سجل التقدم الموحد

## M002 · 18 ديسمبر 2026

[دليل M002 وحدوده](engineering/m002-20261218/README.md) يوثق تجربة المحرك الاصطناعية وتحسين إدخال الاعتماد مع بقاء القبول الحي معلّقًا.

## DBL-LI-M001 · 18 ديسمبر 2026

[مصالحة التطوير والذاكرة والجرد والتحقق](engineering/m001-20261218/README.md). تبقى [بوابتا الأمان](OPEN_ISSUES.md) مفتوحتين.

## PCMR-002 — 15 إلى 18 ديسمبر 2026

بعد تدقيق PCMR-001، اكتمل التحقق من استعادة USB ثم استعادة CRC-001 من تنزيل مستقل. اعتمد المالك [الإغلاق ضمن النطاق والاستثناءات](engineering/pcmr-002-20261218/README.md) في 18 ديسمبر. بقيت رحلة العميل عند آخر تقدم موثّق أدناه.

## Wave 5B.2 — 8 إلى 15 ديسمبر 2026

انتقل المرشح المجمّد من QA الاصطناعية إلى [رحلة العميل في مختبر المتكامل بلس](engineering/wave5b2-20261208/README.md). كشف الإعداد صعوبة العثور على المثبّت وتسلم اعتماد القارئ. نجح اختبار الاتصال بتأكيد العميل ورُصدت اتصالات مشفّرة مستقلة. بقيت بقية الرحلة غير مثبتة عند تعليقها.

## قبول Wave 5B.1 — 7 ديسمبر 2026

أُغلق قبول QA المعزولة للمرشح الداخلي 0.2.0.14 بعد إغلاق تسجيل B وتعطيل المصدر من Desktop. يوثّق [سجل الموجة](engineering/wave5b1-20261203/README.md) المسار من مرشح 5B الأول إلى التأهيل الاصطناعي النهائي، وتحدد [الحالة الحالية](CURRENT_STATUS.md) حدود الاستئناف.

## Wave 5B · 2 ديسمبر 2026

وُثّقت [حزم 0.2.0.5 الداخلية](engineering/wave5b-20261202/README.md) ومسار تهيئة العميل والتوزيع. كان قبول Windows النظيفة وSQL مفتوحًا آنذاك.

## Wave 5A · 30 نوفمبر 2026 بعد تثبيت الموجة الرابعة

[التأهيل التشغيلي وحدود الحزمة](engineering/wave5a-20261130/README.md) و[PR #53](https://github.com/elias-mujally/dbl-legacy-intelligence/pull/53) عند `de82b403`. لا ينتقل إثبات المختبر إلى إصدارات لاحقة.

## Wave 4 · 30 نوفمبر 2026

[تثبيت Direct Catalog](engineering/direct-catalog-wave4-20261130/STABILIZATION.md) و[PR #52](https://github.com/elias-mujally/dbl-legacy-intelligence/pull/52) عند `271735e7`. بقيت المعاينة منفصلة عن الاقتناء الكامل.

## إغلاق الموجات 1–3 — 2026-11-29

دُمج [PR #51](https://github.com/elias-mujally/dbl-legacy-intelligence/pull/51) عند [`28bfd803d5b15df2d1e28af5a4b341a678e8eb2d`](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/28bfd803d5b15df2d1e28af5a4b341a678e8eb2d) ونجح CI قبل الدمج وبعده. تطابقت شجرة الحزمة المؤهلة Offline مع شجرة الدمج. أغلق التحديث 12 نتيجة وحفظ خمس نتائج مؤجلة وحالة NOT_A_DEFECT. راجع [سجل إغلاق الموجات الثلاث](engineering/post-audit-20261129/EXECUTION_EVIDENCE.md) للبصمات وحدود الإثبات. الموجة الرابعة نقطة الاستئناف التالية.

## تأهيل المضيف — 2026-11-28

اكتمل تأهيل الحزمة المبنية من `0a3e97d` على Windows 11 باستخدام بيانات اصطناعية. [النتائج والبصمات وحدود الحزمة](engineering/post-audit-20261129/EXECUTION_EVIDENCE.md).

## إضافة التقدم — 2026-11-28

- **VERIFIED — دمج المنتج:** PR #49 ثم PR #50 باستخدام Merge Commit. نجح CI على Windows وUbuntu لكل commit دمج، وأصبح `main` عند `0a3e97d` جاهزًا للتأهيل Offline. التأهيل الحي لهذا الإصدار لم يُنفّذ. [معرّفات الدمج وتشغيلات CI](engineering/desktop-live-catalog-preview-20261128/MAIN_INTEGRATION_20261128.md)

- **23 نوفمبر — VERIFIED:** عرض خمسة أصناف من ERP في Desktop Live Catalog Preview الجانبي، مع إيصال `DISPLAYED`.
- **28 نوفمبر — VERIFIED:** انتهاء عمليات النسخة الجانبية، وSQL في حالة `Stopped` عند الالتقاط النهائي، ومقارنة بصمة 254 ملف حالة بنتيجة `MATCH`.
- **NOT VERIFIED:** التشفير المستقل لجلسة قارئ المنتج ومصدر إيصال `FAILED` المنفصل. [سجل الأدلة وحدود الإثبات](engineering/desktop-live-catalog-preview-20261128/README.md)

## إضافة التقدم — 2026-11-22

**VERIFIED — تنفيذ حقيقي محدود:** سلسلة v3/serialization → v4/identity failure → typed Native correction/diagnostic stages → v5، وانتهت بخمسة أصناف Canonical في RAM داخل VM. [السجل المركزي](engineering/native-catalog-acquisition-20261122/README.md) يحفظ RunIds والإخفاقات والاختبارات والبصمات، ويفصلها عن اقتناءات المضيف والملفات الأقدم. لا حفظ Workspace أو Catalog كاملة أو ربط Desktop جديد.

التوحيد المؤرخ 16 نوفمبر أدناه محفوظ بنطاقه؛ لا يعاد تفسير أرقام الاختبارات أو STOP القديمة على أنها نتائج هذه التجربة.

توحيد مؤرخ **2026-11-16**، للمراجعة دون نشر. [الحالة الحالية](CURRENT_STATUS.md) · [القرارات](DECISIONS.md) · [دليل التصنيف والأدلة والتعارضات](engineering/memory-consolidation-20261116/README.md).

التاريخ في العمود الأول تاريخ الحدث/الوثيقة، وقد يسبق دمج الكود. **DOCUMENTED** لنتيجة تاريخية من وثيقتها لا يعني إعادة تحقق من بياناتها الخام الآن. **VERIFIED، كود** يثبت وجود التنفيذ/الدمج، ولا يحول اختبارًا اصطناعيًا إلى اقتناء ERP أو تأهيل إنتاجي.

| التاريخ | التصنيف والحدث وحده | المرجع |
|---|---|---|
| 21 أغسطس | **DOCUMENTED:** رؤية طبقة محلية فوق الأنظمة الموجودة، دون إجبار العميل على استبدال ERP؛ core متعدد القطاعات، وبداية ضيقة للقراءة. الذكاء الاصطناعي اختياري وليس authority تنفيذ. | [VISION](VISION.md)، [دراسة السوق](MARKET_STUDY_2026-08-21.md)، [الرؤية القطاعية](MULTI_INDUSTRY_VISION_2026-08-21.md) |
| 22–25 أغسطس | **VERIFIED، Git:** foundation/connector contracts ثم SQLite/import orchestration؛ hardening، Audit/Insights، query scopes و Application Service و SQLite reference connector. PR10 أغلق unknown canonical fields ومنع الفقد الصامت، دون توسيع schema. | commits [3c56f03](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/3c56f03)، [ab3db09](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/ab3db09)، [95bf225](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/95bf225)؛ [المراجعة](ARCHITECTURE_REVIEW_2026-08-25.md) |
| 1 سبتمبر | **DOCUMENTED:** AlMuhaseb1/VB6-DAO-Jet-Crystal مختبر اقتناء، وليس بديلًا عن Motakamel. تصديران A/B لخمسة مجالات متكررة؛ سطور البيع/المرتجع لم تُؤهل بسبب Automation error، وبقي اختلاف مالي/دلالي غير محسوم. لا password cracking أو direct MDB write. | [AlMuhaseb1](ALMUHASEB1_LAB_PROGRESS_2026-09-01.md) |
| 2–3 سبتمبر | **DOCUMENTED:** تثبيت EFA6_EDU و SQL2014/YSEDU ومختبر مستقل، ثم فهم اتساع FMMA ونسخة COPY_ONLY/READ_ONLY مع فصل صلاحية الاقتناء عن النسخ. وجود 516 جدولًا ليس تأهيل معانيها أو موصلًا مكتملًا. | [milestone](MOTAKAMEL_PLUS_EVIDENCE_MILESTONE_2026-09-02.md)، [semantic scope](MOTAKAMEL_PLUS_V1_SEMANTIC_SCOPE_2026-09-03.md) |
| 6–10 سبتمبر | **DOCUMENTED/PLANNED:** اتجاه multi-lens و purchase-attention/pilot learning contract؛ المصالحات والربط والدليل تسبق التوصيات والأفعال. لا تنفيذ agent أو automated writeback مستفاد من الخطة. | [multi-lens](MULTI_LENS_PRODUCT_DIRECTION_2026-09-06.md)، [pilot contract](PILOT_LEARNING_CONTRACT_001_PURCHASE_ATTENTION_ITEM_INTELLIGENCE_2026-09-06.md) |
| 25–30 سبتمبر | **DOCUMENTED:** تقاعد مسار Windows10-agent القديم وتجهيز HostW11؛ تعثر تثبيت/تشغيل محدد. لا تعميم عدم توافق كل Windows11 أو SQL الأحدث. | [checkpoint](LEGACY_INTELLIGENCE_PROGRESS_CHECKPOINT_2026-09-25.md)، [W11 blocker](MOTAKAMEL_W11_STAGE_B_INSTALLATION_BLOCKER_2026-09-30.md) |
| 8–9 أكتوبر | **DOCUMENTED + VERIFIED، كود:** أدلة تدريبية لصنف/شراء محدود، مصدر Post-S2 مجمد وقارئ مستقل؛ ItemA identity-only profile دخل PR11. READ_ONLY قيد هذا التأهيل، لا شرط المحرك لكل ERP. | [Slice001](MOTAKAMEL_CONNECTOR_SLICE_001_ITEM_IDENTITY_IMPLEMENTATION_2026-10-09.md)، [merge8c22f7b](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/8c22f7b) |
| 10–11 أكتوبر | **DOCUMENTED:** أعمال recovery وثقة/شهادة ثم تفعيل SQL على **HostW11**. PR12 أضاف direct TCP وتحقق hostname/CA مع منع transient-login retries. قبول leaf هناك احتفظ بفجوة CRL/OCSP UNKNOWN؛ لا تنقل الثقة إلى VM. | [leaf acceptance](DBL_LAB_LEAF_ACCEPTANCE_001_2026-10-11.md)، [activation](DBL_YSEDU_SQL_ACTIVATION_001_2026-10-11.md)، [PR12](MOTAKAMEL_PR12_MERGE_VERIFICATION_2026-10-11.md) |
| 13 أكتوبر | **DOCUMENTED، تنفيذ محفوظ:** FIRST LIVE DATA001 نجح:SQL محدود→Canonical/ImportOrchestrator→SQLite/SnapshotReader، صنف هوية واحد، ليس كمية inventory. محاولة FindAvQty توقفت قبل business query عند metadata visibility ثم حراس الهوية الإدارية. | [real SQL import](DBL_FIRST_LIVE_DATA_001_REAL_SQL_IMPORT_2026-10-13.md)، [inventory stop](DBL_INVENTORY_SOURCE_001_QUALIFICATION_2026-10-13.md) |
| 14 أكتوبر | **DOCUMENTED + VERIFIED، دمج:** historical observation37 offline وتكاملها نجح بعد storage layout/harness corrections؛ وارد+37 مؤهل كحدث مستقل في PR17. لا current stock أو outbound من مسودة 5 ملغاة. | [offline import](DBL_FIRST_HISTORICAL_INVENTORY_OFFLINE_IMPORT_001_2026-10-14.md)، [merged state](MERGED_STATE_2026-10-14.md)، [merge415ad8a](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/415ad8a) |
| 14–15 أكتوبر | **DOCUMENTED:** توقف اقتناء outbound قبل SQL لغياب الربط المؤهل، ثم metadata-only لم يثبت دلالة الجداول/الحالات؛ لا تعني «لا حدث مؤهل» أن المنصرف صفر. | [outbound acquisition](ONE_EXISTING_OUTBOUND_ACQUISITION_001_REPORT_2026-10-14.md)، [schema linkage](OUTBOUND_SCHEMA_LINKAGE_001_REPORT_2026-10-15.md) |
| 18–24 أكتوبر | **DOCUMENTED + VERIFIED، كود مدمج:** V1 مستقل، مصالحات مخزون ضيقة، ثلاثة اقتناءات مشغل فعلية بينها تغير كمية/قيمة؛ file import/report/history/backup/recovery وحزمة Windows محدودة. قبول Windows10 الموثق لا يغلق كل clean-machine/human/pilot gates. | [V1 timeline](engineering/v1/TIMELINE.md)، [third capture](engineering/v1/THIRD_CAPTURE_RESULT.md)، [Windows10 acceptance](engineering/v1/WINDOWS10_CLEAN_ACCEPTANCE_20261024.md)، [file decision](engineering/v1/ADR-V1-001-FILE-REFRESH.md) |
| 25–26 أكتوبر | **DOCUMENTED، synthetic + VERIFIED، دمج لاحق:** Catalog StageB/S1–S5، proof/admission/atomic publication/replay/concurrency وفشل محفوظ. C29/C30 partial و C44 deferred؛ لا ERP producer أو TrustedCatalog تشغيلي مثبت. | [StageB](engineering/catalog-stage-b/README.md)، [S5](engineering/catalog-s5/README.md) |
| 27–30 أكتوبر | **DOCUMENTED:** Desktop slices ثم real-file refresh واقتناء رابع وتاريخ/reopen؛ الظهور داخل V1 لا يصير اقتناءً خامسًا. snapshots مؤرخة، ولا كمية/قيمة معاد حسابها من Renderer. | [Desktop real V1](engineering/desktop-real-v1/README.md)، [file refresh](engineering/desktop-file-refresh/README.md) |
| 1–3 نوفمبر | **DOCUMENTED:** variable-lab ديناميكي و native-sync/self-contained ببوابة مصدر معطلة. السادس في tests اصطناعي، لا صنف ERP سادس مثبت؛ TLS والسياسة والقارئ بوابات مستقلة. تجهيز/نقل overlay لا يثبت sync حيًا. | [variable lab](engineering/variable-lab-inventory/README.md)، [native sync](engineering/native-catalog-sync/README.md)، [self-contained](engineering/self-contained-lab/README.md) |
| 3 نوفمبر | **DOCUMENTED:** Oracle محطة عمل/عميل واكتشاف read-only منفصل؛ لا server version أو dataset/export permission أو connector production مستفاد منه. Atlas snapshot مؤرخ عند 415ad8a يشرح علاقات كود أقدم فقط. | [Oracle log](ORACLE_LEGACY_ENVIRONMENT_DISCOVERY.md)، [حدود Atlas](engineering/memory-consolidation-20261116/README.md#code-atlas) |
| 6–14 نوفمبر | **VERIFIED، Git:** دمج Catalog/Desktop/NativeLab ضمن السلسلة؛ PR46→47→48 انتهت main2f24efa مع Workspace+C0 بحدود no-source/fixtureRAM. رؤوس S5/variable/native/self-contained القديمة ancestors بالفعل؛ وصف Draft السابق تاريخي، لا يلغي حدود تجاربها. | [main2f24efa](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/2f24efa50b71c4d91667dc12049c7a6ecc9e70b8)، [WAVE1 baseline](https://github.com/elias-mujally/dbl-legacy-intelligence/blob/2f24efa50b71c4d91667dc12049c7a6ecc9e70b8/docs/desktop/WAVE1_DEVELOPMENT_BASELINE.md) |
| 14–15 نوفمبر | **VERIFIED/DOCUMENTED، E02–E04:** مراجعة الاتصال ميزت READ_ONLY laboratory profile من read-only credentials. فحص reader القديم أثبت login/user mapping؛ المصادقة لم تُختبر لعدم السر، وتاريخ الحذف غير محسوم. | [الفهرس](engineering/memory-consolidation-20261116/README.md#local-evidence) |
| 15 نوفمبر | **VERIFIED، E05/E06:** Host TCP إلى READ_WRITE، تفويض reader محدود منفصل، 3captures لصنف مختبري واحد، SQLite/Audit/Workspace/refresh/reopen. لا source writes أو VM success. فشل parallel storage timeout محفوظ بجانب نجاح serial؛ لا وصف كل suite كأمر واحد ناجح. | [current state](CURRENT_STATUS.md) |
| 15 نوفمبر | **DECIDED:** Dual transport architecture؛ **VERIFIED، تطوير محلي:** SharedMemory ثم C#prototype13tests و parity94fake/269connector/178Desktop. EXE candidate منفصل عن PS وبلا fallback؛ لم يُنشر داخل VM. | [ADR001](DECISIONS/ADR-001-SQL-SERVER-DUAL-TRANSPORT.md)، [evaluation](engineering/native-helper-evaluation/README.md)، [parity](engineering/native-helper-parity/README.md) |
| 15 نوفمبر | **VERIFIED، E10–E12:** guest strictLPC SqlClient Open فشل 0x80090325؛ queries/ERProws=0، reader auth/ERP session DB غير مثبتين. نتاج VM inspection لا يساوي تشغيل nativeERPhelper؛ candidate لم يُنسخ أو يُشغّل هناك. | [lab status](engineering/self-contained-lab/PKI_PHASE1_20261116.md) |
| 16 نوفمبر، قبل PKI | **DECIDED + VERIFIED، E13/E14:** VM-only CA180/leaf90 وخطة تعافٍ؛ إغلاق التطبيقات وSQL نظيفًا ونقطة ProductionOnly جديدة معتمدة، ثم قرار إبقاء النقطة دون تغيير وSQL متوقفة. | [PKI/recovery](engineering/self-contained-lab/PKI_PHASE1_20261116.md) |
| 16 نوفمبر، 08:23 عدن | **VERIFIED، E15/E16:** صدرت CA أصلية واحدة لكن KU غائب والتاريخ أسبق بثلاث ساعات؛ لا leaf، حُفظت المادة والأدلة وتوقف العمل. غلاف RSACng لم يعنِ KSP؛ metadata الأصلية أثبتت CSP24/KeySpec2. | [تفاصيل الفشل](engineering/self-contained-lab/PKI_PHASE1_20261116.md) |
| 16 نوفمبر، 15:58 عدن | **VERIFIED، E17–E21:** correction design/readiness ثم ModeIssue واحد توقف قبل الإصدار عند PRESERVATION_zone؛ Double180/Decimal180.0 اختلاف JSON لا timezone drift. | [الفشل وسببه](engineering/self-contained-lab/PKI_PHASE1_20261116.md) |
| 16 نوفمبر، 16:15 عدن | **VERIFIED، E22–E24:** v2 typed-zone correction؛ 78/78 في كل من PS7 وPS5.1 و30/30 regression، اختبار baseline الحقيقي؛ لا issuance في التصحيح، ولا تعديل للأصول. | [الفهرس](engineering/memory-consolidation-20261116/README.md#local-evidence) |
| 16 نوفمبر، 16:49:49 عدن | **DECIDED + VERIFIED، E25–E29:** تفويض v2 مستقل؛ استدعاء واحد وقبول CA بديلة بكل المعايير. القديمة محفوظة، My=2، Rootunchanged، SQLStopped، لا leaf/binding/TLS. **هذه نقطة الاستئناف الحالية؛ تتطلب مراجعة المالك قبل عمل تشغيلي جديد.** | [هوية CA والإيصالات](engineering/self-contained-lab/PKI_PHASE1_20261116.md) |

**UNVERIFIED:** عميل إنتاجي مؤهل، تدفق SharedMemory داخل VM من ERP إلى Workspace، ترحيل مالي عام، AI-controlled actions أو generalized connectors. لا تستنتج هذه من اتساع الرؤية أو عدد tests أو قبول CA.
