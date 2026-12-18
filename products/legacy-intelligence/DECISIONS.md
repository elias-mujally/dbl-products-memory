# Legacy Intelligence — Decisions

## EDP-001 · سياسة التفويض الهندسي · 18 ديسمبر 2026

اعتمد المالك في DBL-LI-M001 مسؤولية المهندس عن النتيجة، مع حرية ترتيب المسارات المستقلة ومعالجة العيوب المرتبطة بالمهمة. يجمع العمل بين الفحص والتنفيذ والاختبار والتوثيق، ويحفظ الأدلة والقدرة على التراجع والاستعادة. لا يتوقف مسار مستقل بسبب عائق في مسار آخر. لا تُخفى الإخفاقات ولا تُخفض معايير القبول.

يشمل التفويض إدارة الفروع والالتزامات وطلبات الدمج والنشر والدمج الآمن بعد مراجعة النطاق والفحوص ضمن المهمة المحددة. يُرفع للمالك القرار الاستراتيجي، أو الإجراء غير القابل للاستعادة، أو الخطر الجوهري خارج التفويض، أو الوصول الحساس والنظم الحقيقية، أو التكلفة. لا يمتد التفويض تلقائيًا لجولة حية أو إطلاق. [تطبيق WMP-001 وحدود BRP-001](engineering/m001-20261218/README.md).

## شرط الإطلاق التجاري · قرار المالك في PCMR-001 §7 بتاريخ 15 ديسمبر 2026

يجب إثبات دعم نظام ERP ثانٍ من شركة مختلفة لاختبار استقلال النواة عن المتكامل بلس. أفاد المالك بتوفر نظام ببيانات قابلة للتجربة. يلزم لاحقًا تحديد نطاق الإثبات وإجازة الوصول وتقديم دليل على إعادة استخدام العقود المشتركة. لا يُضاف ذلك إلى قبول 5B.2، ولا يُفوض استكشاف النظام أو بناء موصل أو إطار عام. يبقى ADR-001 لنقل SQL ساريًا.

## قرار المالك — 18 ديسمبر 2026 — إغلاق PCMR-002

اعتمد المالك بصفته أمين الأدلة [الحفظ المشفّر والاستعادة المستقلة](engineering/pcmr-002-20261218/README.md) وفق BRP-001، مع الاستثناءات الموثقة. تظل نسخة USB أوسع نطاقًا من كبسولة CRC-001 السحابية. لا يُحتسب التجهيز المحلي نسخة مستقلة، ولا يُستنتج من قبول الكبسولة إذن برفع مواد إضافية.

## قرارات التنفيذ المؤهلة في Wave 5B.1

يسجل [التأهيل والتسليم](engineering/wave5b1-20261203/OPERATIONS_AND_HANDOFF.md) حدود المحرك المثبتة، وإعادة استخدام بايتات Native في الترقية، وعزل حالة المستخدم وصلاحيات المراقب، مع البدائل المستبعدة وأسبابها. يبقى [ADR-001](DECISIONS/ADR-001-SQL-SERVER-DUAL-TRANSPORT.md) مرجع النقل، وتبقى موافقات التشغيل والنشر مستقلة عن هذا التوثيق.

## قرار المالك — 2026-11-29

هدف الإصدار التجاري الأول Desktop مباشر إلى Motakamel Plus مع حفظ محلي، والاستيراد الملفي قدرة إضافية. حافظ على المعمارية الحالية و[ADR-001](DECISIONS/ADR-001-SQL-SERVER-DUAL-TRANSPORT.md). اعتماد اتجاه الحفظ لا يغيّر حد المعاينة الجزئية ولا يجيز تطوير الرحلة المؤجلة في الموجات 1–3. آخر حالة تنفيذ وأدلتها في [الحالة الحالية](CURRENT_STATUS.md) و[تسلسل PKI وTLS وNative](engineering/post-audit-20261129/EXECUTION_EVIDENCE.md). قسم 16 نوفمبر أدناه سجل مرحلي.

## سجل نطاق القرارات — 2026-11-16

التصنيفات وأصل الأدلة في [سجل التدقيق](engineering/memory-consolidation-20261116/README.md)، والتسلسل في [PROGRESS_HISTORY](PROGRESS_HISTORY.md). هذا توحيد لقرارات المالك السابقة، ولا يمنح صلاحيات جديدة:

