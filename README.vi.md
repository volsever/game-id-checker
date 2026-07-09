<div align="center">

# Game ID Checker API

### Xác thực tài khoản game trước checkout, thanh toán hoặc xử lý đơn.

[English](README.md) · [Indonesia](README.id.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Português BR](README.pt-BR.md) · Tiếng Việt · [ไทย](README.th.md) · [Tagalog](README.tl.md) · [Malay](README.ms.md)

Game ID Checker by [Volsever](https://volsever.com) kiểm tra player ID, server ID, nickname, region và metadata tài khoản game trước khi xử lý đơn nạp.

[Start Checking](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Docs](https://volsever.com/docs) · [All Games](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

**200+ game checks** · **Subscription & PAYG** · **Custom plans** · **Dành cho shop top-up**

</div>

---

## Vì sao dùng Game ID Checker?

Shop top-up có thể mất tiền khi khách nhập sai player ID, server ID hoặc region. Game ID Checker giúp xác thực tài khoản trước khi thanh toán hoặc xử lý đơn.

| Vấn đề | Giải pháp |
| --- | --- |
| Sai player ID | Kiểm tra tài khoản trước khi thanh toán |
| Khách chưa chắc chắn | Hiển thị nickname trước xác nhận checkout |
| Xử lý đơn thất bại | Chặn ID không hợp lệ trước khi xử lý |
| Hỗ trợ thủ công | Giảm kiểm tra ID lặp lại |
| Nhiều định dạng game | Một API cho nhiều game |
| Khó theo dõi usage | Theo dõi requests và logs trên dashboard |

---

## Game phổ biến

Hơn 200 game checks trong một API.

[Xem tất cả game hỗ trợ](https://volsever.com/health-check)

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

Gửi game slug và query parameters. Dùng `id` cho player ID và `zone` nếu game yêu cầu zone hoặc server ID.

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
| Free Tier | $0.00 / month | 100 requests | Testing và tích hợp ban đầu |
| Pro Tier | $6.99 / month | 2,000 requests | Team nhỏ và production |
| Ultra Tier | $13.99 / month | 10,000 requests | Sản phẩm đang tăng trưởng |
| Unlimited | $27.99 / month | Unlimited | Business volume cao |
| Custom Plan | Contact us | Custom limit | Enterprise hoặc private integration |
| Pay As You Go | 1 coin / check | Wallet based | Traffic không đều |

[Choose a plan](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Telegram](https://t.me/bfwklm)

</div>
