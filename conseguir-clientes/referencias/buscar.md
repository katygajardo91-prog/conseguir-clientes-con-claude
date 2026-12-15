# Buscar en Google Maps con Apify

## Elegir la zona (para que cada día haya negocios nuevos)
Google Maps devuelve siempre los mismos negocios si se busca lo mismo, y Apify los cobra igual. Por eso se busca **por zonas**.

La primera vez que se pide un rubro y una ciudad, escribe en `busquedas.md` una lista de 8 a 20 zonas reales (comunas,
barrios, distritos o colonias), empezando por las que tienen más negocios de ese rubro:

```
## centros de estética · Santiago, Chile
Palabras: centro de estética | clínica estética | depilación láser
- [x] Providencia · centro de estética · 2026-12-15 · 30 vistos, 12 nuevos
- [ ] Las Condes · centro de estética
- [ ] Ñuñoa · centro de estética
```

- Cada búsqueda usa **la primera sin marcar** y después la marca.
- Cuando se acaban, se repite la lista con la palabra siguiente.
- Una zona marcada no se vuelve a buscar con la misma palabra: traería los mismos negocios y se pagarían de nuevo.
- `aprendizaje.md` puede cambiar el orden de las que faltan.
- Cuando se acaban todas las palabras, agrega zonas vecinas reales de la misma ciudad o región. Si ya no quedan, dile a la persona que esa
  ciudad está recorrida y proponle otra ciudad o rubro. Nunca rellenes con negocios ya entregados.
- En una ciudad pequeña basta una zona: la ciudad entera.
- Si la persona pide una zona concreta, se usa esa.

## Llamar a Apify
Herramienta `call-actor` del conector de Apify, con el actor **`compass/crawler-google-places`** (Google Maps Scraper).
`N` = clientes que faltan × 1,5, redondeado hacia arriba (mínimo 8, máximo 60).

```json
{
  "actor": "compass/crawler-google-places",
  "input": {
    "searchStringsArray": ["centro de estética"],
    "locationQuery": "Providencia, Santiago, Chile",
    "maxCrawledPlacesPerSearch": 30,
    "language": "es-419",
    "scrapeContacts": true,
    "scrapePlaceDetailPage": true,
    "maxReviews": 5,
    "reviewsSort": "lowestRanking",
    "reviewsOrigin": "google",
    "scrapeReviewsPersonalData": false,
    "maxImages": 0
  },
  "callOptions": { "maxTotalChargeUsd": 0.45 },
  "waitSecs": 45
}
```

- **Una sola palabra y una sola zona por llamada.** `N` es por palabra: con tres palabras se paga el triple.
- `maxTotalChargeUsd` = `N × 0,015`. Es el tope de gasto: no lo quites nunca.
- `scrapePlaceDetailPage` trae horarios, temas de las reseñas, preguntas y novedades. No cuesta más: ese cobro ya va incluido al pedir reseñas.
- `language`: `es-419` en Latinoamérica, `es` en España, o el idioma del país.
- No actives nada más (leads de empresas, redes sociales, verificación de correos, filtros) **en este actor**: se cobra aparte y en el plan
  gratis es caro. Los correos se verifican después, con otro más barato. `maximumLeadsEnrichmentRecords` siempre en 0 o sin poner.
- Si cambió el formato y Apify rechaza la entrada, mira el esquema con `fetch-actor-details` y ajusta. No cambies a otro actor
  sin decírselo a la persona.

Suele tardar entre 1 y 5 minutos. Si no terminó, consulta con `get-actor-run` (`waitSecs: 45`) hasta que termine. **Nunca lances
la misma búsqueda de nuevo mientras la primera sigue corriendo**: se paga dos veces. Si termina con error o por el tope,
usa los resultados que alcanzó a guardar.

## Leer los resultados
`get-dataset-items` con el `datasetId`, de 10 en 10 (`limit: 10`, `offset: 0, 10, 20…`), y solo estos campos:

`title,placeId,categoryName,address,city,website,phoneUnformatted,emails,instagrams,totalScore,reviewsCount,reviewsDistribution,permanentlyClosed,temporarilyClosed,url,reviews,reviewsTags,openingHours,description,additionalInfo,questionsAndAnswers,ownerUpdates,tableReservationLinks`

No todos los negocios traen todo: lo que falte, no se supone.

De cada reseña importan `text`, `stars`, `publishedAtDate` y `responseFromOwnerText`. Llegan primero las de peor nota, así que
mira siempre la fecha y compárala con `totalScore`: una queja de hace 4 años en un negocio con 4,8 no es un problema actual.

