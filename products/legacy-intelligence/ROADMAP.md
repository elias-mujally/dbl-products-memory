# Legacy Intelligence — Roadmap

**[إغلاق جولة 5B.2 · 19 ديسمبر 2026](engineering/m002-20261218/WAVE5B2_CLOSURE_20261219.md)** — بعد اعتماد الإغلاق المشروط، يبقى استثناء توقيت تعديل الحساب والتحقق من الإعداد المستقل بالدليل مفتوحين. لم تبدأ 5C.

### سياق سابق للإغلاق

## 19 ديسمبر 2026 · قرار المالك للمختبر المحلي

[القرار والإثبات](engineering/m002-20261218/LAB_SECURITY_20261219.md). MEM-003 مقبولة المخاطر ضمن الجولة المحدودة وحدها، والأثر التاريخي غير محسوم. MEM-004 أُبطل السر على الخادم وتحقق البديل في المرجع المحمي. يلزم تقييم استخدام العميل بصورة مستقلة. بدأ رصد 5B.2 المحلي بتفويض المالك. لا قبول نهائي ولا إطلاق تجاري. توقف عند أي كتابة غير مفسرة.

### السجل السابق قبل التفويض والتدوير

## ترتيب الانتقال · 18 ديسمبر 2026

الأولوية لإغلاق [بوابتي السلامة](OPEN_ISSUES.md) ثم قرار مستقل بشأن استئناف 5B.2. تبقى 5C منفصلة. يسبق الإطلاق التجاري إثبات دعم ERP ثانٍ من شركة مختلفة وفق [قرار المالك](DECISIONS.md). لم يُحدَّد له مورّد أو موجة أو إذن اتصال.

---

> **HISTORICAL** · تُقرأ الأقسام التالية في تاريخها وحدودها. تعليمات الاستئناف القديمة لا تمنح إذن تشغيل.

## نقطة الاستئناف أثناء Wave 5B.2

بدأ [القبول البشري](engineering/wave5b2-20261208/README.md) على المرشح الداخلي 0.2.0.14. يلي إثبات الاتصال التحقق مما أنجزه العميل في التسجيل والمعاينة والاقتناء، ثم تقييم الحفظ وإعادة الفتح دون اتصال والتحديث والمقارنة والتاريخ والتدقيق. يتطلب الإغلاق مراجعة سلامة ERP والأداء وتقييم العميل وإعادة المختبر إلى حالته المعتمدة. تبقى 5C منفصلة وغير مبدوءة.

## نقطة الاستئناف التاريخية بعد الموجة الرابعة

