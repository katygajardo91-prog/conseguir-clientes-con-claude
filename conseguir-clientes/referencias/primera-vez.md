# Primera vez

Salúdalo en dos frases: qué va a pasar y que toma unos 5 minutos. Después, en este orden.

## 1 · Preguntas sobre su negocio (una sola vez)
Haz estas preguntas juntas, con un ejemplo corto en cada una:
1. **¿Qué vendes?** (ej.: «sitios web para negocios pequeños»)
2. **¿A quién?** (ej.: «centros de estética y clínicas dentales de Santiago, Chile»). Necesitas rubro, ciudad y país.
3. **¿Qué problema resuelves?** (ej.: «pierden clientes porque no contestan a tiempo»)
4. **¿Qué les puedes mostrar gratis antes de cobrar?** Algo chico que puedas hacer en poco rato (ej.: «un ejemplo de cómo quedaría su página»). Es lo que hace que
   contesten. Si no sabe, propón dos ideas a partir de lo que vende y que elija. Si no quiere ofrecer nada, se deja vacío.
5. **Pégame un mensaje que hayas escrito tú** a un cliente o conocido, sin datos privados (opcional). Sirve para que los mensajes suenen a esa persona y no a un robot.

En el mismo mensaje pide **tu nombre y el de tu negocio** para firmar, y di que la web o el Instagram es opcional.
Si ya trae las respuestas escritas en el primer mensaje, no las vuelvas a preguntar: pide solo lo que falte de las preguntas 1 a 3.
Si una respuesta es muy general («ayudo a empresas a crecer»), pide **una** aclaración concreta: ¿qué le pasa hoy a ese
cliente que tú arreglas? No hagas más rondas.

Crea la carpeta de trabajo (ver `SKILL.md`) y guarda `perfil.md` a partir de `plantillas/perfil.md`. Crea también:
- `contactados.csv` con solo esta línea: `placeId;nombre;telefono;correo;fecha;estado;web;zona;motivo`
- `busquedas.md` con el título `# Búsquedas`
- `aprendizaje.md` a partir de `plantillas/aprendizaje.md`
- `panel.html`: copia exacta de `plantillas/panel.html` (con un solo comando, `cp` o `Copy-Item`; es el único paso que usa la terminal. Si no
  puedes, léela y escríbela igual, sin cambiarle nada)
- `datos/indice.js` con `window.DIAS = [];`

Si ya escribió a algunos negocios antes de usar esta skill y quiere evitarlos, puede pasarte la lista: agrégalos con estado `no contactar`.
Menciónalo en una frase, sin esperar respuesta.

Muéstrale el perfil en pocas líneas y dile que puede cambiarlo cuando quiera, solo pidiéndolo.

## 2 · Conectar Apify
Apify es el ayudante que entra a Google Maps y anota los datos de cada negocio. Comprueba si ya tienes sus herramientas
(por ejemplo `call-actor`). Si las tienes, sáltate este paso. Si no, dale estas instrucciones y espera:
1. Crea tu cuenta gratis en https://apify.com (no pide tarjeta).
2. En Claude abre los conectores: botón **+** junto al cuadro de texto → **Conectores** o **Agregar conectores**. También
   están en https://claude.ai/customize/connectors
3. Busca **Apify**, toca **Conectar**, inicia sesión y acepta.
4. Vuelve aquí y escribe «listo».

Si no aparece en la lista: **Agregar conector personalizado** y pega `https://mcp.apify.com`.

La cuenta y el permiso los hace la persona: tú no creas cuentas, no escribes contraseñas ni pides claves. Si pega una clave
(`apify_api_…`) en el chat, dile que no hace falta, que no la guardarás y que la borre en Apify.

## 3 · Conectar Gmail
Mismo camino: busca **Gmail** → **Conectar** → elige la cuenta con la que vende. Explícale: «Solo voy a dejar borradores. El
botón de enviar lo aprietas tú. También miraré si esos negocios respondieron o si un correo rebotó, para buscar mejor la próxima vez». Si no usa Gmail o no quiere conectarlo, sigue: los correos quedan en el panel para copiar.

## 4 · Comprobar
Si después de conectar no ves las herramientas, pídele que abra una conversación nueva en la misma carpeta y escriba
«Búscame clientes»: los conectores nuevos a veces aparecen recién ahí. El perfil ya quedó guardado.

Para comprobar Apify no hagas una búsqueda de prueba aparte: la primera búsqueda real sirve.

## 5 · Primera búsqueda
Ofrece empezar con **5 clientes** de su rubro y ciudad (unos 10 centavos de dólar del crédito gratis) para que vea
cómo quedan los mensajes antes de pedir más. Con su sí, sigue el flujo de `SKILL.md`. Al mostrar el resultado pregunta:
«¿Los mensajes suenan a ti? ¿Alguno de estos negocios no te sirve?» y guarda lo que corrija (`aprender.md`).
