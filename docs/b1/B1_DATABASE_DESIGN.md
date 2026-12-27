# المرحلة B1 — التصميم المنطقي لقاعدة البيانات (Database Design)
## مشروع App-Agri-tech — `PostgreSQL + PostGIS` (بدون أي SQL migrations منفذة)

| البند | القيمة |
| :--- | :--- |
| **المحرك المقترح** | `PostgreSQL` + امتداد `PostGIS` + `Object Storage` خاص للصور والملفات |
| **ممنوع قطعياً** | `Firebase` / `Firestore` / تخزين الصور كـ `BLOB/BYTEA` داخل قاعدة البيانات |
| **حالة التنفيذ** | **تصميم منطقي فقط — لا توجد migrations أو جداول منشأة** |
| **التصنيف العام** | **`PROPOSED`** (بانتظار مراجعة صاحب المشروع و**تقرير تدقيق Android المفقود**) |

---

## 1. الاتفاقيات البيانية والمكانية

| البند | المواصفة المقترحة | التصنيف |
| :--- | :--- | :---: |
| **المفاتيح الأساسية (`PK`)** | `UUIDv7` (قابلة للفرز الزمني وغير متوقعة) أو `UUIDv4`؛ فصل تام عن معرّفات الهاتف `clientVisitId` / `clientTempId` | `PROPOSED` |
| **النظام المرجعي الجغرافي (`CRS`)** | التخزين والتبادل بـ `geometry(..., 4326)` (`WGS84`)؛ وحساب المساحات باستخدام `geography` (متر مربع → هكتار/فدان حسب `UDD-014`) لتفادي تشوّه المساحة | `PROPOSED` / `REQUIRES OWNER APPROVAL` (`UDD-014`) |
| **التوقيت** | `TIMESTAMPTZ` مخزن بـ `UTC` فقط؛ حفظ وقت الجهاز الميداني منفصلاً لاكتشاف `clock_skew_seconds` | `VERIFIED` (المبدأ من `D0.2`) / `PROPOSED` (النوع) |
| **تمثيل غياب البيانات** | `NULL` صريح عند غياب البيانات (لا `0` ولا إحداثي وهمي `(0,0)` ولا «سليم» افتراضياً) | `VERIFIED` |
| **الحذف التاريخي** | منع `DELETE` الفيزيائي على كيانات التاريخ والبيانات الزراعية (`status = ARCHIVED / MERGED_INTO_OTHER` + `archived_at`) | `VERIFIED` |
| **نمط `Append-Only`** | فرض عدم التعديل على `audit_log_entries`, `expert_reviews`, `visit_revisions`, `farm_boundary_versions` عبر صلاحيات دور التطبيق في DB (`REVOKE UPDATE, DELETE`) + Triggers مانعة | `PROPOSED` (آلية DB) / `VERIFIED` (المتطلب) |
| **نمط التسمية داخل DB** | `snake_case` في PostgreSQL مع ربط صريح بـ `OpenAPI` (قرار تسمية `JSON` مفتوح في `UDD-018`) | `PROPOSED` / `REQUIRES OWNER APPROVAL` |

---

## 2. تقسيم الـ Schemas المقترح داخل PostgreSQL (`PROPOSED`)

- **`identity`:** المستخدمون، الجلسات، الاعتماد العلمي، تعريفات الأدوار.
- **`agri_core`:** المزارع، نسخ الحدود، مرشحو التكرار، الزيارات، نسخ الزيارات، المناطق المصابة، الصور، الكتالوجات المرجعية.
- **`clinical`:** مراجعات الخبراء، طلبات المعلومات الإضافية، ردود المندوبين، العلاجات، المتابعات.
- **`ops_quality`:** مشكلات جودة البيانات، أحداث فشل المزامنة، مهام التصدير، مفاتيح `Idempotency`.
- **`audit`:** سجل التدقيق `audit_log_entries` (مقيد بصلاحيات `INSERT, SELECT` فقط لدور الخادم!).
- **`scientific` (مستقبلي):** أرصدة الأقمار الصناعية والطقس والمناخ وتوقعات `AI`.

---

## 3. توصيف الجداول المنطقية الأساسية والقيود

