# Comandos de la CLI

`poimen --help` muestra las órdenes de tu versión. Para gestionar sesiones desde una shell externa, abre antes `poimen tui` o deja `poimen daemon` en ejecución en otra terminal de la misma cuenta.

## Encontrar el destino

| Quiero localizar | Comando | Ejemplo de ID |
| --- | --- | --- |
| Un proceso con terminal | `poimen list` | `s1` |
| Un espacio de trabajo | `poimen workspace list` | `w1` |
| Una pestaña | `poimen tab list --workspace w1` | `w1:t1` |
| Un panel | `poimen pane list --workspace w1` | `w1:p1` |
| La sesión de un panel abierto | `poimen pane resolve w1:p1` | `s1` |

Sustituye los identificadores por los de tu instancia. Para abrir una shell nueva en la carpeta actual usa `poimen start --cwd "$PWD" -- /bin/sh`.

Los listados de espacios, pestañas y paneles incluyen el campo `name`. Su valor es `null` si no has asignado una etiqueta. Para dar nombre a un panel usa `poimen pane rename w1:p1 "Servidor"`. Para quitar la etiqueta, repite el comando sin el nombre. En los scripts sigue usando los identificadores.

Si vas a automatizar el inicio, usa `poimen start --request-id revision-42 -- /bin/sh`. Conserva la clave para [recuperar la sesión si se corta la conexión](https://github.com/poimEngine/poimen/wiki/Sesiones). Para consultar el consumo en bytes de una terminal activa, ejecuta `poimen inspect s1`.

### Identificar la sesión de un panel

Si tienes el ID del panel, usa `poimen pane resolve w1:p1`. La respuesta indica el panel en `pane`, la sesión en `session`, su estado en `state.kind` y la máquina, el espacio y la pestaña en `topology`. Usa el ID de sesión con `poimen inspect` para consultar el proceso.

Dentro de una shell administrada, ejecuta `poimen pane resolve --current` para ver dónde estás. Desde otra terminal, pasa el ID explícito. Si recibes `unknown_pane`, vuelve a listar los paneles abiertos.

## Ejecutar una orden y esperar una señal

Elige un **panel con una shell libre**. `pane run` escribe en el programa que tenga el panel. Comprueba el destino antes de enviar texto a un editor o agente.

```bash
poimen pane run w1:p1 "printf 'PANEL_%s\n' OK"
poimen pane wait-output w1:p1 --match PANEL_OK --timeout-ms 3000
poimen pane read w1:p1 --mode recent --lines 6
```

La espera busca `PANEL_OK` durante un máximo de tres segundos. El formato de `printf` evita que el eco del comando contenga la señal completa. Busca `"matched": true` y revisa el campo `text` de la lectura. Si repites la operación, elige una señal distinta. La búsqueda incluye la salida reciente y lo que ya está visible en la pantalla.

Para consultar lo que ya apareció sin esperar texto nuevo, usa una expresión regular y un plazo de cero.

```bash
poimen pane wait-output w1:p1 --regex 'PANEL_[A-Z]+' --timeout-ms 0
```

El campo `match` contiene el texto encontrado. `output_offset` indica la posición en bytes al final de la salida reciente. Por defecto, la espera dura hasta cinco segundos, incluida la conexión. Con cero, Poimen hace una sola consulta y limita la comunicación local a un segundo.

| Si recibes | Qué hacer |
| --- | --- |
| `timeout` | Lee la salida reciente y comprueba el patrón. Puedes repetir `wait-output`. Repetir `pane run` ejecutaría otra vez la orden. |
| `session_exited` | El proceso terminó durante la espera. Revisa la sesión con `poimen inspect`. |
| `permission_denied` | Comprueba que tienes acceso al espacio de trabajo del panel. |

Desde dentro de un panel puedes consultar su pantalla con `poimen pane read --current --mode visible`.

## Seguir los cambios de una tarea

Empieza por comprobar qué operaciones te ofrece el daemon y elige un espacio de trabajo existente.

```bash
poimen control capabilities
poimen workspace list
poimen control list w1
```

El campo `version` indica el protocolo negociado. Con v2, `capabilities` contiene los métodos disponibles para esa conexión. Un agente dentro de un panel puede consultar su espacio y detener sus propias esperas. El SDK de un operador externo también puede registrar o cancelar una ejecución. Con v1 siguen funcionando los comandos habituales de terminal, como `poimen pane resolve w1:p1`.

La lista contiene las tareas, ejecuciones, nodos y resultados que se hayan registrado. Una shell abierta puede tener una lista vacía. Para ver tus terminales usa `poimen pane list --workspace w1`.

### Consultar un recurso

Cada línea de `control list` contiene una página JSON. En `page.items` verás el tipo `kind`, el identificador `uid` y la fase `status.phase` de cada recurso. Con `jq` puedes consultar la primera ejecución que encuentres.

```bash
uid=$(poimen control list w1 | jq -r '.page.items[] | select(.kind=="Run") | .uid' | sed -n '1p')
if [ -n "$uid" ]; then
  poimen control get w1 "$uid"
fi
```

### Esperar el siguiente cambio

El cursor de la última página indica hasta dónde has leído. Consérvalo tal como lo recibes y úsalo desde el mismo espacio y con la misma identidad.

```bash
cursor=$(poimen control list w1 | jq -r '.page.next.watch // empty')
poimen control watch w1 "$cursor"
```

`watch` espera hasta 15 segundos por una actualización. Tras procesar el cambio, guarda `frame.cursor` para la próxima consulta. Si recibes `frame: null`, conserva el cursor anterior. Un latido indica que el lector sigue disponible. Cerrar la espera con `Ctrl+C` deja la tarea en su estado actual.

Si la base de datos está ocupada, el lector puede esperar hasta 2,5 segundos por un bloqueo de SQLite. Este límite es independiente de los 15 segundos para recibir un cambio. Si la consulta falla antes de entregarte un evento, vuelve a usar el último cursor que procesaste.

| Respuesta | Cómo continuar |
| --- | --- |
| `cursor_expired` | Descarta las páginas incompletas y vuelve a listar desde el principio. |
| `forbidden` | Comprueba tu espacio con `poimen pane resolve --current` y utiliza un destino autorizado. |
| `unsupported_version` | Ejecuta `poimen control capabilities`. Para consultar recursos necesitas un daemon que admita v2. |

## Consultas frecuentes

| Objetivo | Comando |
| --- | --- |
| [Inspeccionar una sesión](https://github.com/poimEngine/poimen/wiki/Sesiones) | `poimen inspect s1` |
| [Ver programas de IA disponibles](https://github.com/poimEngine/poimen/wiki/Agentes) | `poimen vendor list` |
| [Ver agentes en un espacio](https://github.com/poimEngine/poimen/wiki/Agentes) | `poimen agent list --workspace w1` |
| [Consultar un rol](https://github.com/poimEngine/poimen/wiki/Roles) | `poimen role show reviewer` |
| [Localizar una guía](https://github.com/poimEngine/poimen/wiki/Skills) | `poimen skill explain poimen-comms` |
| [Consultar un equipo](https://github.com/poimEngine/poimen/wiki/Patrones) | `poimen pattern show feature-flow` |
| [Ver plantillas](https://github.com/poimEngine/poimen/wiki/Patrones) | `poimen catalog list` |
| [Consultar el origen de una skill](https://github.com/poimEngine/poimen/wiki/Skills) | `poimen catalog show skill debug` |
| [Proponer una copia de un rol](https://github.com/poimEngine/poimen/wiki/Roles) | `poimen catalog copy role tester qa` |
| [Previsualizar un flujo](https://github.com/poimEngine/poimen/wiki/Patrones) | `poimen pattern plan revision.toml --revision abc123 -- "Revisar el cambio"` |
| [Ejecutar un flujo local](https://github.com/poimEngine/poimen/wiki/Patrones) | `poimen pattern start revision.toml --workspace w1 --revision abc123 -- "Revisar el cambio"` |
| Consultar su estado | `poimen pattern status w1 "$RUN"` |
| Leer un resultado aceptado | `poimen pattern output w1 "$RUN" review` |
| Reanudar tras revisar la espera | `poimen pattern resume w1 "$RUN"` |
| Cancelar el flujo | `poimen pattern cancel w1 "$RUN"` |
| Entregar desde el agente asignado | `poimen pattern submit < resultado.json` |
| Registrar una consulta del agente | `poimen pattern consult REF` |
| [Ver trabajos y preguntas](https://github.com/poimEngine/poimen/wiki/Trabajo) | `poimen work list w1` |
| Esperar un resultado o una pregunta | `poimen work wait w1 "$RUN" --timeout-ms 30000` |
| Leer una pregunta con el identificador de `pending` | `poimen work question w1 "$Q"` |
| Responder desde el puesto de operador | `poimen work answer w1 "$Q" -- "Usa la serie A"` |
| Obtener el resultado del nodo `review` | `poimen work result w1 "$RUN" review` |
| [Delegar con la CLI y MCP](https://github.com/poimEngine/poimen/wiki/Coordinacion) | `poimen agent coord capacity` |
| [Verificar un resultado](https://github.com/poimEngine/poimen/wiki/Coordinacion#verificar-un-resultado) | `poimen agent coord expect --target revision --key informe-42 --input-revision r42 --format json` |
| [Consultar las herramientas MCP](https://github.com/poimEngine/poimen/wiki/Coordinacion) | `poimen mcp --schema` |
| [Consultar el buzón del panel](https://github.com/poimEngine/poimen/wiki/Mensajes) | `poimen agent inbox --current --unread` |
| [Ver máquinas](https://github.com/poimEngine/poimen/wiki/Equipos-remotos) | `poimen machine list` |
| [Ejecutar una orden con límite compartido](https://github.com/poimEngine/poimen/wiki/Tareas) | `poimen validate --input Cargo.toml -- cargo check` |
| [Consultar la política de memoria](https://github.com/poimEngine/poimen/wiki/Tareas) | `poimen policy 64 1024` |
| [Validar los ajustes](https://github.com/poimEngine/poimen/wiki/Configuracion) | `poimen config check` |

## Usar la salida desde scripts

Las ediciones con `catalog import`, `catalog copy` y `catalog assign` devuelven `status`. Si vale `waiting`, muestra `lines` al operador. Tras su aprobación repite la orden con `--accept` seguido de `receipt`. Comprueba que `status` sea `saved` antes de continuar. Si el estado cambió, vuelve a solicitar la vista previa.

Las operaciones de `workspace`, `tab`, `pane` y `agent` devuelven JSON. Comprueba el código de salida antes de leer los campos. `0` indica éxito, `1` un fallo de ejecución y `2` un uso incorrecto. `list` e `inspect` muestran texto para lectura directa.
