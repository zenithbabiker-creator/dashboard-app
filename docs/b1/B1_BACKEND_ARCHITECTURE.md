# المرحلة B1 — معمارية الخادم المركزي (Backend Architecture)
## مشروع App-Agri-tech — نظام الإنذار المبكر عن أمراض البطاطس والإجهادات النباتية في السودان

| البند | القيمة |
| :--- | :--- |
| **المرحلة** | `B1` — Backend Architecture & API Contract Design (تصميم وتوثيق فقط — لا برمجة ولا migrations ولا endpoints) |
| **حالة الاعتماد** | **`PROPOSED` / `REQUIRES OWNER APPROVAL`** — لا يُعد هذا التصميم معتمداً من صاحب المشروع أو Dashboard أو Android |
| **المرجع المقروء فعلياً** | وثائق Dashboard `D0.2` داخل `docs/*.md` (للقراءة فقط — لم تُعدَّل) |
| **مرجع مفقود حرج** | **تقرير تدقيق Android غير مرفق وغير موجود في مساحة العمل** — جميع افتراضات تكامل Android مصنَّفة **`UNRESOLVED`** |

---

## 1. مفتاح التصنيف الإلزامي للقرارات

- **`VERIFIED`:** حقيقة متحقَّق منها مباشرة من وثائق Dashboard `D0.2` الموجودة في مساحة العمل أو من قيود صاحب المشروع الصريحة. *(لا يُستخدم لوصف أي حقيقة في مستودع Android أو كود Backend غير موجود).*
- **`PROPOSED`:** اقتراح تصميمي من مرحلة `B1` للمراجعة والمناقشة.
- **`UNRESOLVED`:** بند لا يمكن حسمه حالياً لغياب مدخلات خارجية (خصوصاً **تقرير تدقيق Android** أو المعجم العلمي).
- **`REQUIRES OWNER APPROVAL`:** قرار حوكمة/أمان/سياسة/تكلفة يتطلب موافقة صريحة من صاحب المشروع قبل بدء التنفيذ.

---

## 2. المبادئ المعمارية الحاكمة

| المعرّف | القرار / القيد | التصنيف | المصدر / المبرر |
| :--- | :--- | :---: | :--- |
| `BA-01` | الخادم المركزي هو **المصدر الوحيد للحقيقة** (`Single Source of Truth`)؛ لا اتصال مباشر من المتصفح أو الهاتف بقاعدة البيانات أو `Object Storage` | `VERIFIED` | قيود المشروع و`INV-01` في `D0.2` |
| `BA-02` | منع استخدام `Firebase` أو `Firestore`؛ اعتماد `PostgreSQL + PostGIS` و`Object Storage` خاص | `VERIFIED` | قيود المشروع و`INV-08` في `D0.2` |
| `BA-03` | الفصل الصارم بين الصلاحية الإدارية (`SUPER_ADMIN`/`ADMIN`) والسلطة العلمية الحصرية (`AGRI_EXPERT` باعتماد `ACTIVE`) | `VERIFIED` | `INV-02` في `D0.2` |
| `BA-04` | تسجيل العلاج لا يُثبت التشخيص، وتوقعات `AI` لا تمثّل تشخيصاً مؤكداً (`isConfirmedDiagnosis = false` ثابت خادمياً) | `VERIFIED` | `INV-03`, `INV-07` في `D0.2` |
| `BA-05` | السجلات التاريخية غير قابلة للمحو (`Append-Only` لـ `AuditLogEntry`, `ExpertReview`, `VisitRevision`, `FarmBoundaryVersion`) | `VERIFIED` | `INV-04` و`SEC-007` في `D0.2` |
| `BA-06` | الحد الأقصى التعاقدي **6 صور لكل زيارة** (المعالجة النهائية للصور الزائدة `7+` مفتوحة) | `VERIFIED` (الحد) / `UNRESOLVED` (آلية `7+`) | `INV-05` و`UDD-008` |
| `BA-07` | نمط معماري **Modular Monolith** (تطبيق خادمي واحد مقسّم لوحدات نطاق معزولة بوضوح) بدلاً من Microservices في الإصدار الأول | `PROPOSED` / `REQUIRES OWNER APPROVAL` | يقلل التعقيد التشغيلي ويضمن معاملات DB ذرّية (`ACID`) للدمج والمراجعات والتدقيق في فريق صغير |
| `BA-08` | عزل كامل للخادم عن تبعيات قالب البدء الموجودة في مستودع Dashboard (`express`, `@google/genai`, `metadata.json`) | `VERIFIED` (رصد القالب) / `REQUIRES OWNER APPROVAL` (`UDD-023`) | يجب ألا يتحول مستودع Dashboard إلى خادم مركزي بديل |