### 3.1 نطاق الهوية والحوكمة (`identity`)
| الجدول | الحقول الرئيسية | القيود والفهارس الأساسية | التصنيف |
| :--- | :--- | :--- | :---: |
| **`users`** | `id`, `display_name`, `email (UNIQUE)`, `phone?`, `status`, `scope_type`, `scope_values (JSONB/Table)`, `mfa_enabled`, `preferred_locale`, `last_login_at?`, `version`, `created_at`, `updated_at` | ربط الأدوار **معلق على `UDD-002`** — *انظر خياري `role` المفرد مقابل جدول ربط `user_roles` أدناه* | `UNRESOLVED` / `REQUIRES OWNER APPROVAL` (`UDD-002`) |
| **`user_roles` (بديل ب/ج فقط)** | `user_id`, `role_code`, `assigned_by`, `assigned_at`, `revoked_at?` | **لا يُعتمد** إلا إذا رفض صاحب المشروع البديل (أ) `role` المفرد | `UNRESOLVED` (`UDD-002`) |
| **`auth_sessions`** | `id`, `user_id`, `acting_role`, `refresh_token_hash`, `mfa_verified`, `expires_at`, `idle_expires_at`, `revoked_at?`, `ip_prefix?`, `user_agent_hash?` | `FIELD_AGENT` ممنوع من إنشاء جلسة بنوع `DASHBOARD` (قيد `CHECK` + طبقة خدمة) | `PROPOSED` / `REQUIRES OWNER APPROVAL` (`UDD-001`) |
| **`expert_credentials`** | `id`, `user_id`, `qualification`, `institution`, `license_ref?`, `evidence_object_key?`, `verified_by?`, `valid_from`, `valid_until?`, `status` (`PENDING`/`ACTIVE`/`EXPIRED`/`REVOKED`) | فهرس جزئي `UNIQUE (user_id) WHERE status = 'ACTIVE'`؛ **المتطلبات الإلزامية معلقة** | `REQUIRES OWNER APPROVAL` (`UDD-003`) |
| **`role_definitions` / `role_permissions`** | `role_code`, `permission_key`, `matrix_version`, `updated_by?`, `updated_at` | قراءة مرجعية (`GET /roles`)؛ **تفعيل التعديل الديناميكي معلق** | `PROPOSED` / `REQUIRES OWNER APPROVAL` (`UDD-002`) |

### 3.2 نطاق المزارع والجغرافيا (`agri_core`)
| الجدول | الحقول الرئيسية | القيود والفهارس الأساسية | التصنيف |
| :--- | :--- | :--- | :---: |
| **`farms`** | `id`, `farm_code (UNIQUE)`, `name`, `state_code`, `locality_code`, `owner_name? (PII)`, `owner_contact? (PII)`, `crop_type`, `current_boundary_id?`, `centroid? (Point 4326)`, `status` (`ACTIVE`/`ARCHIVED`/`MERGED_INTO_OTHER`), `canonical_farm_id?`, `created_by`, `created_source`, `version`, `created_at`, `updated_at`, `archived_at?` | `CHECK (status != 'MERGED_INTO_OTHER' OR canonical_farm_id IS NOT NULL)`؛ `CHECK (canonical_farm_id IS DISTINCT FROM id)`؛ فهرس `GiST(centroid)` وفهرس `(state_code, locality_code, status)` | `PROPOSED` / `UNRESOLVED` (حقول `PII` `UDD-006`) |
| **`farm_aliases`** | `alias_farm_id (PK)`, `canonical_farm_id`, `merged_at`, `merged_by`, `reason` | يحفظ المعرّفات القديمة بعد الدمج دون حذف تاريخي | `PROPOSED` |
| **`farm_boundary_versions`** (**Append-Only**) | `id`, `farm_id`, `version_number`, `geometry (MultiPolygon 4326)`, `area_hectares?`, `geometry_validity`, `capture_accuracy_meters?`, `source`, `changed_by`, `changed_at`, `reason`, `is_current` | `UNIQUE(farm_id, version_number)`؛ فهرس `GiST(geometry)`؛ فهرس جزئي `UNIQUE(farm_id) WHERE is_current = true`؛ منع `UPDATE/DELETE` لغير راية `is_current` *(أو نقل المؤشر لـ `farms.current_boundary_id` ليكون الجدول **Append-Only خالصاً**!)* | `PROPOSED` (توصية نقل المؤشر إلى `farms` لتحقيق Append-Only خالص) |
| **`farm_duplicate_candidates`** | `id`, `farm_a_id`, `farm_b_id`, `detection_method`, `overlap_pct?`, `distance_meters?`, `status` (`OPEN`/`NOT_DUPLICATE`/`NEEDS_FIELD_VERIFICATION`/`MERGE_PROPOSED`/`MERGED`), `resolved_by?`, `resolved_at?`, `resolution_note?` | `CHECK (farm_a_id < farm_b_id)` لمنع الزوج المعكوس؛ عتبات الكشف معلقة (`UDD-004`) | `PROPOSED` / `REQUIRES OWNER APPROVAL` (`UDD-004`) |

