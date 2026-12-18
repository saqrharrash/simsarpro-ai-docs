<div dir="rtl">

# سمسار برو AI — SimsarPro AI

> وكيل مبيعات عقارية ذكي يعمل على واتساب — يفهم اللهجة الخليجية، يبحث دلالياً في العقارات، يؤهّل العملاء ويحجز المعاينات تلقائياً.

**🔗 التطبيق المباشر:** [simsarpro-ai.onrender.com](https://simsarpro-ai.onrender.com)
**🧪 المحاكي التفاعلي:** [simsarpro-ai.onrender.com/demo](https://simsarpro-ai.onrender.com/demo)
**📦 الكود المصدري:** [github.com/saqrharrash/simsarpro-ai](https://github.com/saqrharrash/simsarpro-ai)

---

## ما هي المنصة؟

SimsarPro AI هو نظام **SaaS متعدد المستأجرين (Multi-Tenant)** يمنح كل شركة عقارية وكيل مبيعات رقمي يعمل على مدار الساعة عبر **WhatsApp Cloud API**:

- 🗣️ يفهم العربية بلهجة خليجية/يمنية غير مهيكلة: *"ابغى شقة غرفتين شمال الرياض تحت ٩٠ ألف"*
- 🔍 **بحث دلالي (Semantic Search)** في قاعدة العقارات — فلاتر صارمة أولاً ثم تشابه دلالي
- 📸 يرسل تفاصيل وصور وموقع العقار عبر واتساب
- 🎯 **تأهيل العملاء (Lead Scoring)**: hot / warm / cold بناءً على وضوح الميزانية والتوقيت
- 📅 يحجز **مواعيد المعاينة** في جدول الوسطاء مع منع التعارض
- 🤝 **تدخّل بشري بزر واحد** — المسوّق يتسلّم المحادثة من Inbox موحّد
- 🧪 **محاكي واتساب حي** على الصفحة الرئيسية — أداة البيع التفاعلية

---

## البنية التقنية

| الطبقة | التقنية |
|---|---|
| الإطار | Laravel 13 + PHP 8.4 |
| الواجهات | Livewire 4 + Tailwind CSS (RTL عربي) |
| قاعدة البيانات | PostgreSQL (Neon) + pgvector-ready embeddings |
| المصادقة | Sanctum (REST API v1) + Sessions |
| الطوابير | Database / Sync driver |
| الذكاء الاصطناعي | محرك محلي للهجة الخليجية (بدون مفاتيح) + GPT-4o-mini اختياري |
| الاستضافة | Render (Docker) + Neon Postgres |

### المعمارية

```
[WhatsApp Cloud API] ──webhook──▶ [Laravel 13 API]
                                       │
        ┌──────────────────────────────┼──────────────────┐
        ▼                              ▼                  ▼
  [Conversation Engine]         [AI Orchestrator]    [Scheduler]
  Inbox موحد + تدخل بشري      استخراج النية/الكيانات   معاينات + تذكير
        │                              │
        ▼                              ▼
  [PostgreSQL] ◀── embeddings عند إنشاء/تعديل عقار
```

### آلة حالة المحادثة

```
greeting → qualifying → recommending → booking → closing
                              │
                              └──▶ human (تدخل بشري)
```

---

## قاعدة البيانات

| الجدول | الوصف |
|---|---|
| `tenants` | شركات عقارية — عزل كامل بـ `tenant_id` + Global Scope |
| `agents` | الوسطاء وساعات الدوام |
| `properties` | العقارات + embedding (JSON, 1536 بُعد) |
| `leads` | العملاء + درجة التأهيل والتفضيلات المستخرجة |
| `conversations` | المحادثات + الحالة الحالية |
| `messages` | الرسائل (واردة/صادرة/بشرية) |
| `appointments` | مواعيد المعاينة |

---

## الواجهات

| المسار | الوصف |
|---|---|
| `/` | صفحة هبوط تسويقية |
| `/demo` | **محاكي واتساب حي** — يتحدث لنفس محرك الذكاء |
| `/login` | دخول لوحة التحكم (`admin@demo.test` / `password` للديمو) |
| `/dashboard` | إحصائيات وأداء |
| `/dashboard/properties` | إدارة العقارات |
| `/dashboard/inbox` | صندوق المحادثات + رد بشري |
| `/dashboard/appointments` | مواعيد المعاينة |
| `/dashboard/leads` | العملاء المؤهلون |

---

## REST API v1 (Sanctum)

```
GET/POST        /api/v1/properties
GET/PUT/DELETE  /api/v1/properties/{id}
GET/POST        /api/v1/leads
GET/POST        /api/v1/appointments
POST            /api/v1/sync/*        ← مزامنة CRM خارجي
GET|POST        /api/v1/webhooks/whatsapp   ← Meta webhook
```

---

## محرك الذكاء الاصطناعي — وضعان

| المزوّد | الوصف |
|---|---|
| `local` (افتراضي) | `LocalConciergeBrain` — قواعد لهجة خليجية، يعمل بدون أي مفتاح API أو اتصال خارجي |
| `openai` | `OpenAiConciergeBrain` — GPT-4o-mini بمخرجات منظمة JSON، مع fallback تلقائي للمحلي |

يُضبط عبر `CONCIERGE_AI_PROVIDER=local|openai`.

---

## تشغيل محلي

```bash
composer install
npm install && npm run build
cp .env.example .env && php artisan key:generate
php artisan migrate --seed        # يزرع مستأجر demo + 20 عقار
php artisan serve
php artisan queue:work            # لمعالجة واتساب + embeddings
```

## النشر (Render + Neon)

1. أنشئ قاعدة في [neon.tech](https://neon.tech) وانسخ `DB_URL`
2. Render → **New → Blueprint** → اختر الريبو — يقرأ `render.yaml` تلقائياً
3. املأ `DB_URL` في Environment Variables
4. الحاوية تنفّذ `migrate + seed` تلقائياً عند الإقلاع، وتعالج `APP_KEY` ذاتياً

---

## المتغيرات البيئية الأساسية

| المتغير | الوصف |
|---|---|
| `DB_URL` | Neon Postgres connection string |
| `CONCIERGE_AI_PROVIDER` | `local` أو `openai` |
| `OPENAI_API_KEY` | اختياري — لـ GPT-4o-mini و embeddings حقيقية |
| `WHATSAPP_LIVE_MODE` | `false` = محاكاة (تسجيل فقط)، `true` = إرسال فعلي |
| `WHATSAPP_PHONE_NUMBER_ID` / `WHATSAPP_ACCESS_TOKEN` / `WHATSAPP_VERIFY_TOKEN` | بيانات Meta Cloud API |
| `DEMO_TENANT_SLUG` | `demo` |

---

## لقطات الشاشة

| الصفحة الرئيسية | المحاكي المباشر |
|---|---|
| ![الصفحة الرئيسية](screenshots/landing.png) | ![محاكي واتساب](screenshots/demo-simulator.png) |

| لوحة التحكم | صندوق الوارد | العقارات |
|---|---|---|
| ![لوحة التحكم](screenshots/dashboard.png) | ![صندوق الوارد](screenshots/inbox.png) | ![العقارات](screenshots/properties.png) |

---

## خارطة الطريق

- [ ] ربط WhatsApp Cloud API فعلي (قوالب Meta)
- [ ] دعم الرسائل الصوتية عبر Whisper
- [ ] تكامل تقويم Google / Cal.com
- [ ] pgvector search بعد الانتقال لـ pgvector extension
- [ ] بوابة دفع خليجية (HyperPay / Tap / Moyasar)
- [ ] Eval set باللهجة الخليجية لتقييم ردود النموذج

---

**بُني بواسطة [Devin](https://devin.ai)** — Cognition AI

</div>


---

<div dir="rtl">

## 🔗 المعرض الرقمي الكامل

هذا المشروع جزء من معرض **صقر هراش** للأنظمة الرقمية — استعرض المزيد من الأنظمة والمشاريع مع صور تفصيلية وروابط تجريبية:

**[srhdeveloper.vercel.app — معرض الأنظمة الرقمية](https://srhdeveloper.vercel.app)**

</div>
