# Comandos de la CLI

`poimen --help` muestra las órdenes de tu versión. Para gestionar sesiones desde una shell externa, abre antes `poimen tui` o deja `poimen daemon` en ejecución en otra terminal de la misma cuenta.

## Encontrar el destino

| Quiero localizar | Comando | Ejemplo de ID |
| --- | --- | --- |
| Un proceso con terminal | `poimen list` | `s1` |
| Un espacio de trabajo | `poimen workspace list` | `w1` |
| Una pestaña | `poimen tab list --workspace w1` | `w1:t1` |
| Un panel | `poimen pane list --workspace w1` | `w1:p1` |

Sustituye los identificadores por los de tu instancia. Para abrir una shell nueva en la carpeta actual usa `poimen start --cwd "$PWD" -- /bin/sh`.

Los listados de espacios, pestañas y paneles incluyen el campo `name`. Su valor es `null` si no has asignado una etiqueta. Para dar nombre a un panel usa `poimen pane rename w1:p1 "Servidor"`. Para quitar la etiqueta, repite el comando sin el nombre. En los scripts sigue usando los identificadores.

Si vas a automatizar el inicio, usa `poimen start --request-id revision-42 -- /bin/sh`. Conserva la clave para [recuperar la sesión si se corta la conexión](https://github.com/poimEngine/poimen/wiki/Sesiones). Para consultar el consumo en bytes de una terminal activa, ejecuta `poimen inspect s1`.

## Ejecutar una orden y esperar una señal

Elige un **panel con una shell libre**. `pane run` escribe en el programa que tenga el panel. Comprueba el destino antes de enviar texto a un editor o agente.

```bash
poimen pane run w1:p1 "printf 'PANEL_%s\n' OK"
poimen pane wait-output w1:p1 --match PANEL_OK --timeout-ms 3000
poimen pane read w1:p1 --mode recent --lines 6
```

La espera busca `PANEL_OK` durante tres segundos. El formato de `printf` evita que el eco del comando contenga la señal completa. Busca `"matched": true` y revisa el campo `text` de la lectura. Si repites la operación, elige una señal distinta para evitar coincidencias con la salida anterior.

Desde dentro de un panel puedes consultar su pantalla con `poimen pane read --current --mode visible`.

## Consultas frecuentes

| Objetivo | Comando |
| --- | --- |
| [Inspeccionar una sesión](https://github.com/poimEngine/poimen/wiki/Sesiones) | `poimen inspect s1` |
| [Ver programas de IA disponibles](https://github.com/poimEngine/poimen/wiki/Agentes) | `poimen vendor list` |
| [Ver agentes en un espacio](https://github.com/poimEngine/poimen/wiki/Agentes) | `poimen agent list --workspace w1` |
| [Consultar un rol](https://github.com/poimEngine/poimen/wiki/Roles) | `poimen role show reviewer` |
| [Localizar una guía](https://github.com/poimEngine/poimen/wiki/Skills) | `poimen skill explain poimen-comms` |
| [Consultar un equipo](https://github.com/poimEngine/poimen/wiki/Patrones) | `poimen pattern show feature-flow` |
| [Consultar el buzón del panel](https://github.com/poimEngine/poimen/wiki/Mensajes) | `poimen agent inbox --current --unread` |
| [Ver máquinas](https://github.com/poimEngine/poimen/wiki/Equipos-remotos) | `poimen machine list` |
| [Ejecutar una orden con límite compartido](https://github.com/poimEngine/poimen/wiki/Tareas) | `poimen validate --input Cargo.toml -- cargo check` |
| [Consultar la política de memoria](https://github.com/poimEngine/poimen/wiki/Tareas) | `poimen policy 64 1024` |
| [Validar los ajustes](https://github.com/poimEngine/poimen/wiki/Configuracion) | `poimen config check` |

## Usar la salida desde scripts

Las operaciones de `workspace`, `tab`, `pane` y `agent` devuelven JSON. Comprueba el código de salida antes de leer los campos. `0` indica éxito, `1` un fallo de ejecución y `2` un uso incorrecto. `list` e `inspect` muestran texto para lectura directa.