| القرار | الحالة والنطاق |
|---|---|
| Shared Memory + TCP/IP | **DECIDED:** [ADR-001](DECISIONS/ADR-001-SQL-SERVER-DUAL-TRANSPORT.md)، 15 نوفمبر. تشغيل على الجهاز نفسه أو عبر endpoint TCP معتمد، مع pipeline واحد. لا fallback بعد فشل أمني، ولا إطار موصلات عام دون حاجة مثبتة. التنفيذ المحلي لا يثبت النشر أو التأهيل الإنتاجي. |
| READ_WRITE مع حساب محدود | **VERIFIED، كود وتنفيذ على المضيف:** شرط READ_ONLY في frozen ItemA profile خاص بتأهيل ذلك المصدر، وليس متطلبًا عامًا للمحرك أو SQL Server. تجربة Catalog المحدودة قرأت من READ_WRITE بصلاحيات عمودين. يبقى ملف المصدر المجمد مقيدًا، مع حفظ حراس الهوية و TLS والصلاحيات والاتساق. كل مصدر إضافي يحتاج تأهيلًا مستقلًا. |
| VM-only PKI | **DECIDED:** المادة التشغيلية داخل V1، دون VM أو CA خارجية أو AD CS؛ CA لمدة 180 يومًا، و leaf مخططة لمدة 90 يومًا. **SUPERSEDED للمقترحات فقط:** مدة CA لسنة و leaf لثلاثين يومًا، ومقترح ثقة CurrentUser حيث يختلف عن الخطة الأحدث. لم تُصدر leaf ولم تُثبت CA في Root داخل V1. |
| إصدار CA واحدة ثم التوقف | **DECIDED + VERIFIED:** تفويض v2 محدد بالبصمات و baseline و RunId جديد؛ نجح استدعاء واحد واجتازت CA معايير القبول. انتهى التفويض عند قبول CA؛ لا إذن ضمني لمرحلة leaf أو Root أو SQL أو TLS أو إعادة الإصدار. [السجل](engineering/self-contained-lab/PKI_PHASE1_20261116.md). |
| حفظ CA القديمة والنقطة القائمة | **DECIDED + VERIFIED:** لا حذف أو تعديل أو إعادة استخدام للمفتاح القديم، ولا إجراء على checkpoint. أقر المالك أن نقطة ما قبل PKI لا تحفظ الشهادتين عند الاستعادة. لم يُختبر restore ولا يوجد إذن بتنفيذه. |
| مقارنة zone | **VERIFIED، تصحيح v2 المعتمد:** مقارنة id نصيًا بترتيب ordinal، و baseMinutes عدديًا، و dst بوصفها Boolean، مع رفض المفقود وغير الصالح. **SUPERSEDED:** مقارنة JSON النصية التي أغفلت تكافؤ 180 و 180.0؛ لم يتغير الوقت ولم تُقبل فروق حقيقية. |
| تسجيل هوية CA العامة في الذاكرة | **DECIDED في مهمة التوحيد الحالية:** تسجيل thumbprint و serial و DER-SHA256 كما طلب المالك صراحة. يتجاوز هذا منع البصمات التشغيلية في خطة 2 نوفمبر لهذه البيانات العامة وحدها. لا شهادات أو PFX أو مفاتيح أو أسرار أو سجلات أعمال خام، ولا commit أو push ضمن المهمة. |

تبقى رؤية المنتج وقرارات SQL القديمة على المضيف محفوظة في نطاقها التاريخي. قبول CA داخل V1 لا ينقل ثقة المضيف أو تفويضاته إلى الضيف. الفقرات الأقدم التالية سجل تاريخي؛ النتيجة اللاحقة لا تمحو الفشل الأصلي.


## Approved dual SQL Server transport architecture — 2026-11-15

Owner-approved product decision: [ADR-001 — Shared Memory and TCP/IP](DECISIONS/ADR-001-SQL-SERVER-DUAL-TRANSPORT.md). Local Windows and authorized TCP deployments share Canonical/SQLite/Audit/Application Service/Workspace; preserve TCP, provenance and history, with no security-failure fallback or new generalized framework. Limited Shared Memory development is separate from live qualification, deployment and infrastructure approvals. Earlier laboratory-only decisions below retain their historical scope.

## الحالة الحالية المزامنة — 2026-10-14

قرار مزامنة من الواقع المدمج: preserve qualified historical balance separately from one inbound event؛ unknown outbound ليس صفرًا؛ draft5 لا يثبت32. Canonical2.1/Product v4 محفوظان؛ PR17 observation1.1.0 دون migration جديدة. هذه خلاصة القرارات المنفذة في PRs، لا تغيير product vision أو تفويض live execution.

