<div align="center">

# Game ID Checker API

### Checkout, payment, या fulfillment से पहले game accounts validate करें।

[English](README.md) · [Indonesia](README.id.md) · [العربية](README.ar.md) · हिन्दी · [Español](README.es.md) · [Português BR](README.pt-BR.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [Tagalog](README.tl.md) · [Malay](README.ms.md)

Game ID Checker by [Volsever](https://volsever.com) player ID, server ID, nickname, region, और game account metadata check करता है ताकि top-up order process करने से पहले account confirm हो सके।

[Start Checking](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Docs](https://volsever.com/docs) · [All Games](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

**200+ game checks** · **Subscription & PAYG** · **Custom plans available** · **Top-up stores के लिए बनाया गया**

</div>

---

## Game ID Checker क्यों?

गलत player ID, server ID, या region की वजह से top-up businesses को refund और failed orders का नुकसान होता है। Game ID Checker payment या fulfillment से पहले account validate करने में मदद करता है।

| Problem | Solution |
| --- | --- |
| गलत player ID | Payment से पहले account verify करें |
| Customer uncertainty | Checkout confirmation से पहले nickname दिखाएं |
| Failed fulfillment | Invalid IDs को order process होने से पहले block करें |
| Manual support | Repeated ID checking कम करें |
| अलग-अलग game formats | कई games के लिए एक API |
| Usage visibility | Dashboard से requests और logs monitor करें |

---

## Popular supported checks

एक API में 200+ game checks available हैं।

[सभी supported games देखें](https://volsever.com/health-check)

| Game | Identifier |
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

Game slug और query parameters भेजें। `id` player ID के लिए है, और `zone` उन games के लिए है जिन्हें zone या server ID चाहिए।

| Query | Required | Description |
| --- | --- | --- |
| `id` | Yes | Player ID, UID, या account identifier |
| `zone` | Optional | Zone ID, server ID, या region |

### Example request

```txt
GET https://gate.volsever.com/proxy/api/game/mobile-legends-wr?id=2071721941&zone=19716
```

```js
const response = await fetch(
  "https://gate.volsever.com/proxy/api/game/mobile-legends-wr?id=2071721941&zone=19716",
);

const result = await response.json();
```

### Example response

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

## Pricing

| Plan | Price | Daily limit | Best for |
| --- | ---: | ---: | --- |
| Free Tier | $0.00 / month | 100 requests | Testing और initial integration |
| Pro Tier | $6.99 / month | 2,000 requests | Small teams और production usage |
| Ultra Tier | $13.99 / month | 10,000 requests | Growing products और automation |
| Unlimited | $27.99 / month | Unlimited | High-volume businesses |
| Custom Plan | Contact us | Custom limit | Enterprise या private integration |
| Pay As You Go | 1 coin / check | Wallet based | Irregular traffic या early-stage stores |

[Choose a plan](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Telegram](https://t.me/bfwklm)

---

<div align="center">

## Game accounts validate करना शुरू करें

[Start Free](https://volsever.com/register) · [Docs](https://volsever.com/docs) · [All Game List](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

</div>