دُمج تنفيذ رحلة Catalog الدائمة وإعادة التسجيل في [PR #52](https://github.com/elias-mujally/dbl-legacy-intelligence/pull/52) وثبت Offline. يمكن استئناف التأهيل من [المرشح المحدد بالبصمة](engineering/direct-catalog-wave4-20261130/STABILIZATION.md) بعد تفويض تشغيله في البيئة المعتمدة. الموجة الخامسة بانتظار قرار المالك.

## مسار الإصدار التجاري الأول — قرار المالك التاريخي 2026-11-29

1. اكتملت الموجات 1–3. نجح CI بعد دمج المنتج عند [`28bfd803d5b15df2d1e28af5a4b341a678e8eb2d`](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/28bfd803d5b15df2d1e28af5a4b341a678e8eb2d)، وتأهلت حزمة مطابقة Offline على المضيف. [الحالة الحالية](CURRENT_STATUS.md) · [سجل إغلاق الموجات الثلاث](engineering/post-audit-20261129/EXECUTION_EVIDENCE.md).
   الموجة الرابعة هي نقطة الاستئناف الرسمية، وترتبط بـDBL-AUD-001 في بند رحلة Desktop والحفظ أدناه. بدء التنفيذ يحتاج تفويض المالك.
2. لاحقًا، تأهيل مرشح بعينه داخل الضيف وقياس نفس جلسة القارئ عند تفويض اختبار حي. تنطبق هوية المصدر والثقة والصلاحيات دون fallback.
3. تنفيذ رحلة واحدة لـDesktop متصل مباشرةً بـMotakamel Plus، مع قبول لقطة مؤهلة وحفظ محلي وتدقيق وإعادة فتح عبر المكونات الحالية. المعاينة الجزئية ليست مدخل حفظ Catalog. هذا العمل مؤجل وموافقة الاتجاه لا تفوض تنفيذه هنا.
4. تأهيل التسليم والاستعادة والمشغّل ضمن الإصدار المختار. يبقى الاستيراد الملفي قدرة إضافية.

الأقسام المؤرخة أدناه تحفظ الأولويات والتبعيات المعروفة في تاريخها.

## تأهيل الإصدار المدمج — 2026-11-28

`main` عند `0a3e97d` جاهز للتأهيل Offline بعد اكتمال CI على Windows وUbuntu. الخطوة التالية المقترحة هي تأهيل مرشح مبني من هذا الـSHA ببيانات اصطناعية وإيصالات آمنة. التأهيل الحي لهذا الإصدار لم يُنفّذ ويتطلب تفويضًا مستقلًا. [الأساس المثبّت وحدود القبول](engineering/desktop-live-catalog-preview-20261128/MAIN_INTEGRATION_20261128.md)

## دليل معاينة Desktop للحزمة الجانبية السابقة — 2026-11-28

اكتمل [إثبات المعاينة الجانبية لخمسة أصناف وإيصال العرض وتطابق بصمة الحالة](engineering/desktop-live-catalog-preview-20261128/README.md). التشفير المستقل لجلسة القارئ ومصدر إيصال `FAILED` مسألتان غير محسومتين. تبقى Catalog كاملة والحفظ والنشر وإعادة الفتح وrefresh والتأهيل الإنتاجي بوابات منفصلة.

## الخطوة التاريخية المقترحة بعد تأهيل Native Catalog — 2026-11-22

ثبت [اقتناء TOP(5) الحقيقي إلى Canonical في RAM](engineering/native-catalog-acquisition-20261122/README.md). **PLANNED فقط:** Desktop Live Catalog Preview محدود وواضح التغطية، عبر backend/Worker موثوق، قبل أي حفظ أو نشر snapshot كاملة. الربط والنسخة الجانبية لم يُنفذا، وأي قراءة حقيقية لاحقة تحتاج تفويضًا جديدًا؛ بيانات الجولة السابقة لم تُحفظ.

لا تشغيل SQL/VM أو تفعيل مصدر أو تعديل اعتماد/PKI/TLS أو نشر بموجب هذه الخارطة. يبقى مسار persistence/reopen/refresh/production بوابات مستقلة. خطوات 16 نوفمبر أدناه تحفظ ترتيبها التاريخي، ولا تفرض إعادة خطوات اتصال مكتملة بلا تعارض محدد. لا تغيير لقرارات ADR.

## خطوات الاستئناف بعد قبول CA — 2026-11-16

**لا خطوة تشغيلية مفوضة بهذه الذاكرة.** [الحالة](CURRENT_STATUS.md) و[نتيجة PKI](engineering/self-contained-lab/PKI_PHASE1_20261116.md) تحددان المنجز. المسار الأقدم أدناه تاريخي؛ لا يعني أسبقية اقتناء outbound على قرار المالك الأخير بتركيز مختبر V1.

1. **PLANNED:** مراجعة هوية CA المقبولة وإيصالاتها وحدود الاستعادة المتفق عليها، مع حفظ القديمة والنقطة القائمة. لا إعادة إصدار أو cleanup.
2. **PLANNED، موافقات مستقلة:** اختيار الخطوة المحدودة التالية من خطة PKI الموجودة: leaf لمدة 90 يومًا بملفها المعتمد، ثم الثقة والربط وبدء SQL واختبار TLS بحسب نطاق التفويض القادم. هذه خطوات مختلفة؛ قبول CA لا يغلقها.
3. **PLANNED:** بعد تأهيل TLS، تحديد قاعدة ERP الفعلية وهوية المصدر والقارئ وربط SID والصلاحيات والمصادقة بقراءة metadata محدودة. لا حساب admin للاقتناء ولا إنشاء reader أو grants ضمن فحص تشخيصي من تلقاء نفسه.
4. **PLANNED:** مراجعة توقيع وتغليف وتنفيذ C# helper، ثم نشر Desktop جانبي بحالة مستقلة وموافقة صريحة، مع حفظ DBL القديم. تغيير helper أو credential أو source pin لتسجيل قائم يحتاج قرارًا مستقلًا؛ لا إعادة ربط صامتة.
5. **PLANNED:** اقتناء Catalog محدود فعليًا داخل VM عبر Canonical و SQLite و Audit و Workspace، ثم الإغلاق وإعادة الفتح و refresh وفحص فشل يحفظ التاريخ. قراءة الهوية وحدها لا تثبت current inventory أو TrustedCatalog.
6. **PLANNED، بوابات المنتج الباقية:** تأهيل دلالات inventory و outbound وحالات المستندات والتكلفة، وبيانات ميدانية مأذونة، و Windows و accessibility و human/pilot والتوزيع. يعاد استعمال آليات الملفات والقراءة المباشرة القائمة دون تغيير الرؤية أو إضافة إطار جديد.

هذا ترتيب للاعتماديات، ولا يمنح تفويضًا أو موعد تسليم. [الفجوات والتعارضات](engineering/memory-consolidation-20261116/README.md).


## الحالة الحالية المزامنة — 2026-10-14

DONE: historical balance/offline integration وSQLite safety/stabilization وone-event inbound. NEXT المقترحة Outbound Evidence Discovery 001؛ fallback expand inbound إذا لا دليل منصرف مؤهل. Sales/current inventory/generalized ledger/pilot gates باقية NOT QUALIFIED أو PARTIAL؛ ترتيب First Business Insights القديم محفوظ للتاريخ.

[الحالة والقبول والمخاطر](MERGED_STATE_2026-10-14.md) · [PRs/milestones/evidence](EVIDENCE_REGISTER_2026-10-14.md) · [NEXT](OUTBOUND_EVIDENCE_DISCOVERY_001_PLAN.md) · [تدقيق الملفات](MEMORY_AUDIT_2026-10-14.md)

## السياق السابق المحفوظ — historical, superseded where inconsistent

الفقرات التالية تعكس زمن تدوينها، حتى حيث تقول «أحدث» أو «التالي» أو STOP. لا تتجاوز الحالة الحالية أعلاه؛ فشل SQL/identity السابق لم يُعَد تصنيفه.

آخر تحديث توجيهي: **2026-10-13 — First Business Insights sequence approved; inventory readiness review completed, execution not authorized.** تفاصيل خارطة الأساس أدناه تاريخية حيث تختلف مع هذا التسلسل.

## الأولوية التنفيذية المعتمدة — First Business Insights

1. **FIRST INVENTORY INSIGHT #001 أولًا.** [دراسة الجاهزية وخطة الاختبار المحدود](DBL_FIRST_INVENTORY_INSIGHT_001_READINESS_2026-10-13.md): INVENTORY READINESS REVIEW = COMPLETED، لكن FIRST INVENTORY INSIGHT = NOT TESTED / NOT PASSED. شراء37 محفوظ؛ صرف5 مسودة ملغاة، لا رصيد32 مثبت. المصدر المرشح FindAvQty ضمن صورة ما بعدS2/الفرع1/المخزن1/UA/العبوة1؛ يلزم تفويض قراءة مستقل، وتوسيع Connector محدود ومراجَع لاحقًا، مع حفظ معنى الرصيد وprovenance. لا تنفيذ SQL أو كود أو SQLite الآن.
2. **FIRST SALES & INVENTORY INSIGHT #001 لاحقًا فقط.** لا تبدأ الدراسة التنفيذية أو التعديلات قبل نجاح المرحلة الأولى وتفويض جديد؛ الشراء والصرف غير البيعي ليسا دليل مبيعات.

[FIRST LIVE DATA #001 = PASSED عند1810349](DBL_FIRST_LIVE_DATA_001_REAL_SQL_IMPORT_2026-10-13.md) أثبت مسار SQL→Connector→ImportOrchestrator→SQLite→SnapshotReader للصنف الحقيقي بالهوية فقط، دون رصيد مخزون. أعمال S3/الأرشفة وDBL Connect ليست مسارًا جانبيًا لازمًا لهذه الأولوية. STOP وانتظار موافقة المالك.

## المرحلة الحالية

**V1 BUILD IN PROGRESS — Motakamel Plus Evidence Acquisition is active; installation, provisioning, launch, and pre-login baseline are proven.**

آخر نقطة تنفيذية موثقة:

- PR #10 — Close canonical validation against silent field loss.
- Squash merge commit: `95bf225e1523e0fd0f72cdf3da8393df18d635cc`.
- Final verified PR CI: Run #194 passed on Ubuntu and Windows.

## V1 — First real system / demo-ready

**الحالة: IN PROGRESS**

### تم إنجازه ✅

#### Foundation / Core

- [x] Core contracts + initial Canonical Model.
- [x] Connector contract + mock connector.
- [x] Import Orchestrator.
- [x] Durable local SQLite storage.
- [x] Bounded batched imports.
- [x] Staging + crash recovery/cleanup.
- [x] Runtime connector validation.
- [x] Mechanical migration checksum/drift detection.
- [x] SQLite V1 semantics موثقة كـsingle-writer desktop store.
- [x] Exact-key closed-world validation على persisted canonical objects.
- [x] Unknown canonical fields fail with stable `UNKNOWN_CANONICAL_FIELD` بدل silent loss.

#### Audit / Deterministic Intelligence

- [x] Persistent SQLite Audit Sink.
- [x] Runtime audit validation.
- [x] Streaming SnapshotReader.
- [x] Deterministic Insight Engine يعمل بدون AI/Internet.
- [x] Low Stock / Outstanding Receivables / Sales Summary foundation.
- [x] Shared exact decimal arithmetic.
- [x] Currency-safe financial semantics.

#### Local Query Foundation

- [x] Typed `QueryPlan 1.0.0`.
- [x] Product / Customer / Sale query support.
- [x] Closed-world query validation.
- [x] No free-form SQL.
- [x] Bounded filters and page sizes.
- [x] Streaming query execution.
- [x] Snapshot-bound cursor pagination.
- [x] Query fingerprint binding.
- [x] Money filters require amount + currency.

#### V1 Application Boundary

- [x] Stable `@dbl/application-service` read boundary.
- [x] `openReadScope({ connectorId })`.
- [x] Pinned snapshot consistency across queries/pages.
- [x] Runtime connector isolation.
- [x] Explicit query/insight provenance.
- [x] Runtime-frozen scope/provenance envelopes.

#### Real Connector Foundation

- [x] `@dbl/connector-test-kit` real-connector contract validation/acceptance harness.
- [x] Explicit `accepted` / `smoke-passed` / `rejected` semantics.
- [x] Smoke runs cannot produce full contract acceptance.
- [x] Observed capability evidence.
- [x] Strict representative-fixture capability certification option.
- [x] Read-only batched Reference SQLite Legacy Connector.
- [x] `readonly + fileMustExist + query_only` protection for reference SQLite.
- [x] Lifecycle-neutral health probe.
- [x] Keyset source paging.
- [x] SQL legacy mapping proof for Products / Inventory / Customers / Sales fixture data.
- [x] Pinned SQLite read snapshot with concurrent-write coverage.
- [x] Early stream cancellation cleanup/restart coverage.
- [x] Invoice-line batch loading with bounded chunking instead of N+1 per invoice.
- [x] End-to-end reference path through Import -> DBL SQLite -> Application Service -> Query/Insights.
- [x] Database-specific isolation rule documented: no portable SQL snapshot assumption.

#### Independent Architecture Review / Remediation

- [x] Independent package-by-package architecture red-team review completed.
- [x] Verdict: targeted fixes, not re-architecture.
- [x] Product/structural correctness distinguished from business semantic correctness.
- [x] Phase 0 reduced to one actual defect only.
- [x] PR #10 merged to close silent canonical field loss.
- [x] No generic abstractions added during remediation.

#### Engineering Quality

- [x] Locked `npm ci` workflow.
- [x] Runtime build.
- [x] Strict TypeScript typecheck.
- [x] Automated tests.
- [x] Cross-platform CI on Ubuntu and Windows.
- [x] PR #9 CI #192 green on both platforms.
- [x] PR #10 CI #194 green on both platforms.

### First Connector Target ✅

- [x] Primary target selected: **YemenSoft Motakamel Plus ERP**.
- [x] Decision remains conditional on obtaining valid evidence for an exact product/version/schema.
- [x] Do not build generic `YemenSoftConnector`.
- [x] Do not treat AlMuhaseb1/Access schema as a substitute for Motakamel Plus.
- [x] Real `EFA6_EDU` educational package obtained and installed in an isolated Windows VM.
- [x] Official provisioning reproduced and completed; Motakamel reaches its normal login screen.
- [x] Pre-login path `GL.exe → YsEDU → FMMA → Multi_Lang` proven.
- [x] `FMMA` rejected as an assumed connector identity because it is a privileged `sysadmin`/`dbcreator` login.

### Next immediate gate: Motakamel Plus Evidence Acquisition ⏳

Before connector coding, produce:

- [ ] System and Version Profile — `PARTIAL`: product/install/OS/SQL/pre-login profile proven; modules, customization, and schema version unresolved.
- [ ] Read-only Access & Isolation Record — `PARTIAL`: disposable isolation proven; separate least-privilege read-only identity and DB enforcement not yet proven.
- [ ] Source Schema Inventory.
- [ ] Mapping Evidence Table.
- [ ] Reconciliation Baseline.
- [ ] Unsupported / Unresolved Semantics List — `PARTIAL`.
- [ ] Dataset Size & Performance Profile — `PARTIAL`: engine/database baseline only.
- [ ] Exact V1 Connector Scope Decision — `PARTIAL`: target retained; exact supported semantics unresolved.

Evidence acquisition should determine:

- [ ] Exact installer/product version/build.
- [ ] SQL Server version/edition/instance/database.
- [ ] Compatibility level + collation + authentication mode.
- [ ] DB-enforced read-only principal/grants/session options.
- [ ] snapshot/isolation behavior under concurrent writes.
- [ ] tables/columns/types/nullability.
- [ ] PK/FK/indexes/views/computed fields.
- [ ] Products / Inventory / Customers / Sales relationships.
- [ ] branch/warehouse/currency/UOM structures if actually present.
- [ ] document status/type dictionaries.
- [ ] returns/cancellations/sign conventions.
- [ ] local/fiscal timezone semantics.
- [ ] source row counts and representative totals.
- [ ] official reports/golden records for reconciliation.
- [ ] largest tables, DB size, history range, invoice-line distribution, representative query durations.

### Evidence-driven Foundation Changes ⏳

Only after Motakamel evidence:

- [ ] Add smallest necessary Canonical Model delta, if any.
- [ ] Define deterministic source timezone policy.
- [ ] Define Motakamel-specific snapshot identity strategy.
- [ ] Define page/chunk sizes from observed indexes/data.
- [ ] Adjust Query/Insight semantics only where source evidence requires it.
- [ ] Add optimized query path only if measurements prove the current path insufficient.

Do **not** pre-add warehouse/status/returns/tax/UOM/branch fields just because they are common ERP concepts.

### MotakamelPlusConnector Implementation ⏳

Connector is not done until:

- [ ] Supported product/schema version is explicit.
- [ ] Read-only enforcement is proven outside connector metadata.
- [ ] SQL Server-specific isolation behavior is tested under concurrent writes.
- [ ] Every emitted canonical field has mapping evidence.
- [ ] Unresolved critical semantics = zero.
- [ ] Contract conformance succeeds exhaustively.
- [ ] Reconciliation counts/totals match or every difference is explicitly justified.
- [ ] Unsupported cases fail or are excluded explicitly.
- [ ] Import -> SQLite -> Application Service -> Query/Insights succeeds end-to-end.
- [ ] Cancellation/cleanup/restart behavior is proven.
- [ ] Windows handle lifecycle is proven.
- [ ] Representative runtime/memory stays within agreed budgets.
- [ ] No accidental N+1/unbounded child allocation.
- [ ] No source mutation required for normal V1 operation.

### Connector Readiness model

For the first market connector, distinguish conceptually:

1. **Contract Conformance** — generic test-kit level.
2. **Semantic Reconciliation** — system/version/dataset-specific evidence.
3. **Operational Qualification** — permissions, isolation, cancellation, Windows lifecycle, performance/resource behavior.

Do not create three generic packages/APIs just to mirror these labels.

### Before First Pilot ⏳

- [ ] Clarify test-kit/report terminology so contract `accepted` is not mistaken for production-ready.
- [ ] Completed semantic reconciliation.
- [ ] Cancellation/deadline behavior for long operations.
- [ ] UI responsiveness/non-blocking verification.
- [ ] Snapshot retention/disk policy OR disable unbounded recurring imports.
- [ ] Storage schema-too-new fail-fast guard.
- [ ] Local cache/config/audit backup/restore procedure.
- [ ] Secure credentials/config handling.
- [ ] Packaging + clean-machine install verification.
- [ ] Recovery after interrupted import/restart.
- [ ] Representative performance qualification.
- [ ] Required business questions proven correct on Motakamel data.
- [ ] Branch/release protection appropriate for pilot/release.

### Demo surface بعد ثبات connector الحقيقي

- [ ] Basic Reporting فوق Application Service.
- [ ] Arabic query/search experience فوق Application Service.
- [ ] Local Windows application shell / UI بسيطة قابلة للعرض.
- [ ] End-to-end demo على Motakamel/legacy data حقيقية.
- [ ] Packaging/installability للعرض المحلي على Windows.
- [ ] مراجعة V1 كاملة قبل إعلان Demo-ready.

### حدود V1 التي لا نوسعها الآن

- Read-only toward customer legacy systems.
- Offline-first/local operation.
- Connector سوقي حقيقي واحد في البداية.
- لا Voice.
- لا WhatsApp.
- لا unrestricted write actions.
- لا Multi-industry implementation.
- لا LAN/multi-process assumption فوق SQLite الحالية.
- لا Generic SQL Schema Inspector.
- لا Universal SQL Connector.
- لا AI semantic mapping قبل evidence من النظام الأول.
- لا Generic Mapping DSL قبل repeated integration evidence.

### المسار المعماري الرسمي

`UI / Reports / future AI Planner -> Application Service -> pinned Read Scope -> Query/Insight Engines -> SnapshotReader -> LocalStore`

مسار ingest:

`Legacy ERP -> System-specific read-only Connector -> Import Orchestrator -> LocalStore`

## V2 — Mapping Separation

**NOT STARTED — intentionally deferred until evidence from first real market integration.**

- فصل mapping فقط بعد رؤية ما يتكرر فعليًا.
- جعل mapping artifacts قابلة للاختبار وإعادة الاستخدام عند وجود evidence.
- compatibility/version handling مبني على أكثر من installation/version.

## V3 — Generic SQL Schema Inspector

**NOT STARTED.**

- tables / columns / relationships / data types.
- safe metadata collection.
- connector diagnostics.
- لا يبدأ قبل المعرفة المكتسبة من V1/V2.

## V4 — AI-assisted Semantic Mapping

**NOT STARTED.**

- semantic suggestions.
- confidence/human confirmation.
- deterministic validation remains authoritative.

## V5 — Capability Detection

**NOT STARTED.**

- Business Capability Map.
- capability activation from proven schema/semantics.

## V6 — Industry Packs

**NOT STARTED.**

- Industry-specific actions/analytics/views/rules.
- Core sector-agnostic قدر الإمكان، specialization evidence-driven.

## ما بعد إثبات Read-only Foundation

Controlled Actions وOffline Agent جزء من الرؤية لاحقًا:

`Typed Action -> Validation -> Permission/Policy -> Preview -> Approval -> Deterministic Execution -> Audit`

AI لا يصبح execution authority.

## قاعدة التنفيذ

**Implement first, abstract second.**

الخطوة التالية الوحيدة هي إكمال **Read-only Access & Isolation Record** في disposable Motakamel VM بهوية SQL منفصلة بأقل الصلاحيات. لا يبدأ schema mapping أو connector coding أو abstraction عامة قبل إغلاق هذا الـgate.