---

## 3. تقييم خيارات المكدس التقني للخادم المركزي (`PROPOSED` / `REQUIRES OWNER APPROVAL`)

لم يُحسم مكدس Backend بعد؛ يوضّح الجدول التالي مقارنة مهنية دون فرض اختيار نهائي:

| الخيار | المزايا | العيوب / المخاطر | الحكم المقترح |
| :--- | :--- | :--- | :--- |
| **`Node.js + TypeScript` (`Fastify` أو `NestJS`)** | توحيد اللغة مع Dashboard (توليد عميل `OpenAPI` وأنواع مشتركة)، أداء I/O ممتاز لرفع الصور وعمليات `REST/JSON`، دعم قوي لمكتبات `S3` و`OIDC` و`PostgreSQL` | أضعف من `Python` في معالجة صور الأقمار الصناعية (`Sentinel-1/2`) وتشغيل نماذج `ML` محلياً — يتطلب خدمة/Worker منفصلة للعلم مستقبلاً | **`PROPOSED` — مناسب جداً لطبقة `Core API`** |
| **`Python + FastAPI`** | ممتاز لتكامل البيانات العلمية (`Sentinel`, `rasterio`, `GDAL`, `PyTorch`) مستقبلاً وتوليد `OpenAPI` آلياً من `Pydantic` | فصل لغة التطوير عن فريق الويب، وإدارة `async` + `ORM`/GIS تتطلب انضباطاً | **`PROPOSED` — بديل قوي أو مناسب كـ Scientific Worker لاحقاً** |
| **`Go`** | أداء عالٍ واستهلاك ذاكرة منخفض وتوزيع ثنائي بسيط | منظومة `GIS`/علمية أضيق وتطوير أولي أبطأ لتعقيدات قواعد النطاق الزراعي | بديل غير مفضّل للإصدار الأول |

- **التوصية المعمارية المرحلية (`PROPOSED`):** `Core API` بـ `Node.js/TypeScript` (Modular Monolith) + `PostgreSQL/PostGIS` + `Object Storage (S3-compatible)`، مع تجهيز حدود واضحة (`Async Job Queue`) تسمح مستقبلاً بإضافة `Python Scientific Worker` لبيانات `Sentinel-1/2` والطقس والذكاء الاصطناعي دون إعادة بناء النواة. **حالة القرار:** `REQUIRES OWNER APPROVAL` (`BD-001`).

---

## 4. الرسم المعماري المفاهيمي للنظام (`PROPOSED`)

```text
[تطبيق Android (FIELD_AGENT)]          [لوحة الإدارة Dashboard]          [تطبيق الخبير المستقبلي]
  (مواصفات الاستقبال: UNRESOLVED)       (SUPER_ADMIN/ADMIN/EXPERT/RO)      (REQUIRES FUTURE INTEGRATION)
              │                                    │                                │
              └──────────────── HTTPS / REST ──────┴──────────────── HTTPS / REST ──┘
                                                   │
                                     ┌─────────────▼─────────────┐
                                     │ API Gateway / ReverseProxy│ (TLS, HSTS, Rate Limit, CORS, Correlation-ID)
                                     └─────────────┬─────────────┘
                                                   │
                     ┌─────────────────────────────▼─────────────────────────────┐
                     │          App-Agri-tech Core Backend (Modular Monolith)    │
                     │  Auth/Session │ RBAC+Scope Guard │ Idempotency │ Auditing │
                     ├───────────────────────────────────────────────────────────┤
                     │  Farms & GIS  │ Visits & Revs │ Evidence/Images │ Experts │
                     │  InfoRequests │ Treatments    │ DataQuality/Sync│ Exports │
                     │  Users/Creds  │ Scientific/AI Gateway (Future Integration)│
                     └──┬──────────────────────────┬──────────────────────────┬──┘
                        │                          │                          │
          ┌─────────────▼───────────┐  ┌───────────▼───────────┐  ┌───────────▼───────────┐
          │ PostgreSQL + PostGIS    │  │ Private Object Storage│  │ Async Background Worker │
          │ (البيانات، GIS، التدقيق) │  │ (الصور الأصلية، التصدير)│  │ (فحص، مصغّرات، تصدير،   │
          │ Append-Only Schemas     │  │ Signed URLs قصيرة العمر│  │  متابعات OVERDUE، علمي) │
          └─────────────────────────┘  └───────────────────────┘  └─────────────────────────┘
```