[الحالة والقبول والمخاطر](MERGED_STATE_2026-10-14.md) · [PRs/milestones/evidence](EVIDENCE_REGISTER_2026-10-14.md) · [NEXT](OUTBOUND_EVIDENCE_DISCOVERY_001_PLAN.md) · [تدقيق الملفات](MEMORY_AUDIT_2026-10-14.md)

## السياق السابق المحفوظ — historical, superseded where inconsistent

الفقرات التالية تعكس زمن تدوينها، حتى حيث تقول «أحدث» أو «التالي» أو STOP. لا تتجاوز الحالة الحالية أعلاه؛ فشل SQL/identity السابق لم يُعَد تصنيفه.

## Bounded laboratory security decision — 2026-10-11

Owner approved [one current YSEDU Leaf acceptance](DBL_LAB_LEAF_ACCEPTANCE_001_2026-10-11.md) on DESKTOP-8QRQT7R with a separately recorded CRL/OCSP UNKNOWN assurance gap. This supersedes the old maintenance helper's positive-revocation retention condition for this experiment only, not product/production TLS policy. Signature, trusted chain, current validity, ServerAuth and hostname validation remain mandatory; no Windows policy change or certreq/TLS validation bypass. One exact public CA addition to LocalMachine Root grants acknowledged machine-wide trust. Actual owner-admin acceptance PASSED at 22:53+03, one certreq call/exit0, exact Root retained, original key linked and matching pending request consumed; the attempt is spent. Independent read-only verification matched local evidence and machine stores, with SQL still running/unbound. SQL binding/restart/live login/import are not authorized by this decision. UNKNOWN is never PASSED/not-revoked; actual errors and unexplained partial state are STOP, and any later action needs separate approval.

## Accepted strategic and architectural decisions

