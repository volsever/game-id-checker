<div align="center">

# Game ID Checker API

### ตรวจสอบบัญชีเกมก่อน checkout, payment หรือ fulfillment

[English](README.md) · [Indonesia](README.id.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Português BR](README.pt-BR.md) · [Tiếng Việt](README.vi.md) · ไทย · [Tagalog](README.tl.md) · [Malay](README.ms.md)

Game ID Checker by [Volsever](https://volsever.com) ตรวจสอบ player ID, server ID, nickname, region และข้อมูลบัญชีเกมก่อนประมวลผลคำสั่งซื้อ top-up

[Start Checking](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Docs](https://volsever.com/docs) · [All Games](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

**200+ game checks** · **Subscription & PAYG** · **Custom plans** · **สำหรับร้าน top-up**

</div>

---

## ทำไมต้อง Game ID Checker?

ร้าน top-up อาจเสียเงินเมื่อผู้ใช้กรอก player ID, server ID หรือ region ผิด Game ID Checker ช่วยตรวจสอบบัญชีก่อนชำระเงินหรือดำเนินการคำสั่งซื้อ

| ปัญหา | วิธีช่วย |
| --- | --- |
| Player ID ผิด | ตรวจสอบบัญชีก่อนชำระเงิน |
| ลูกค้าไม่มั่นใจ | แสดง nickname ก่อนยืนยัน checkout |
| Fulfillment ล้มเหลว | บล็อก ID ที่ไม่ถูกต้องก่อนประมวลผล |
| Support manual | ลดการตรวจ ID ซ้ำ |
| หลายรูปแบบเกม | ใช้ API เดียวสำหรับหลายเกม |
| ติดตาม usage | ดู requests และ logs จาก dashboard |

---

## เกมยอดนิยม

มีมากกว่า 200 game checks ผ่าน API เดียว

[ดูเกมทั้งหมดที่รองรับ](https://volsever.com/health-check)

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

ส่ง game slug และ query parameters ใช้ `id` สำหรับ player ID และ `zone` เมื่อเกมต้องใช้ zone หรือ server ID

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
| Free Tier | $0.00 / month | 100 requests | Testing และ integration เริ่มต้น |
| Pro Tier | $6.99 / month | 2,000 requests | ทีมขนาดเล็กและ production |
| Ultra Tier | $13.99 / month | 10,000 requests | Product ที่กำลังเติบโต |
| Unlimited | $27.99 / month | Unlimited | ธุรกิจ volume สูง |
| Custom Plan | Contact us | Custom limit | Enterprise หรือ integration พิเศษ |
| Pay As You Go | 1 coin / check | Wallet based | Traffic ไม่สม่ำเสมอ |

[Choose a plan](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Telegram](https://t.me/bfwklm)

</div>
