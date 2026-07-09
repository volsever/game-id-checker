<div align="center">

# Game ID Checker API

### Valide contas de jogos antes do checkout, pagamento ou entrega.

[English](README.md) · [Indonesia](README.id.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · Português BR · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [Tagalog](README.tl.md) · [Malay](README.ms.md)

Game ID Checker by [Volsever](https://volsever.com) verifica player IDs, server IDs, nicknames, regiões e metadados de contas de jogos antes de processar pedidos de recarga.

[Começar](https://volsever.com/register) · [Preços](https://volsever.com/pricing) · [Docs](https://volsever.com/docs) · [Lista de jogos](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

**200+ game checks** · **Subscription & PAYG** · **Planos customizados** · **Feito para lojas de recarga**

</div>

---

## Por que Game ID Checker?

Lojas de recarga perdem dinheiro quando clientes enviam player ID, server ID ou região incorretos. Game ID Checker ajuda a validar a conta antes do pagamento ou entrega.

| Problema | Solução |
| --- | --- |
| Player ID errado | Verifique a conta antes do pagamento |
| Dúvida do cliente | Mostre o nickname antes da confirmação |
| Entrega falhou | Bloqueie IDs inválidos antes do processamento |
| Suporte manual | Reduza verificações repetidas |
| Formatos diferentes | Use uma API para vários jogos |
| Uso pouco claro | Monitore requests e logs no dashboard |

---

## Jogos populares

Mais de 200 game checks disponíveis em uma API.

[Ver todos os jogos suportados](https://volsever.com/health-check)

| Jogo | Identificador |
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

Envie o slug do jogo e query parameters. Use `id` para o player ID e `zone` quando o jogo exigir zone ou server ID.

### Exemplo request

```txt
GET https://gate.volsever.com/proxy/api/game/mobile-legends-wr?id=2071721941&zone=19716
```

### Exemplo response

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

## Preços

| Plano | Preço | Limite diário | Melhor para |
| --- | ---: | ---: | --- |
| Free Tier | $0.00 / mês | 100 requests | Testes e integração inicial |
| Pro Tier | $6.99 / mês | 2,000 requests | Times pequenos e produção |
| Ultra Tier | $13.99 / mês | 10,000 requests | Produtos em crescimento |
| Unlimited | $27.99 / mês | Unlimited | Alto volume |
| Custom Plan | Fale conosco | Custom limit | Enterprise ou integração privada |
| Pay As You Go | 1 coin / check | Wallet based | Tráfego irregular |

[Escolher plano](https://volsever.com/register) · [Preços](https://volsever.com/pricing) · [Telegram](https://t.me/bfwklm)

</div>
