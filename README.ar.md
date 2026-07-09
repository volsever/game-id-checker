<div align="center" dir="rtl">

# Game ID Checker API

### تحقق من حسابات الألعاب قبل الدفع أو تنفيذ الطلب.

[English](README.md) · [Indonesia](README.id.md) · العربية · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Português BR](README.pt-BR.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [Tagalog](README.tl.md) · [Malay](README.ms.md)

Game ID Checker من [Volsever](https://volsever.com) يساعدك على فحص Player ID و Server ID واسم اللاعب والمنطقة وبيانات حساب اللعبة قبل معالجة طلبات الشحن.

[ابدأ الآن](https://volsever.com/register) · [الأسعار](https://volsever.com/pricing) · [الوثائق](https://volsever.com/docs) · [كل الألعاب](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

**أكثر من 200 لعبة** · **اشتراك أو PAYG** · **خطط مخصصة** · **مصمم لمتاجر شحن الألعاب**

</div>

---

## لماذا Game ID Checker؟

متاجر الشحن تخسر المال عندما يرسل العميل Player ID أو Server ID أو Region بشكل خاطئ. يساعدك Game ID Checker على التحقق من الحساب قبل الدفع أو تنفيذ الطلب.

| المشكلة | الحل |
| --- | --- |
| Player ID خاطئ | تحقق من الحساب قبل الدفع |
| العميل غير متأكد | اعرض اسم اللاعب قبل تأكيد الطلب |
| فشل التنفيذ | امنع الطلبات ذات الحسابات غير الصحيحة |
| دعم يدوي كثير | قلل عمليات التحقق اليدوية |
| اختلاف صيغ الألعاب | API واحد لعدة ألعاب |
| متابعة الاستخدام | راقب الطلبات والسجلات من لوحة التحكم |

---

## مناسب لتجارة الألعاب

| مناسب لـ | الاستخدام |
| --- | --- |
| متاجر شحن الألعاب | التحقق قبل قبول الدفع |
| الأسواق الرقمية | إضافة تحقق اللاعب في صفحة الدفع |
| الموزعين | تقليل مشاكل الحسابات الخاطئة |
| أدوات الأتمتة | ربط التحقق بسير العمل الداخلي |
| منصات التجار | توفير فحص حسابات الألعاب للبائعين |
| فرق الدعم | تأكيد بيانات حساب العميل بسرعة |

---

## ألعاب شائعة

أكثر من 200 فحص لعبة متاح عبر API واحد.

[عرض جميع الألعاب المدعومة](https://volsever.com/health-check)

| اللعبة | المعرف |
| --- | --- |
| Mobile Legends | User ID + Server ID |
| Free Fire Global | Player ID |
| PUBG Mobile | Player ID |
| Genshin Impact | UID + Server |
| Honkai | UID + Server |
| Valorant | Riot ID / Region |
| Honor of Kings | Player ID |
| Blood Strike | Player ID |

---

## API endpoint

```txt
GET https://gate.volsever.com/proxy/api/game/[slug]
```

استخدم slug اللعبة مع query parameters. استخدم `id` لمعرف اللاعب و `zone` إذا كانت اللعبة تحتاج Zone أو Server ID.

| Query | مطلوب | الوصف |
| --- | --- | --- |
| `id` | نعم | Player ID أو UID أو معرف الحساب |
| `zone` | اختياري | Zone ID أو Server ID أو Region عند الحاجة |

### مثال request

```txt
GET https://gate.volsever.com/proxy/api/game/mobile-legends-wr?id=2071721941&zone=19716
```

```js
const response = await fetch(
  "https://gate.volsever.com/proxy/api/game/mobile-legends-wr?id=2071721941&zone=19716",
);

const result = await response.json();
```

### مثال response

```json
{
  "status": true,
  "code": 200,
  "message": "ID Found",
  "data": {
    "username": "NT.Lesley",
    "user_id": "2071721941",
    "zone": "19716",
    "game": "Mobile Legends with Region",
    "region": "MM"
  }
}
```

---

## الأسعار

| الخطة | السعر | الحد اليومي | مناسبة لـ |
| --- | ---: | ---: | --- |
| Free Tier | $0.00 / شهر | 100 requests | التجربة والدمج الأولي |
| Pro Tier | $6.99 / شهر | 2,000 requests | الفرق الصغيرة والاستخدام الإنتاجي |
| Ultra Tier | $13.99 / شهر | 10,000 requests | المنتجات النامية والأتمتة |
| Unlimited | $27.99 / شهر | Unlimited | الأعمال ذات الحجم العالي |
| Custom Plan | تواصل معنا | Custom limit | Enterprise أو تكامل خاص |
| Pay As You Go | 1 coin / check | Wallet based | حركة غير ثابتة أو بداية المشروع |

[اختر خطة](https://volsever.com/register) · [الأسعار](https://volsever.com/pricing) · [Telegram](https://t.me/bfwklm)

---

<div align="center" dir="rtl">

## ابدأ التحقق من حسابات الألعاب

[ابدأ مجاناً](https://volsever.com/register) · [Docs](https://volsever.com/docs) · [كل الألعاب](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

</div>