---

## 5. حدود الوحدات الداخلية للخادم (Bounded Modules — `PROPOSED`)

| الوحدة | المسؤولية الأساسية | القيود غير القابلة للتجاوز | التصنيف |
| :--- | :--- | :--- | :---: |
| **`auth-identity`** | تسجيل الدخول، الجلسات (`HttpOnly`/`OIDC`)، `MFA`، الإلغاء الفوري، وحظر `FIELD_AGENT` عن مسارات Dashboard | لا `localStorage JWT`؛ رهن `UDD-001` | `REQUIRES OWNER APPROVAL` |
| **`rbac-governance`** | التحقق من الدور، `actingRole`، الاعتماد العلمي `ExpertCredential`، والنطاق الجغرافي `ABAC` (`Fail-Closed`) | لا تعديل لـ `role_matrix.manage` افتراضياً (`UDD-002`) | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`farms-gis`** | المزارع، `FarmBoundaryVersion`، التحقق الهندسي (`ST_IsValid`)، حساب المساحات، كشف التكرار والدمج الذرّي | لا حذف فيزيائي؛ معاملة `ACID` واحدة عند الدمج | `PROPOSED` |
| **`visits-revisions`** | استقبال الزيارات (مواءمة Android معلقة)، `VisitRevision`، `AffectedZone`، رصد `Clock Skew` | لا مسح للتاريخ؛ منع تعديل حقول التشخيص عبر مسار التصحيح الإداري | `PROPOSED` / `UNRESOLVED` (مخطط Android) |
| **`evidence-storage`** | دورة حياة الصور `1..6`، بصمة `SHA-256`، `MIME magic bytes`، فحص برمجيات خبيثة، مصغّرات آمنة، `Signed URLs` | فصل `uploadStatus` عن `integrityStatus` عن `contractStatus`؛ بديل `7+` رهن `UDD-008` | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`expert-review`** | قوائم المراجعة، `ExpertReview` (`Append-Only`)، `InfoRequest`، و`AgentResponse` | كل قرار علمي حصري لـ `AGRI_EXPERT` نشط ومعتمد؛ رفض `ADMIN`/`SUPER_ADMIN` بـ `403` + تدقيق | `VERIFIED` (القاعدة) / `UNRESOLVED` (كتالوج `UDD-010` ومسار Android `UDD-005`) |
| **`treatments-followup`** | `TreatmentRecord`، `FollowUpSchedule`، مهمة رصد `OVERDUE`، ومقارنة زمنية | مستقل تماماً عن `reviewStatus`؛ فصل `RECOMMENDATION` عن `EXECUTION` | `VERIFIED` (الاستقلال) / `PROPOSED` (آلية التنفيذ) |
| **`data-quality-sync`** | محرك قواعد الجودة (`DataQualityIssue`) واستقبال/عرض `SyncFailureEvent` | رموز فشل مزامنة Android غير معروفة حالياً | `PROPOSED` / `UNRESOLVED` (`UDD-022`) |
| **`audit-exports`** | سجل `AuditLogEntry` (`Append-Only` حتى ضد `SUPER_ADMIN`)، مهام التصدير الخلفية غير المتزامنة وتقنيع `PII` | لا `UPDATE`/`DELETE` على `audit_log`؛ التصدير يخضع لـ `UDD-006/007` | `VERIFIED` (عدم التعديل) / `REQUIRES OWNER APPROVAL` |
| **`scientific-ai-gateway`** | واجهة توسع مستقبلية لـ `Sentinel-1/2` والطقس والمناخ ومؤشرات الإجهاد وتوقعات `AI` | إجبار `isConfirmedDiagnosis = false` وتمييز `NO_DATA` / `CLOUD_MASKED` / `STALE` | `UNRESOLVED` (`UDD-021` — مستقبلي) |

