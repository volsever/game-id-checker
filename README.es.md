<div align="center">

# Game ID Checker API

### Valida cuentas de juego antes del checkout, pago o entrega.

[English](README.md) · [Indonesia](README.id.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · Español · [Português BR](README.pt-BR.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [Tagalog](README.tl.md) · [Malay](README.ms.md)

Game ID Checker by [Volsever](https://volsever.com) verifica player IDs, server IDs, nicknames, regiones y metadata de cuentas de juego antes de procesar órdenes de recarga.

[Empezar](https://volsever.com/register) · [Precios](https://volsever.com/pricing) · [Docs](https://volsever.com/docs) · [Lista de juegos](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

**200+ game checks** · **Subscription & PAYG** · **Planes personalizados** · **Creado para tiendas de recargas**

</div>

---

## ¿Por qué Game ID Checker?

Los negocios de recargas pierden dinero cuando el cliente ingresa mal el player ID, server ID o región. Game ID Checker ayuda a validar la cuenta antes del pago o la entrega.

| Problema | Solución |
| --- | --- |
| Player ID incorrecto | Verifica la cuenta antes del pago |
| Duda del cliente | Muestra el nickname antes de confirmar el checkout |
| Entrega fallida | Bloquea IDs inválidos antes de procesar órdenes |
| Soporte manual | Reduce verificaciones repetidas por tu equipo |
| Formatos diferentes | Usa una API para muchos juegos |
| Uso poco claro | Monitorea requests y logs desde el dashboard |

---

## Ideal para comercio gaming

| Ideal para | Caso de uso |
| --- | --- |
| Tiendas de recargas | Validar cuentas antes de aceptar pagos |
| Marketplaces digitales | Agregar verificación de jugador al checkout |
| Revendedores | Reducir problemas por cuentas incorrectas |
| Automatización | Conectar validación a flujos internos |
| Plataformas merchant | Ofrecer verificación de cuentas a vendedores |
| Equipos de soporte | Confirmar cuentas de clientes más rápido |

---

## Juegos populares

Más de 200 game checks disponibles en una API.

[Ver todos los juegos soportados](https://volsever.com/health-check)

| Juego | Identificador |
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

Envía el slug del juego y los query parameters. Usa `id` para el player ID y `zone` si el juego requiere zona o server ID.

| Query | Requerido | Descripción |
| --- | --- | --- |
| `id` | Sí | Player ID, UID o identificador de cuenta |
| `zone` | Opcional | Zone ID, server ID o región |

### Ejemplo request

```txt
GET https://gate.volsever.com/proxy/api/game/mobile-legends-wr?id=2071721941&zone=19716
```

```js
const response = await fetch(
  "https://gate.volsever.com/proxy/api/game/mobile-legends-wr?id=2071721941&zone=19716",
);

const result = await response.json();
```

### Ejemplo response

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

## Precios

| Plan | Precio | Límite diario | Ideal para |
| --- | ---: | ---: | --- |
| Free Tier | $0.00 / mes | 100 requests | Pruebas e integración inicial |
| Pro Tier | $6.99 / mes | 2,000 requests | Equipos pequeños y producción |
| Ultra Tier | $13.99 / mes | 10,000 requests | Productos en crecimiento y automatización |
| Unlimited | $27.99 / mes | Unlimited | Negocios de alto volumen |
| Custom Plan | Contáctanos | Límite custom | Enterprise, integración especial o requisitos privados |
| Pay As You Go | 1 coin / check | Wallet based | Tráfico irregular o tiendas nuevas |

[Elegir plan](https://volsever.com/register) · [Precios](https://volsever.com/pricing) · [Telegram](https://t.me/bfwklm)

---

<div align="center">

## Empieza a validar cuentas de juego

[Start Free](https://volsever.com/register) · [Docs](https://volsever.com/docs) · [Lista de juegos](https://volsever.com/health-check) · [Telegram](https://t.me/bfwklm)

</div>
