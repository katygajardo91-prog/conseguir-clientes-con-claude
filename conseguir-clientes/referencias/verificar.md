# Verificar correos y teléfonos

Un correo que rebota daña la cuenta de la persona: sus próximos correos pueden caer en spam. Por eso **solo se crea un borrador si el correo
está confirmado**. Se verifica después de filtrar y elegir a los negocios, nunca a todos los que trajo Google Maps.

## 1 · Verificar los correos
Junta en **una sola llamada** los correos de los negocios elegidos (máximo 2 por negocio: el general y otro de respaldo), con `call-actor`:

```json
{
  "actor": "mu0i/email-verifier",
  "input": { "emails": ["contacto@ejemplo.cl", "hola@otro.cl"] },
  "callOptions": { "maxTotalChargeUsd": 0.10 },
  "waitSecs": 45
}
```
Espera con `get-actor-run` y lee con `get-dataset-items` (campos `email,result,subresult,confidence,didyoumean`).

| Respuesta | Qué haces |
|---|---|
| `result: ok`, sin `mailbox_unconfirmed` | **Verificado.** `correo_estado: "verificado"`. Escribe el correo y crea el borrador. |
| `ok` con `subresult: mailbox_unconfirmed`, `catch_all`, `unknown` o `error` | **Sin confirmar.** No escribas correo ni crees borrador. `correo_estado: "sin_confirmar"`. |
| `invalid` o `disposable` | **No existe.** Deja `correo` vacío. |

- Si el primero no quedó verificado y el de respaldo sí, usa el de respaldo.
- `didyoumean` es una sugerencia: no la uses, sería adivinar.
- No cambies un resultado porque el correo «se ve bien». Si el negocio quedó sin correo verificado, se le escribe por WhatsApp. Si
  tampoco tiene teléfono, no lo entregues.

Cuesta cerca de una décima de centavo de dólar por correo. El plan gratis verifica hasta 100 por día.

**Si falla**, prueba una vez con `bounceverify/bounceverify-email-verifier` (misma entrada y mismo tope). Ahí está verificado solo si
`status` es `valid`, `smtp_valid` es `true`, `is_catch_all` es `false` y `is_disposable` es `false`; `status: invalid` es «no existe» y
todo lo demás, «sin confirmar». Si tampoco funciona, todos quedan sin confirmar: entrega los que tienen teléfono, sin borradores, y díselo.

Di siempre «verificado», nunca «garantizado»: un buzón puede llenarse o cerrarse después.

## 2 · Revisar los teléfonos
Usa solo el que publica el negocio. Déjalo con código de país y sin espacios. Si le faltan o le sobran números para ese país, trátalo
como si no hubiera teléfono. Después decide si puede tener WhatsApp (`buscar.md`). Nadie puede confirmar WhatsApp sin
escribir: no digas que está verificado.

## 3 · Si algo rebota
Los rebotes se encuentran solos al empezar cada búsqueda (`aprender.md`). Ese correo queda como `rebotó` y no se usa nunca más.
Si en los últimos 30 días rebotaron **2 o más**, usa solo los que tengan `confidence: high` y cuéntaselo a la persona.