1. Do not build a full ERP first.
2. Do not treat Offline + Arabic + AI as the primary moat.
3. Use local-first/offline operation as a baseline requirement for the initial market.
4. Target existing legacy/local systems instead of forcing migration.
5. Prefer wholesalers/distributors over tiny shops as the first ICP unless field evidence changes this.
6. Start read-only.
7. Start with one real legacy system.
8. Do not allow unrestricted LLM writes to customer databases.
9. Use typed actions, deterministic validation, permissions, preview, approval, execution, and audit for future write/control layers.
10. Treat connector knowledge and business semantics as strategic assets.
11. Keep cloud optional for core local operation.
12. Move toward full replacement only if customer behavior pulls the product there.
13. Keep the long-term product sector-agnostic at the core while using narrow vertical Industry Packs.
14. Build reusable abstractions only after repeated evidence from real integrations.
15. Long-term objective: a Universal Legacy Intelligence Runtime that can inspect, map, understand, and activate capabilities for smaller systems with human confirmation where confidence is insufficient.
16. The Agent must remain usable offline even without AI by providing a deterministic library of ready-made parameterized commands.
17. AI is an optional intent/analysis layer, not the execution authority. The deterministic Agent executes structured actions.
18. Commands can expose editable parameters such as quantity, date range, branch, warehouse, supplier, customer, threshold, product selection, output format, and print destination.
19. Every executable action must have a sensitivity/risk level, with approval requirements determined by both action type and context.
20. Read and report-generation actions can be low-risk; purchase requests and higher-impact operations require explicit employee confirmation or authorized approval.
21. High-value or sensitive actions may require multiple approvals. The Policy Engine, not the AI model, determines whether execution is allowed.
22. Future Agent functionality is intended to be sold as a subscription, not as a perpetual entitlement bundled permanently with the base product.
23. Offline subscriptions should support locally verifiable signed entitlements/licenses with expiry and feature flags so customers do not need permanent internet access.
24. Keep V1 read-only toward customer legacy systems. Controlled actions and Agent execution are later layers, not a reason to expand V1 scope prematurely.
25. Keep SQLite as the V1 local store unless real workload evidence disproves it; do not replace it preemptively.
26. Keep the Application Service as the normal upper-layer read boundary; normal UI/report/future-AI reads do not bypass it.
27. Keep pinned read scopes because multi-query reports/pagination must remain snapshot-consistent.
28. Keep no-free-form-SQL as a core safety rule; future AI may produce typed plans/actions, not arbitrary SQL execution authority.
29. Treat source database isolation semantics as connector/database-specific evidence, never as a portable SQL assumption.
30. Treat exact decimal and currency-bound Money semantics as non-negotiable financial invariants; no implicit FX.
31. Closed-world canonical validation means persisted canonical objects must reject unknown fields rather than silently drop them. PR #10 enforces this with exact-key validation.
32. Do not expand the Canonical Model using generic ERP expectations alone. Add the smallest field/semantic delta only when a real integration proves it necessary.
33. Contract conformance is not equivalent to business/accounting correctness or production readiness.
34. For a real connector, readiness must be established conceptually across three evidence dimensions: Contract Conformance, Semantic Reconciliation, and Operational Qualification.
35. Do not turn those three readiness dimensions into a generic orchestration framework or multiple packages before real evidence requires it.
36. Semantic reconciliation for each connector/version must be system-specific and evidence-based: mapping sources, joins, filters, statuses, returns/cancellations, sign conventions, currencies, timezone, null/default policies, exclusions, source counts/totals, and traceable golden records.
37. Connector test-kit `accepted` should be understood as acceptance at the contract-conformance gate, not by itself as production readiness.
38. Evidence Acquisition may proceed before every pre-pilot hardening task; do not delay schema/sample discovery for unrelated cleanup.
39. The only foundation defect identified as independent enough to fix before Motakamel evidence was canonical silent field loss; it was fixed in PR #10.
40. Do not proactively fix or redesign reference-only performance patterns unless they directly affect the first market connector or measurements prove a need.
41. Resource budgets, source paging/chunking, snapshot identity, incremental strategy, retention, query optimization, and Arabic normalization should be decided from representative Motakamel data/use cases, not guessed in advance.
42. Before the first pilot, long operations must have a clear cancellation/deadline story, UI responsiveness must be verified, and unbounded recurring full-history imports must be prevented by retention/disk policy or by keeping imports manual/bounded.
43. First Connector Target is currently **YemenSoft Motakamel Plus ERP**, conditional on obtaining evidence for an exact product/version/schema and feasible read-only access.
44. Do not build a generic `YemenSoftConnector`. The first adapter is Motakamel Plus system/version-specific.
45. Do not treat old YemenSoft Access products or Motakamel variants as schema substitutes for Motakamel Plus. Cross-product similarities are evidence only after direct verification.
46. Before Motakamel connector coding, produce a System/Version Profile, Read-only & Isolation Record, Source Schema Inventory, Mapping Evidence Table, Reconciliation Baseline, Unsupported/Unresolved Semantics List, Dataset Size & Performance Profile, and Exact V1 Connector Scope Decision.
47. Generic Mapping DSL, automatic schema inspector, universal SQL dialect layer, AI semantic mapping, generic incremental framework, generic query pushdown, package consolidation, and Audit redesign remain explicitly deferred until evidence justifies them.
48. The independent architecture review of 2026-08-25 is accepted as a directional checkpoint: **targeted fixes, not re-architecture**.
49. Motakamel Plus remains the **Primary First Connector Target** after direct installation/provisioning evidence; AlMuhaseb1 remains an acquisition/evidence lab and is not a replacement target or schema proxy.
50. `FMMA` must not be assumed to be a suitable DBL connector identity. It is an application SQL login with proven `sysadmin` and `dbcreator` membership; connector access requires a separately proven least-privilege, database-enforced read-only identity.
51. Successful Motakamel provisioning and arrival at the normal login screen establish system reachability, not connector readiness. The eight evidence artifacts remain authoritative gates; do not change the Canonical Model or begin Motakamel connector coding until the relevant evidence justifies it.
52. The 2026-09-02 lab experiment qualifies a frozen single-EFA12026 official backup/restore image for consistent bounded reads. Treat a customer/DBA-provided backup plus independently prepared read-only store as a real offline/fallback candidate, not default production adoption or permission for DBL to administer the customer SQL instance. Reader authority remains separate from backup/restore preparation; FMMA remains unsuitable. V1 database/dependency scope, multi-database consistency, representative performance, security and retention remain gates; Source Schema Inventory is still NOT STARTED as of this qualification.
53. The 2026-09-03 minimum Motakamel V1 semantic scope is customers/products/inventory/sales/returns, with correct identity, eligibility, currency, amounts, quantity/direction and relationships; full payment-channel labels, GL export and UI dictionaries are not prerequisites. Preserve raw payment discriminators where source keys/grouping need them. Multi_Lang is OPTIONAL for this minimum, not globally unnecessary: no indispensable required-code binding to S_FLAGS is proven. EFA12026-alone sufficiency still requires targeted Golden Dataset; do not expand grants/backups or claim connector readiness. Bills.Bill_Type != journal.doc_type dictionary unless independently proven. See `MOTAKAMEL_PLUS_V1_SEMANTIC_SCOPE_2026-09-03.md`; no Canonical Model or Connector change is authorized by this decision.
