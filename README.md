# Conseguir clientes con Claude

Una skill gratuita para **Claude Code** que encuentra negocios en Google Maps, lee sus reseñas, te dice **por qué vale la pena
escribirles** y te deja los mensajes listos: borradores en Gmail y textos de WhatsApp para copiar y pegar.

Sirve si les vendes a negocios físicos: clínicas, gimnasios, restaurantes, centros de estética… **Nunca envía nada**: tú revisas y
aprietas enviar.

Por [@kathygajardo](https://www.instagram.com/kathygajardo/)

- **No repite negocios**: guarda la lista de todos los que ya te entregó y la revisa en cada búsqueda.
- **Verifica los correos**: solo crea un borrador si el verificador confirma que el buzón existe.
- **Mensajes que no suenan a venta ni a robot**: cada correo lleva su asunto y parte con un detalle real de ese negocio, conectado con lo que tú
  haces. Antes de entregártelos los pasa por un filtro y reescribe los que servirían para cualquiera.
- **Mejora con el uso**: mira quién te respondió, qué rebotó y cómo cambias los mensajes, y lo aplica en la búsqueda siguiente.

## Qué necesitas
| | Costo |
|---|---|
| [Claude](https://claude.com/download) en tu computador (Mac o Windows), con un plan que incluya Claude Code | Desde el plan [Pro](https://claude.com/pricing) |
| Cuenta de [Apify](https://apify.com), el ayudante que lee Google Maps | Gratis, sin tarjeta: 5 dólares de crédito al mes |
| Tu cuenta de Gmail | Gratis |

## Cómo instalarla
1. Crea una carpeta llamada **clientes-con-claude** en tu computador.
2. Abre la app de Claude, entra a la pestaña **Code** y elige esa carpeta.
3. Copia y pega este mensaje:

```
Instala esta skill para mí: descarga https://github.com/katygajardo91-prog/conseguir-clientes-con-claude/releases/latest/download/conseguir-clientes.zip, descomprímela en mi carpeta personal de skills de Claude (.claude/skills, dentro de mi carpeta de usuario) y dime cuando esté lista.
```

4. Claude te pedirá permiso para descargar y guardar la skill: acéptalo.
5. Cuando diga que está lista, abre una conversación nueva en la misma carpeta.

**Otra forma, sin mensaje:** [descarga el ZIP](https://github.com/katygajardo91-prog/conseguir-clientes-con-claude/releases/latest/download/conseguir-clientes.zip)
y, sin descomprimirlo, súbelo en [Claude → Skills](https://claude.ai/customize/skills) → **+** → **Crear skill** → **Subir una skill**.

## Cómo conectar Apify y Gmail
1. Crea tu cuenta gratis en [apify.com](https://apify.com).
2. Abre los [conectores de Claude](https://claude.ai/customize/connectors).
3. Busca **Apify** → **Conectar** → inicia sesión y acepta.
4. Busca **Gmail** → **Conectar** → elige la cuenta con la que vendes.

No tienes que copiar ninguna clave.

## Cómo usarla
**La primera vez**, escribe:

```
Quiero conseguir clientes
```

Claude te pregunta qué vendes, a quién, qué problema resuelves y qué puedes mostrar gratis. Si además le pegas un mensaje que hayas escrito tú,
copia tu manera de hablar. Respondes una sola vez y lo guarda.

**Para buscar clientes:**

```
Búscame 10 centros de estética en Santiago, Chile
```

**Para que sea automático** (cuando ya te gusten los mensajes):

```
Déjalo como tarea programada: de lunes a viernes a las 9 am, búscame 10 centros de estética en Santiago, Chile
```

Después abre la tarea en **Programadas**, toca **Ejecutar ahora** y elige **Permitir siempre** en cada permiso para buscar, guardar y
crear borradores. Tu computador tiene que estar encendido y con Claude abierto a esa hora.

**Para cambiar algo**, solo dilo: «haz los mensajes más cortos», «trátalos de usted», «ahora busca gimnasios», «no le escribas a este negocio».

## Dónde ves tus clientes
Abre **panel.html**, en tu carpeta **clientes-con-claude**. Ahí está cada negocio con la razón para escribirle, el mensaje de WhatsApp con su
botón de copiar y el correo. Marca **Ya le escribí** para ir avanzando.

## Cómo hacer que busque mejor
- En el panel, elige **¿Qué pasó?** en cada negocio. Después toca **Copiar resultados para Claude** y pégalo en el chat.
- Dile lo que no te sirve y por qué: «no me traigas cadenas», «los de este barrio no me interesan».
- Edita los borradores antes de enviarlos: Claude compara y aprende cómo escribes.

Lo aprendido queda en `aprendizaje.md`, en tu carpeta. Con pocos resultados son solo pistas; mientras más le cuentes, mejor elige.

## Cuánto gasta
Cerca de 1 centavo de dólar por negocio revisado. El plan gratis de Apify alcanza para revisar unos 450 negocios al mes. Verificar un correo
cuesta una décima de centavo, y leer la web de un negocio elegido, un cuarto de centavo. Para entregarte 20 clientes revisa unos 30. Si quieres 20 todos los días hábiles, el crédito gratis dura unas 3 semanas; el plan Starter cuesta 19 dólares al mes.
(Precios de diciembre de 2026: revísalos en [apify.com/pricing](https://apify.com/pricing).)

## Bueno saber
- Muchos negocios no publican su correo. A esos les escribes por WhatsApp.
- Google Maps no dice si un teléfono tiene WhatsApp. El panel avisa cuando parece fijo.
- Un correo verificado puede rebotar igual si el buzón se cierra después, pero el riesgo baja mucho. Los que no se pueden confirmar quedan
  sin borrador, para escribirles por WhatsApp.
- Claude puede equivocarse: lee cada mensaje antes de enviarlo. Ofrece solo lo que de verdad puedas cumplir.
- Escribe a pocos, con un motivo real, y respeta a quien pida que no le escribas más. Revisa las reglas de tu país sobre contacto comercial.
- Tu perfil y tus clientes quedan en tu computador. Claude, Apify (con sus herramientas de Google Maps y de verificación de correos) y Gmail
  procesan lo necesario para hacer el trabajo. En Gmail solo busca los mensajes de los negocios que te entregó y los avisos de rebote.

## Cómo actualizarla
Si ya la tenías, pega otra vez el mensaje de instalación y di «reemplaza la versión anterior». Tu perfil y tus clientes no se pierden.

## Licencia
[MIT](LICENSE). Apify, Google Maps, Gmail y WhatsApp son de sus dueños; esta skill no está afiliada a ellos.
