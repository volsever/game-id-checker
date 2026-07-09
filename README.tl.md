<div align="center">

# Game ID Checker API

### I-validate ang game accounts bago checkout, payment, o fulfillment.

[English](README.md) · [Indonesia](README.id.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Português BR](README.pt-BR.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · Tagalog · [Malay](README.ms.md)

Game ID Checker by [Volsever](https://volsever.com) checks player IDs, server IDs, nicknames, regions, at game account metadata bago iproseso ang top-up orders.

[Start Checking](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Docs](https://volsever.com/docs) · [All Games](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

**200+ game checks** · **Subscription & PAYG** · **Custom plans** · **Built for top-up stores**

</div>

---

## Bakit Game ID Checker?

Nalulugi ang top-up businesses kapag mali ang player ID, server ID, o region na nilagay ng customer. Tinutulungan ka ng Game ID Checker na i-validate ang account bago payment o fulfillment.

| Problema | Solusyon |
| --- | --- |
| Maling player ID | I-check ang account bago payment |
| Hindi sure ang customer | Ipakita ang nickname bago checkout confirmation |
| Failed fulfillment | I-block ang invalid IDs bago iproseso |
| Manual support | Bawasan ang paulit-ulit na ID checking |
| Iba't ibang game formats | Isang API para sa maraming games |
| Usage tracking | Monitor requests at logs sa dashboard |

---

## Popular supported checks

May 200+ game checks sa isang API.

[Tingnan lahat ng supported games](https://volsever.com/health-check)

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

Ipadala ang game slug at query parameters. Gamitin ang `id` para sa player ID at `zone` kung kailangan ng zone o server ID.

### Example request

```txt
GET https://gate.volsever.com/proxy/api/game/mobile-legends-wr?id=2071721941&zone=19716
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
| Free Tier | $0.00 / month | 100 requests | Testing at initial integration |
| Pro Tier | $6.99 / month | 2,000 requests | Small teams at production |
| Ultra Tier | $13.99 / month | 10,000 requests | Growing products |
| Unlimited | $27.99 / month | Unlimited | High-volume businesses |
| Custom Plan | Contact us | Custom limit | Enterprise o private integration |
| Pay As You Go | 1 coin / check | Wallet based | Irregular traffic |

[Choose a plan](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Telegram](https://t.me/bfwklm)

</div>