---

## 6. متطلبات التشغيل غير الوظيفية والموثوقية (`PROPOSED`)

- **إدارة الاتصال الضعيف في السودان:** دعم `Idempotency-Key`، استئناف أو إعادة محاولة رفع الصور دون تكرار، وتخزين كل الطوابع الزمنية بـ `UTC` مع حفظ وقت الجهاز لكشف `CLOCK_SKEW` (`PROPOSED`).
- **الأمان والخصوصية:** `TLS 1.2+`، ترويسات أمنية صارمة، تقييد `CORS`، تقنيع `PII` على مستوى الاستجابة لا الواجهة فقط (`UDD-006`)، وعدم وضع أي أسرار داخل مستودع Dashboard (`VERIFIED`).
- **القابلية للمراقبة (Observability):** توليد `correlationId` موحد لكل طلب يظهر في السجلات وفي `AuditLogEntry` وفي أخطاء الاستجابة بدون كشف `stack traces` (`PROPOSED`).
- **النسخ الاحتياطي واستعادة الكوارث:** نسخ احتياطي آلي لـ `PostgreSQL` (بما فيه `PITR`) ونسخ/حماية إصدارات `Object Storage` للصور الأصلية — سياسة الاحتفاظ وموقع الاستضافة مفتوحان في `UDD-016` (`REQUIRES OWNER APPROVAL`).
- **حدود الصدق التوثيقي:** لا يشمل هذا المستند أي إعدادات استضافة نهائية، أو مخطط CI/CD منفذ، أو افتراضات حول موقع خادم الإنتاج (`data residency` — `UDD-016`).

---

## 7. نقاط المواءمة المطلوبة بين Backend وDashboard وAndroid

| النقطة | ما يملكه Backend | ما يحتاجه من Android | ما يحتاجه من Dashboard | الحالة |
| :--- | :--- | :--- | :--- | :---: |
| الهوية والجلسات | إصدار الجلسات وفرض `MFA` ومنع `FIELD_AGENT` | نظام هوية المندوب الحالي وتفادي تضارب المعرّفات | نموذج `login/logout/refresh/me` وكوكيز `HttpOnly` أم `OIDC` | `UNRESOLVED` / `REQUIRES OWNER APPROVAL` (`UDD-001`) |
| مصادقة/استقبال الزيارات والصور | التحقق والوسم والتخزين الآمن | **تقرير تدقيق Android الكامل** (الحقول، `slotIndex`، `SHA-256`، `EXIF`، `clientVisitId`) | موافقة على بديل الصور `7+` وإخفاء/إظهار الحقول الناقصة | `UNRESOLVED` (`UDD-008`, `UDD-009`) |
| طلبات المعلومات الإضافية | التوجيه والربط والتدقيق | هل يدعم استقبال `InfoRequest` والرد بـ `AgentResponse`؟ | فصل `create_scientific` عن `create_image_quality` | `UNRESOLVED` / `REQUIRES OWNER APPROVAL` (`UDD-005`) |
| فشل المزامنة | تجميع وحفظ وعرض الأحداث | رموز أخطاء المزامنة وآلية إرسال التقرير | أولوية `FR-DQ-02` مقابل `UDD-022` | `UNRESOLVED` (`UDD-022`) |
| نظام التسمية والترقيم | توليد `OpenAPI v3` رسمي | توافق التوقيت (`UTC`) و`EPSG:4326` | اعتماد `camelCase`/`snake_case` و`page`/`cursor` | `REQUIRES OWNER APPROVAL` (`UDD-018`) |
