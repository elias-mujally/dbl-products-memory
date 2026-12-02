# Wave 5A — التأهيل التشغيلي والدمج

**WAVE 5A MERGED AND VERIFIED — LAB QUALIFICATION RECORDED.**

## الأساس المدمج والحزمة

- دُمج [PR #53](https://github.com/elias-mujally/dbl-legacy-intelligence/pull/53) في [de82b403d95ff94b83fbae8b1c44bda8813e5979](https://github.com/elias-mujally/dbl-legacy-intelligence/commit/de82b403d95ff94b83fbae8b1c44bda8813e5979) من الأساس 271735e760206d716a6b24f8b5bce8bb7f426732. اقتصر طلب المنتج على 13 ملفًا، وشمل commit التأهيل 5b4066a8a20bc6419750cd4a8a926d493bf2d704 وcommit إصلاح الاختبار c106afa65584c8ad72e9d9e31909638be98d15a0.
- شجرة مصدر بناء المرشح v3 في Git هي 1426deeaabd0d00cf25011dbd88d681be46b3057 بعد تسوية نهايات الأسطر. شجرة الدمج 96a6a976d957b923e8f7b1ca8951b6f56879462c. طابق 569 من 571 مسارًا بيانات المصدر المجمد. اقتصر الفرق على اختبار C# الاصطناعي ومشغله في Node، ولم يدخل أيٌّ منهما الأرشيف أو قائمة مصادر بناء الـEXE. اختُبرت حزمة v3 المثبتة بالبصمة في المختبر.
- SHA-256 لحزمة ZIP ‏de77bde2d4920d6c0ccac4bc67735187c1b727858fe81e046add7d522ee6e0b9.
- SHA-256 للـManifest ‏9ce708f3206833cbecc29080ab89b680402dd5de4d540fe519ae734ac31d8495. تحقق فحص الأرشيف من 8,845 مدخلًا، منها 8,844 ملفًا يثبتها Manifest.
- SHA-256 لبيان المصدر المجمد ‏4de37c25f793a274a8e139445330007f8cabc4ebb802a2213267bf38d8736835.
- SHA-256 لإيصال البناء ‏2aa9e55742b4ab9b09b8520cb81ee842d75a4c6f7743de146869c91cc2e43b1b.

## التحقق

| البيئة | النتيجة | حدود الإثبات |
|---|---|---|
| الانحدار المحلي | 1,197 PASS / 75 SKIP / 0 FAIL. نجح البناء وTypecheck ومراجعة المعمارية. | اختبارات مساحات العمل Offline. |
| المرشح v3 محليًا | Native ‏7/7، وPreview Native ‏4/4، وComplete Native ‏3/3، بما فيها 22 حالة C# اصطناعية. Electron Direct ‏10/10 وPreview ‏11/11. | تحققت عقود Electron والمساعد والشروط الأمنية بأدلة اصطناعية. |
| GitHub قبل الدمج | نجح التحقق على Windows وUbuntu، ونجحت Architecture Watch ومصفوفات D3 على النظامين. | شملت خطوات Windows تشغيل Native Offline. [CI على رأس PR](https://github.com/elias-mujally/dbl-legacy-intelligence/actions/runs/46435659496) |
| GitHub بعد الدمج | نجحت المحاولة الثالثة على Windows وUbuntu على commit الدمج نفسه. | نجحت اختبارات Native Offline على Windows وتكرارات الانحدار في CI. [CI على main](https://github.com/elias-mujally/dbl-legacy-intelligence/actions/runs/46437034866/attempts/3) |
| التأهيل الحي السابق | PASS للمحاولة 51b6792ccf364f5c81ed513e4a70a74e على الحزمة الجانبية v3. | إقلاع داخل الضيف ثم اتصال فعلي بالمصدر المصرح به. جولة المختبر سابقة لعملية الدمج. |

فشل فحص Native Complete في [أول تشغيل لطلب الدمج](https://github.com/elias-mujally/dbl-legacy-intelligence/actions/runs/46434154285) عندما خرجت عملية الاختبار دون تقرير. أعاد اختبار محلي بمسار TEMP طويل إنتاج العطل. ثبّت إصلاح الاختبار مالك ملف القرار الاصطناعي وACL صراحةً، وقصّر اسم المجلد، ومنع إخفاء فشل العملية بخطأ تحليل JSON. نجح الاختبار المحلي بعد التصحيح بالحالات الـ22 نفسها، وتحققت بوابات GitHub مجددًا على الرأس المصحح.

منع GitHub فحصَي Windows وUbuntu بعد الدمج قبل بدء أي خطوة بسبب الفوترة في [المحاولة الأولى](https://github.com/elias-mujally/dbl-legacy-intelligence/actions/runs/46437034866/attempts/1) و[المحاولة الثانية](https://github.com/elias-mujally/dbl-legacy-intelligence/actions/runs/46437034866/attempts/2). أُعيد تشغيل الفحص على commit الدمج نفسه بعد إزالة العائق.

## ما ثبت حيًا

- **VERIFIED LAB، DBL-AUD-001.** عرض Electron خمسة أصناف في Preview جزئية دون إضافة لقطة دائمة. تحقق مسار الاقتناء الكامل والتحديث من أن كل نتيجة تضم جميع الأصناف الخمسة في نطاق المختبر المصرّح به. حُفظت لقطتان مقبولتان ورأس واحد وحدثا قبول في SQLite. أعيد فتح الرأس أثناء توقف SQL بنفس البصمة. فشل تحديث مقصود أثناء توقف SQL، فبقي الرأس واللقطات دون تغيير وأُلغي الطلب.
- **VERIFIED LAB، DBL-AUD-003.** طابق مراقب مستقل ثلاث جلسات فعلية لقارئ المنتج مع معرفات الاقتناء. رصد Shared Memory ومصادقة SQL و`encrypt_option=TRUE` قبل قراءة الأعمال. تحقّق من التراجع داخل الجلسات ثم انتهائها. تطابقت معرّفات جلسات الاقتناء الكامل مع سجلي القبول. رُبطت المعاينة بجولتها الوحيدة وعدد الصفوف، ولها معرّف واجهة مستقل عن معرّف جلسة Native. استُخدم مساعد Native في وضع التأهيل الصريح، مع شروط SqlClient الصارمة.
- **PARTIAL، DBL-AUD-015 وDBL-AUD-016.** تحققت الميتاداتا وبصمة التسجيل في الجولة المثبتة. تبقى حالات الاستعادة أو الاستنساخ ذات المؤشرات المطابقة خارج الإثبات الحي. حفظت إيصالات 5A التمييز بين الجلسات، وما زال مصدر إيصال FAILED التاريخي **NOT VERIFIED**.
- **DEFERRED، DBL-AUD-002.** يحتاج التوقيع والتوزيع وحماية الحالة والنسخ الاحتياطي إلى تأهيل مستقل. الحزمة v3 غير موقعة، وSQLite في هذا الإصدار غير مشفرة. يبقى إصدار TLS والتعمية والإبطال والأداء عند أحجام كبيرة **NOT VERIFIED**.
- أعيدت SQL إلى Stopped وحُفظت إعدادات TLS وصلاحيات القارئ والتطبيق المثبت ونقاط الاستعادة في الجولة المؤهلة. لم تبدأ 5B.

## الأدلة المحلية

تُحفظ الأدلة في `outputs/wave5a-live-qualification-20261130`، ويثبت `EVIDENCE_INDEX.json` بصماتها. يحفظ `REPORT_AR.md` توقيت المحاولات السابقة ونتائجها وحدود القياس.

| الدليل | SHA-256 |
|---|---|
| `retry-v5/51b6792ccf364f5c81ed513e4a70a74e/LIVE_RESULT.json` | `c990e68b2e94731ff45c338e4a7620a6054c3c334ca5485f57843f354104f545` |
| `retry-v5/51b6792ccf364f5c81ed513e4a70a74e/PRESERVATION.json` | `8e10cd6715688babdfd23bcd2ad069983c24c21cb65b08e6f65b70430810426e` |

[الحالة الرسمية](../../CURRENT_STATUS.md) · [مرجع الموجة الرابعة](../direct-catalog-wave4-20261130/STABILIZATION.md)