### 3.3 نطاق الزيارات والصور (`agri_core`) — **عالي الحساسية لتقرير Android المفقود**
| الجدول | الحقول الرئيسية | القيود والفهارس الأساسية | التصنيف |
| :--- | :--- | :--- | :---: |
| **`visits`** | `id`, `client_visit_id?`, `farm_id`, `agent_id`, `visited_at`, `uploaded_at`, `device_reported_at?`, `clock_skew_seconds?`, `gps_location? (Point 4326)`, `gps_accuracy_meters?`, `crop_stage_code?`, `symptoms (JSONB/Join Table)`, `agent_notes?`, `sync_status`, `review_status`, `current_expert_review_id?`, `expected_image_count?`, `version`, `created_at` | `UNIQUE(agent_id, client_visit_id) WHERE client_visit_id IS NOT NULL` لمنع تكرار المزامنة؛ `gps_location` **قابل للغياب**؛ `CHECK (expected_image_count BETWEEN 0 AND 6)`؛ فهرس `GiST(gps_location)` و`(farm_id, visited_at DESC)` و`(review_status, state)` | `PROPOSED` / **`UNRESOLVED` (`UDD-009` — غياب تقرير تدقيق Android)** |
| **`visit_revisions`** (**Append-Only**) | `id`, `visit_id`, `revision_number`, `change_type`, `before_snapshot (JSONB)`, `after_snapshot (JSONB)`, `reason`, `changed_by`, `acting_role`, `triggered_expert_alert`, `created_at` | `UNIQUE(visit_id, revision_number)`؛ ممنوع `UPDATE/DELETE` | `PROPOSED` |
| **`affected_zones`** | `id`, `visit_id`, `farm_id`, `label`, `geometry? (Point/Polygon 4326)`, `gps_accuracy_meters?`, `estimated_area_value?`, `estimated_area_unit?`, `reported_severity?`, `symptom_notes?` | فهرس `GiST(geometry)`؛ البنية الفعلية القادمة من Android غير متحقَّق منها | `UNRESOLVED` (`UDD-009`) |
| **`evidence_images`** | `id`, `farm_id`, `visit_id`, `affected_zone_id?`, `contract_status` (`WITHIN_LIMIT` \| `EXCESS_CONTRACT_VIOLATION`), `slot_index (1..6, NULLABLE للزائدة)`, `object_storage_key?`, `thumbnail_storage_key?`, `mime_type?`, `size_bytes?`, `expected_sha256?`, `computed_sha256?`, `upload_status` (`UPLOADED`/`PENDING`/`FAILED`/`MISSING`), `integrity_status` (`VERIFIED`/`HASH_MISMATCH`/`CORRUPTED`/`SCAN_FAILED`/`UNVERIFIED`), `captured_at?`, `uploaded_at?`, `exif_metadata? (JSONB)` | `UNIQUE(visit_id, slot_index) WHERE contract_status = 'WITHIN_LIMIT' AND slot_index IS NOT NULL`؛ `CHECK (contract_status != 'WITHIN_LIMIT' OR slot_index BETWEEN 1 AND 6)`؛ جميع حقول الملف/الرفع قابلة للغياب عند `MISSING`/`FAILED`/`PENDING` | `VERIFIED` (الحد 6 والفصل) / **`UNRESOLVED` (`UDD-008`, `UDD-009`)** |
| **`excess_evidence_quarantine`** *(البديل ب فقط — غير معتمد)* | `id`, `visit_id`, `farm_id`, `raw_slot_reported?`, `object_storage_key?`, `sha256?`, `reason`, `received_at`, `disposition_status` | **غير مفروض حالياً** — يُنشأ فقط إذا اعتُمد البديل (ب) في `UDD-008` | `REQUIRES OWNER APPROVAL` (`UDD-008`) |
| **`diagnosis_catalog` / `symptom_catalog`** | `code (PK)`, `catalog_version`, `label_ar`, `label_en`, `category`, `is_active` | **محتوى الكتالوج العلمي غير متوفر** | `UNRESOLVED` (`UDD-010`) |

