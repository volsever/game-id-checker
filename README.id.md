<div align="center">

# Game ID Checker API

### Validasi akun game sebelum checkout, pembayaran, atau fulfillment.

[English](README.md) · Indonesia · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Português BR](README.pt-BR.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [Tagalog](README.tl.md) · [Malay](README.ms.md)

Game ID Checker by [Volsever](https://volsever.com) membantu mengecek player ID, server ID, nickname, region, dan metadata akun game sebelum order top-up diproses.

[Mulai Cek](https://volsever.com/register) · [Lihat Harga](https://volsever.com/pricing) · [Dokumentasi](https://volsever.com/docs) · [Semua Game](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

**200+ game checks** · **Subscription & PAYG** · **Custom plan tersedia** · **Dibuat untuk toko top-up**

</div>

---

## Kenapa Game ID Checker?

Bisnis top-up bisa rugi ketika customer salah memasukkan player ID, server ID, atau region. Game ID Checker membantu validasi akun sebelum order dibayar atau diproses.

| Masalah | Solusi |
| --- | --- |
| Player ID salah | Cek detail akun sebelum pembayaran |
| Customer ragu | Tampilkan nickname sebelum konfirmasi checkout |
| Fulfillment gagal | Blok ID tidak valid sebelum order diproses |
| Support manual | Kurangi pengecekan ID berulang oleh tim |
| Format game berbeda | Gunakan satu API untuk banyak game |
| Usage tidak jelas | Pantau request dan log dari dashboard |

---

## Cocok untuk bisnis game

| Cocok untuk | Use case |
| --- | --- |
| Toko top-up game | Validasi akun sebelum menerima pembayaran |
| Marketplace digital | Tambahkan verifikasi player di checkout |
| Reseller | Kurangi masalah salah akun |
| Automation tools | Hubungkan validasi ke workflow internal |
| Merchant platform | Sediakan fitur cek akun game untuk seller |
| Tim support | Konfirmasi detail akun customer lebih cepat |

---

## Game populer

Lebih dari 200 game checks tersedia dalam satu API.

[lihat semua game yang didukung](https://volsever.com/health-check)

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

Gunakan slug game dan query parameter. `id` untuk player ID, `zone` jika game membutuhkan zone atau server ID.

| Query | Wajib | Deskripsi |
| --- | --- | --- |
| `id` | Ya | Player ID, UID, atau identifier akun |
| `zone` | Opsional | Zone ID, server ID, atau region jika dibutuhkan |

### Contoh request

```txt
GET https://gate.volsever.com/proxy/api/game/mobile-legends-wr?id=2071721941&zone=19716
```

```js
const response = await fetch(
  "https://gate.volsever.com/proxy/api/game/mobile-legends-wr?id=2071721941&zone=19716",
);

const result = await response.json();
```

### Contoh response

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

## Fitur utama

| Fitur | Benefit |
| --- | --- |
| Validasi sebelum checkout | Customer bisa memperbaiki ID sebelum order dibuat |
| Format response seragam | Tangani validitas, nickname, region, dan metadata dengan mudah |
| API key access | Amankan integrasi dengan API key |
| Usage logs | Pantau volume request dan aktivitas validasi |
| Dashboard monitoring | Review penggunaan API dari akun Volsever |
| Billing fleksibel | Gunakan subscription atau Pay As You Go |

---

## Pricing

| Plan | Harga | Limit harian | Cocok untuk |
| --- | ---: | ---: | --- |
| Free Tier | $0.00 / bulan | 100 requests | Testing dan integrasi awal |
| Pro Tier | $6.99 / bulan | 2,000 requests | Tim kecil dan production API |
| Ultra Tier | $13.99 / bulan | 10,000 requests | Produk berkembang dan automation |
| Unlimited | $27.99 / bulan | Unlimited | Bisnis volume tinggi |
| Custom Plan | Hubungi kami | Custom limit | Enterprise, integrasi khusus, kebutuhan private |
| Pay As You Go | 1 coin / check | Wallet based | Traffic tidak tetap atau tahap awal |

[Choose a plan](https://volsever.com/register) · [View pricing](https://volsever.com/pricing) · [Contact Telegram](https://t.me/bfwklm)

---

## FAQ

### Apa yang diverifikasi Game ID Checker?

Game ID Checker memverifikasi apakah identifier akun game valid. Tergantung game, response bisa berisi username, server, region, dan metadata lain.

### Kapan API dipanggil?

Panggil API sebelum pembayaran atau fulfillment agar customer bisa memastikan akun yang benar.

### Apakah Game ID Checker mengirim top-up?

Tidak. Game ID Checker hanya memvalidasi informasi akun.

### Butuh SDK?

Tidak. API bisa dipanggil dari backend apa pun yang mendukung HTTP request.

---

<div align="center">

## Mulai validasi akun game

[Daftar Gratis](https://volsever.com/register) · [Pricing](https://volsever.com/pricing) · [Docs](https://volsever.com/docs) · [All Game List](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

</div>