El correo viene de la web del negocio (`emails`). Muchos negocios no tienen: es normal, a esos se les escribe por WhatsApp.
Si hay varios, prefiere el general del negocio (contacto@, hola@, info@) que tenga el mismo dominio de su web, o un Gmail
con el nombre del negocio. Todavía no está confirmado: falta verificarlo (`verificar.md`). Descarta correos de ejemplo, de la empresa que hizo la web o de plataformas.

### Conocer el negocio (solo los que pasaron el filtro)
De aquí sale lo que hace personal al mensaje (`mensajes.md`):
- `reviewsTags`: los temas que más repiten los clientes y cuántas veces. Es lo que el negocio hace bien, en palabras de su gente.
- `openingHours`: cuándo cierran. `questionsAndAnswers`: qué les preguntan. `ownerUpdates`: qué hay de nuevo.
- `responseFromOwnerText`: si responden, cómo hablan y, a veces, el nombre de quien firma.
- **Su web**, si es propia (no Instagram, Facebook ni Linktree). Lee solo la página de inicio, una vez por negocio, con `call-actor`:

```json
{
  "actor": "apify/rag-web-browser",
  "input": { "query": "https://…", "maxResults": 1, "outputFormats": ["markdown"], "removeElementsCssSelector": "script, style, noscript, svg" },
  "callOptions": { "maxTotalChargeUsd": 0.01 },
  "waitSecs": 45
}
```

Mira qué ofrecen, cómo se reserva o se pide y quién atiende. Cuesta un cuarto de centavo. Si no abre, sigue sin ella y no repitas. **Que algo no aparezca en lo que leíste no prueba que no
exista**: si tu razón depende de eso, dilo como «no encontré» o pregúntalo. Además, solo ves **texto**: no digas nada de
fotos, colores, diseño ni de cómo se ve la página o la ficha.

### ¿Ese teléfono puede tener WhatsApp?
Google Maps no lo dice. Guíate por el número y pon `tipo_telefono`:

| País | Celular (`movil`) |
|---|---|
| Chile | +56 9… |
| Argentina | +54 9… (Google a veces no pone el 9: `no se sabe`) |
| Colombia | +57 3… |
| Perú | +51 9… |
| Ecuador | +593 9… |
| España | +34 6… o 7… |
| México y otros | no se distingue: `no se sabe` |

Los que claramente son de casa u oficina van como `fijo`: algunos negocios igual tienen WhatsApp ahí.

## Cuánto cuesta (precios de diciembre de 2026; pueden cambiar)
Cerca de **1 centavo de dólar por negocio revisado** en el plan gratis, que trae 5 dólares al mes: unos 450 negocios. Verificar un correo suma una décima de centavo, y leer la web de un negocio elegido, un cuarto de centavo.
Para entregar 20 clientes se revisan unos 30 (unos 30 centavos). Si la persona quiere 20 **todos** los días hábiles, el plan
gratis alcanza para unas 3 semanas al mes. Dile eso cuando programe la tarea, y las dos salidas: pedir 10 al día o pasar al plan
Starter (19 dólares al mes). La decisión y el pago son suyos.

## Guardar
`<id>` es la fecha de hoy (`2026-12-15`). Si ya hay una búsqueda de hoy, agrega `-2`, `-3`…

`datos/<id>.js`:
```js
window.CLIENTES = window.CLIENTES || {};
window.CLIENTES["2026-12-15"] = {
  "busqueda": "Centros de estética en Providencia, Santiago",
  "clientes": [
    {
      "placeId": "ChIJ…", "nombre": "…", "categoria": "…", "direccion": "…",
      "nota": 4.2, "resenas": 87,
      "web": "https://…", "maps": "https://…", "instagram": "https://…",
      "prioridad": "alta",
      "razon": "Tres reseñas de este año dicen que nadie contesta el WhatsApp.",
      "evidencia": "«Escribí dos veces y nunca respondieron» (octubre de 2026)",
      "telefono": "+56912345678", "tipo_telefono": "movil",
      "whatsapp": "Hola, …",
      "correo": "contacto@…", "correo_estado": "verificado", "asunto": "…", "mensaje_correo": "…",
      "borrador": false
    }
  ]
};
```
- Tiene que ser JSON válido: comillas dobles escapadas (`\"`) y saltos de línea como `\n`.
- Lo que no hay va como `""`, nunca con un dato supuesto.
- Con `correo_estado: "sin_confirmar"`, `asunto` y `mensaje_correo` van vacíos y `borrador` en `false`.
- `evidencia`: frase textual y corta de la reseña, con mes y año, sin el nombre de quien la escribió. Si la razón no viene
  de una reseña, di de dónde («Su ficha de Google Maps no tiene web»).
- `maps`: el campo `url`.

`datos/indice.js`, con el más nuevo primero y sin borrar los anteriores:
```js
window.DIAS = ["2026-12-15", "2026-12-14"];
```

`contactados.csv`: formato y comprobaciones en `sin-repetir.md`.
