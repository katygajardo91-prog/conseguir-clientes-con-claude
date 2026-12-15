# Problemas frecuentes

Explica qué pasó en una frase simple y qué hacer. Reintenta una vez como máximo.

| Lo que pasa | Qué significa | Qué hacer |
|---|---|---|
| «Monthly usage hard limit exceeded» | Se acabó el crédito de Apify de este mes | Se renueva solo con el nuevo ciclo (la fecha está en Apify → Billing). Para seguir antes: plan Starter. No reintentes. |
| No aparecen las herramientas de Apify o Gmail | Falta conectar, o la conversación empezó antes de conectar | `primera-vez.md`, pasos 2 a 4. Abrir una conversación nueva. |
| Apify o Gmail piden iniciar sesión otra vez | La conexión caducó | Conectores → Apify o Gmail → volver a conectar. |
| Cero resultados | Zona muy pequeña o mal escrita | Escribir «zona, ciudad, país» o probar con la ciudad entera. |
| Salen directorios u otros rubros | La palabra es muy general | Usar una más concreta («clínica dental», no «salud») y anotarla en `busquedas.md`. |
| Casi todos repetidos | Esa zona ya se recorrió | Marcarla y pasar a la siguiente. |
| Pocos correos | Muchos negocios no lo publican | Es normal: a esos, por WhatsApp. No inventar correos. |
| WhatsApp dice que el número no existe | Es un teléfono fijo | Llamar, o escribirle por Instagram si aparece. |
| El panel sale vacío | Un archivo de `datos/` quedó mal escrito | Revisar el JSON del último día y corregirlo. No borrar los demás. |
| La tarea no corrió | Computador apagado o suspendido, o Claude cerrado | Corre al volver a abrir. Ajustes de la app → mantener el computador despierto. |
| La tarea quedó esperando | Faltó un permiso | Abrir esa ejecución y elegir «Permitir siempre». |

## Actualizar la skill
Se reemplaza la carpeta `conseguir-clientes` de las skills por la nueva y se vuelve a copiar `plantillas/panel.html` a la carpeta de
trabajo. El perfil y los clientes no se tocan: están en `clientes-con-claude`.
