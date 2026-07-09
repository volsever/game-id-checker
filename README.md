<div align="center">

# Game ID Checker API

### Validate game accounts before checkout, payment, or fulfillment.

English · [Indonesia](README.id.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Português BR](README.pt-BR.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [Tagalog](README.tl.md) · [Malay](README.ms.md)

Game ID Checker by [Volsever](https://volsever.com) checks player IDs, server IDs, nicknames, regions, and game-specific account metadata before processing top-up orders.

[Start Checking](https://volsever.com/register) · [View Pricing](https://volsever.com/pricing) · [Read Docs](https://volsever.com/docs) · [All Game List](https://volsever.com/health-check) · [Contact Telegram](https://t.me/bfwklm)

**200+ game checks** · **Subscription & PAYG** · **Custom plans available** · **Built for top-up stores**

</div>

---

## Why Game ID Checker?

Top-up businesses lose money when customers submit the wrong player ID, server ID, or region. Game ID Checker helps you validate account details before the order is paid or fulfilled.

| Problem               | How Game ID Checker helps                     |
| --------------------- | --------------------------------------------- |
| Wrong player ID       | Verify account details before payment         |
| Customer uncertainty  | Show nickname before checkout confirmation    |
| Failed fulfillment    | Block invalid IDs before orders are processed |
| Manual support work   | Reduce repeated ID-checking by your team      |
| Multiple game formats | Use one API for many game validation flows    |
| Unclear usage         | Monitor requests and logs from the dashboard  |

---

## Built for game commerce

Game ID Checker is designed for businesses that sell game credits, vouchers, diamonds, coins, and other digital game products.

| Best for             | Use case                                          |
| -------------------- | ------------------------------------------------- |
| Game top-up stores   | Validate account details before accepting payment |
| Digital marketplaces | Add player verification to product checkout       |
| Resellers            | Reduce wrong-account fulfillment issues           |
| Automation tools     | Connect validation to internal workflows          |
| Merchant platforms   | Offer game account checking to sellers            |
| Support teams        | Confirm customer account details faster           |

---

## Popular supported checks

More than 200 game checks are available through one API.

[View all supported game checks](https://volsever.com/health-check)

| Game             | Common identifier   |
| ---------------- | ------------------- |
| Mobile Legends   | User ID + Server ID |
| Free Fire Global | Player ID           |
| PUBG Mobile      | Player ID           |
| Genshin Impact   | UID + Server        |
| Honkai           | UID + Server        |
| Valorant         | Riot ID / Region    |
| Honor of Kings   | Player ID           |
| Blood Strike     | Player ID           |

---

## API endpoint

```txt
GET https://gate.volsever.com/proxy/api/game/[slug]
```

Send the game slug and player identifier using query parameters. Use `id` for the player ID and `zone` when the game requires a zone or server ID.

| Query  | Required | Description                                                   |
| ------ | -------- | ------------------------------------------------------------- |
| `id`   | Yes      | Player ID, UID, or account identifier                         |
| `zone` | Optional | Zone ID, server ID, or region value for games that require it |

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

Use the response to continue checkout, block invalid IDs, or show the username before payment confirmation.

---

## Key features

| Feature                 | Benefit                                                      |
| ----------------------- | ------------------------------------------------------------ |
| Pre-checkout validation | Let customers fix incorrect IDs before an order is created   |
| Unified response format | Handle validity, nickname, region, and metadata consistently |
| API key access          | Secure your integration with API keys                        |
| Usage logs              | Track request volume and validation activity                 |
| Dashboard monitoring    | Review API usage from your Volsever account                  |
| Flexible billing        | Use subscription plans or Pay As You Go wallet credits       |

---

## Pricing

| Plan          |          Price |     Daily limit | Best for                                                        |
| ------------- | -------------: | --------------: | --------------------------------------------------------------- |
| Free Tier     |  $0.00 / month |    100 requests | Testing and early integration                                   |
| Pro Tier      |  $6.99 / month |  2,000 requests | Small teams and production API usage                            |
| Ultra Tier    | $13.99 / month | 10,000 requests | Growing products and automation workflows                       |
| Unlimited     | $27.99 / month |       Unlimited | High-volume businesses with private allocation                  |
| Custom Plan   |     Contact us |    Custom limit | Enterprise volume, special integration, or private requirements |
| Pay As You Go | 1 coin / check |    Wallet based | Irregular traffic or early-stage stores                         |

### Plan highlights

| Plan          | Included                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------------- |
| Free Tier     | Basic API access                                                                                              |
| Pro Tier      | Production API access, usage dashboard                                                                        |
| Ultra Tier    | Higher throughput, priority usage monitoring                                                                  |
| Unlimited     | Private manual assignment, internal recovery plan, priority support, free add-game request or similar support |
| Custom Plan   | Custom request limit, private support, special integration, and tailored pricing                              |
| Pay As You Go | No monthly subscription, prepaid wallet credits, 1 USD = 15,000 coins                                         |

[Choose a plan](https://volsever.com/register) · [View full pricing](https://volsever.com/pricing) · [Contact on Telegram](https://t.me/bfwklm)

---

## FAQ

### What does Game ID Checker verify?

It verifies whether a submitted game account identifier is valid. Depending on the game, the response may include nickname, server, region, and other account metadata.

### When should I call the API?

Call the API before payment or fulfillment. This lets customers confirm the correct account before the order is processed.

### Does Game ID Checker deliver top-ups?

No. Game ID Checker validates account information only. You can use it before your own top-up, payment, or fulfillment flow.

### Do I need an SDK?

No SDK is required. You can call the API from any backend that supports HTTP requests.

### Which pricing model should I choose?

Use a subscription plan for predictable daily volume. Use Pay As You Go if your traffic is irregular or you want to test before subscribing. For custom volume or private integration, contact us on [Telegram](https://t.me/bfwklm).

---

<div align="center">

## Start validating game accounts

Create an API key and reduce wrong-ID orders before they reach payment or fulfillment.

[Start Free](https://volsever.com/register) · [View Pricing](https://volsever.com/pricing) · [Read API Docs](https://volsever.com/docs) · [All Game List](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

</div>
