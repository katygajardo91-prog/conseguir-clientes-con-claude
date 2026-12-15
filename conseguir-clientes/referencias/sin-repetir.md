# Nunca repetir un negocio

La lista completa está en `contactados.csv`. Vale **para siempre**: no importa si fue ayer o hace un año, en otra búsqueda, con otro rubro
o en otra zona.

```
placeId;nombre;telefono;correo;fecha;estado;web;zona;motivo
ChIJ…;Estética Ejemplo;+56912345678;contacto@ejemplo.cl;2026-12-15;entregado;ejemplo.cl;Providencia;no contestan
```
Una línea por negocio. En `correo` va el que publica el negocio aunque no esté confirmado o no exista: aquí solo sirve para reconocerlo.
Quita los `;` que haya dentro de los textos. Las líneas antiguas pueden terminar en `estado`: siguen sirviendo.
**Nunca borres líneas ni vuelvas a crear el archivo.** Para cambiar un estado, edita solo esa línea.

Estados: `entregado`, `enviado`, `respondió`, `cliente`, `rebotó`, `número no existe`, `no me sirve`, `no contactar` y `repetido` (otra ficha de un negocio que ya
estaba: se anota para reconocerla, pero no se entrega ni se cuenta en los resultados).
**Todos** cuentan como repetidos.

## Antes de buscar
- Si `contactados.csv` no existe pero hay archivos en `datos/`, reconstrúyelo con los negocios de todos esos archivos. No empieces de cero.
- Abre el archivo del último día en `datos/`. Si algún negocio de ahí no está en la lista (se cortó una búsqueda), agrégalo.

## Al filtrar
Compara cada negocio con la lista. Es repetido si coincide **una sola** de estas cosas:
1. `placeId`;
2. teléfono: los últimos 8 números, sin espacios ni signos;
3. correo, sin importar mayúsculas;
4. página web: el dominio, sin `www` (es el mismo negocio con otra sucursal). No cuentan los dominios que usan muchos negocios: Instagram,
   Facebook, WhatsApp, Linktree, Google Sites, Wix y páginas de reservas;
5. nombre casi igual en la misma ciudad («Estética Aurora» y «Centro Estética Aurora SpA»).

Compara también los negocios nuevos **entre ellos**: Google a veces trae dos fichas del mismo.
Si tienes dudas, trátalo como repetido: es mejor perder uno que escribirle dos veces.

Si la lista tiene más de 1.000 líneas, no la leas entera: busca dentro de ella cada `placeId`, teléfono, correo y dominio.

## Al guardar
Justo antes de guardar, vuelve a buscar en la lista los `placeId` que vas a entregar: otra tarea pudo haberla cambiado. Anótalos en
la lista **antes** de crear los borradores y de mostrarle el resultado. Al final comprueba que cada uno aparece una sola vez.