### 3.4 النطاق العلمي والعلاج والمتابعة (`clinical`)
| الجدول | الحقول الرئيسية | القيود والفهارس الأساسية | التصنيف |
| :--- | :--- | :--- | :---: |
| **`expert_reviews`** (**Append-Only**) | `id`, `visit_id`, `farm_id`, `expert_user_id`, `expert_credential_id`, `acting_role`, `decision` (`SUSPECTED`/`CONFIRMED`/`INSUFFICIENT_DATA`), `diagnosis_code?`, `severity_level?`, `confidence_level`, `scientific_rationale`, `evidence_image_ids (UUID[])`, `affected_zone_ids (UUID[])`, `replaces_review_id?`, `is_second_opinion`, `created_at` | `CHECK (acting_role = 'AGRI_EXPERT')`؛ `CHECK (length(trim(scientific_rationale)) > 0)`؛ `CHECK (decision != 'CONFIRMED' OR diagnosis_code IS NOT NULL)`؛ ممنوع `UPDATE/DELETE` | `VERIFIED` (القواعد) / `PROPOSED` (البنية) |
| **`info_requests`** | `id`, `visit_id`, `farm_id`, `category` (`SCIENTIFIC`/`IMAGE_QUALITY`), `requested_by`, `requested_by_role`, `target_agent_id`, `prompt`, `requested_image_slots?`, `due_date?`, `status` (`OPEN`/`ANSWERED`/`OVERDUE`/`CLOSED`), `closed_by?`, `closed_at?`, `created_at` | فحص صلاحية الفئة في الخدمة وفق `UDD-005` | `REQUIRES OWNER APPROVAL` (`UDD-005`) / `UNRESOLVED` (دعم Android) |
| **`agent_responses`** | `id`, `info_request_id`, `agent_id`, `response_text`, `attached_image_ids[]`, `submitted_at`, `received_at` | رهن تأكيد قدرة تطبيق Android على إرسال ردود | `UNRESOLVED` (`UDD-005`, `UDD-009`) |
| **`treatment_records`** | `id`, `farm_id`, `visit_id?`, `record_kind` (`RECOMMENDATION`/`EXECUTION`), `intervention_type`, `product_or_method?`, `dosage_or_rate?`, `notes`, `applied_at?`, `performer_description?`, `recorded_by`, `acting_role`, `linked_review_id?`, `created_at` | **لا يوجد أي Foreign Key أو Trigger يربط/يعدّل `visits.review_status`**؛ `CHECK (record_kind != 'RECOMMENDATION' OR acting_role = 'AGRI_EXPERT')` | `VERIFIED` (الاستقلال) / `PROPOSED` |
| **`follow_up_schedules`** | `id`, `treatment_id`, `farm_id`, `base_visit_id?`, `due_date`, `status` (`SCHEDULED`/`COMPLETED`/`OVERDUE`/`CANCELLED`), `follow_up_visit_id?`, `outcome_status?`, `outcome_evaluator_role?`, `outcome_notes?`, `created_at` | فهرس `(status, due_date)` لرصد `OVERDUE`؛ **عتبات SLA معلقة** (`UDD-012`) | `PROPOSED` / `REQUIRES OWNER APPROVAL` (`UDD-012`) |

