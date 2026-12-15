# Dejarlo automático

Hazlo solo cuando ya salió bien **al menos una búsqueda a mano**: así los conectores están probados y los mensajes, aprobados.

## 1 · Confirmar
Necesitas días, hora, cantidad, rubro y ciudad. Lo que no diga, propónlo: lunes a viernes, 9:00, 10 clientes. Dile:
- **El computador tiene que estar encendido, sin suspender y con la app de Claude abierta** a esa hora. Si no, la búsqueda se
  hace después, al volver a abrirla.
- Lo que gasta Apify con esa cantidad (`buscar.md`, «Cuánto cuesta»).

## 2 · Crear la tarea
Si tienes la herramienta para crear tareas programadas **en este computador** (`create_scheduled_task`), créala tú. Lunes a
viernes a las 9:00 es `0 9 * * 1-5`. No uses tareas en la nube: ahí no están ni la carpeta ni el perfil. Si ya existe una tarea
de esta skill, modifícala en vez de crear otra.

Texto de la tarea (completa lo que está entre corchetes, con la ruta completa de la carpeta):

```
Usa la skill conseguir-clientes en modo automático.
Búscame [20] [centros de estética] en [Santiago, Chile].
Carpeta de trabajo: [/Users/ana/clientes-con-claude]
No repitas negocios y usa solo correos verificados.
Deja borradores en Gmail y los WhatsApp en el panel. No envíes nada.
```

Si no tienes esa herramienta, guía a la persona: pestaña **Code** → **Programadas** (Scheduled) → **Nueva tarea** → pegar el
texto de arriba → elegir la carpeta `clientes-con-claude` → activar **Solo en este computador** → días y hora → **Crear**.

## 3 · Probarla una vez (importante)
La primera vez, Claude pide permiso para usar Apify, Gmail y los archivos. Si nadie contesta, la tarea se queda esperando.
Pídele que ahora mismo:
1. abra **Programadas** en la pestaña Code, entre a la tarea, toque el lápiz y elija el modo de permisos **Aceptar ediciones**
   (Accept edits), para que pueda guardar los clientes sin preguntar;
2. toque **Ejecutar ahora** (Run now);
3. en cada permiso elija **Permitir siempre**. Solo para buscar en Apify, leer y crear borradores en Gmail, y guardar en su
   carpeta. **Nunca** para enviar correos.

Avísale que esa prueba es una búsqueda real: gasta crédito y deja clientes nuevos.

## Cambiarla o detenerla
«Cambia la búsqueda a 10 gimnasios en Valparaíso», «pausa mis clientes diarios»: lo haces tú. También puede hacerlo en
**Programadas**.
