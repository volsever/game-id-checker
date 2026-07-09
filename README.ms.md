<div align="center">

# Game ID Checker API

### Sahkan akaun game sebelum checkout, bayaran, atau fulfillment.

[English](README.md) · [Indonesia](README.id.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Português BR](README.pt-BR.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [Tagalog](README.tl.md) · Malay

Game ID Checker by [Volsever](https://volsever.com) menyemak player ID, server ID, nickname, region, dan metadata akaun game sebelum order top-up diproses.

[Start Checking](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Docs](https://volsever.com/docs) · [All Games](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

**200+ game checks** · **Subscription & PAYG** · **Custom plans** · **Dibina untuk kedai top-up**

</div>

---

## Kenapa Game ID Checker?

Bisnes top-up boleh rugi apabila pelanggan masukkan player ID, server ID, atau region yang salah. Game ID Checker membantu sahkan akaun sebelum bayaran atau fulfillment.

| Masalah | Penyelesaian |
| --- | --- |
| Player ID salah | Semak akaun sebelum bayaran |
| Pelanggan tidak pasti | Papar nickname sebelum checkout confirmation |
| Fulfillment gagal | Blok ID tidak sah sebelum order diproses |
| Support manual | Kurangkan semakan ID berulang |
| Format game berbeza | Satu API untuk banyak game |
| Usage tidak jelas | Monitor requests dan logs dari dashboard |

---

## Game popular

Lebih 200 game checks tersedia dalam satu API.

[Lihat semua game yang disokong](https://volsever.com/health-check)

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

Hantar game slug dan query parameters. Gunakan `id` untuk player ID dan `zone` jika game perlukan zone atau server ID.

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
| Free Tier | $0.00 / month | 100 requests | Testing dan integrasi awal |
| Pro Tier | $6.99 / month | 2,000 requests | Small teams dan production |
| Ultra Tier | $13.99 / month | 10,000 requests | Produk berkembang |
| Unlimited | $27.99 / month | Unlimited | Bisnes volume tinggi |
| Custom Plan | Contact us | Custom limit | Enterprise atau private integration |
| Pay As You Go | 1 coin / check | Wallet based | Traffic tidak tetap |

[Choose a plan](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Telegram](https://t.me/bfwklm)

</div>