### 3.5 نطاق الجودة والتدقيق والعمليات (`ops_quality` & `audit`)
| الجدول | الحقول الرئيسية | القيود والفهارس الأساسية | التصنيف |
| :--- | :--- | :--- | :---: |
| **`data_quality_issues`** | `id`, `issue_type` (12 قيمة موحّدة), `severity`, `entity_type`, `entity_id`, `summary`, `details (JSONB)`, `status` (`OPEN`/`IN_PROGRESS`/`RESOLVED`/`DISMISSED`), `assignee_id?`, `resolution_note?`, `detected_at`, `resolved_at?` | `CHECK (status NOT IN ('RESOLVED','DISMISSED') OR length(trim(coalesce(resolution_note,''))) > 0)` | `PROPOSED` |
| **`sync_failure_events`** | `id`, `agent_id`, `device_id?`, `app_version?`, `entity_type`, `client_temp_id?`, `error_code`, `error_message_safe`, `retry_count`, `first_failed_at`, `last_attempt_at`, `status` | **رموز الأخطاء وحقول الجهاز معلقة على تقرير Android** | `UNRESOLVED` (`UDD-022`) |
| **`export_jobs`** | `id`, `requested_by`, `acting_role`, `resource_type`, `filters_snapshot (JSONB)`, `format`, `includes_pii`, `status`, `row_count?`, `object_storage_key?`, `expires_at?`, `created_at` | حدود الصفوف والصيغ معلقة (`UDD-007`) | `REQUIRES OWNER APPROVAL` (`UDD-007`) |
| **`idempotency_keys`** | `key`, `actor_user_id`, `method`, `path`, `request_hash`, `response_status`, `response_body_ref?`, `expires_at` | `PRIMARY KEY (actor_user_id, key)` لمنع التكرار عند إعادة المحاولة | `PROPOSED` |
| **`audit_log_entries`** (**Append-Only** في schema `audit`) | `id`, `correlation_id`, `actor_user_id?`, `acting_role?`, `action`, `outcome` (`ALLOWED`/`DENIED`), `entity_type`, `entity_id?`, `before_redacted?`, `after_redacted?`, `reason?`, `ip_address?`, `user_agent?`, `occurred_at` | **لا `UPDATE` ولا `DELETE`** لدور التطبيق (ولا حتى `SUPER_ADMIN` عبر API)؛ **لا تُخزن كلمات مرور/توكنات/صور**؛ تقسيم زمني (Partitioning شهري/سنوي) للتوسع | `VERIFIED` (المبدأ) / `PROPOSED` (Partitioning) |

### 3.6 النطاق العلمي المستقبلي (`scientific` — خارج الإصدار الأول)
- `scientific_observations`: `source_type`, `source_provider`, `farm_id?`/`geometry?`, `metric_name`, `value?`, `unit?`, `data_status` (`AVAILABLE`/`NO_DATA`/`CLOUD_MASKED`/`STALE`), `acquired_at`, `spatial_resolution_meters`, `temporal_resolution`, `quality_indicator`, `cloud_cover_pct?`, `ingested_at`. — **`UNRESOLVED` (`UDD-021`)**.
- `model_predictions`: `id`, `model_name`, `model_version`, `farm_id`, `visit_id?`, `input_observation_ids[]`, `input_image_ids[]`, `predicted_label`, `confidence_score`, `uncertainty_notes`, `generated_at`, **`is_confirmed_diagnosis BOOLEAN NOT NULL DEFAULT FALSE CHECK (is_confirmed_diagnosis = FALSE)`** (قيد صلب على مستوى DB!). — **`VERIFIED` (قيد الفصل) / `UNRESOLVED` (النماذج `UDD-021`)**.

---

## 4. استراتيجية الخصوصية والاحتفاظ بالبيانات
- لا يتضمن هذا التصميم أي مدد احتفاظ (`retention`) نهائية لأنها تتطلب قراراً قانونياً وتكلفياً (`UDD-016` — `REQUIRES OWNER APPROVAL`).
- **ملاحظة حرجة حول الصور `EXIF` و`PII`:** قبل اعتماد تصدير البيانات أو إتاحتها لـ `READ_ONLY_ANALYST`، يجب حسم `UDD-006` و`UDD-007` و`UDD-015` (مدة صلاحية `Signed URLs`، تسجيل كل قراءة أصلية، وتقريب الإحداثيات).
