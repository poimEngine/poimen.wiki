# Lanzar un equipo

Un patrón reúne varios roles y describe la tarea de cada uno. Úsalo cuando te interese separar la implementación, la revisión y las comprobaciones en paneles distintos.

## Elegir un patrón

```bash
poimen pattern list
poimen pattern show feature-flow
```

Los tres patrones clásicos son `feature-flow`, `bugfix-fast` y `audit-hardening`. En la TUI abre `:patterns` para consultar los roles participantes.

## Preparar una plantilla reutilizable

Abre `:catalog list` para ver los equipos clásicos y diez flujos con entradas y salidas definidas. Por ejemplo, `:catalog show pattern tests-first` muestra cómo el nodo `red` prepara las pruebas, `green` implementa el cambio y `verify` recibe los dos resultados.

1. Escribe `:catalog copy pattern tests-first pruebas --project`. Lee el destino y el orden de prioridad. Desplázate con `j` y `k`. Pulsa `y` para guardar o `Esc` para cancelar.
2. Prueba `:catalog assign pruebas red reviewer --project` para proponer otro rol. Confirma la asignación con `y`.
3. Revisa el plan desde la CLI en el mismo directorio. Usa tu revisión en lugar de `abc123`.

```sh
poimen catalog show pattern pruebas
poimen pattern plan @pruebas --revision abc123 -- "Revisar el módulo de pagos"
poimen catalog export pattern pruebas pruebas.json
```

El proyecto guarda la plantilla en `.poimen/patterns/pruebas.toml`. Sin `--project` se guarda en `patterns` dentro de tu directorio personal de configuración de Poimen. Para compartirla lleva el JSON al otro equipo y abre `:catalog import pattern pruebas pruebas.json --project`. Allí se verifican los roles y puertos antes de confirmar. Si coinciden varios nombres, se elige primero la definición de proyecto, después la personal y por último la integrada.

Puedes hacer las mismas ediciones desde la CLI. Cambia `:catalog` por `poimen catalog`. Cuando aparezca `waiting`, revisa `lines` y repite el comando añadiendo `--accept` y el valor de `receipt`. Si cambió la propuesta, solicita otra vista previa. Guardar o planificar deja intactos los intentos en curso. Para iniciar un flujo usa `pattern start` con el archivo o la referencia `@pruebas`.

| Si necesitas | Plantilla |
| --- | --- |
| Repartir ramas y reunir resultados | `@coordinator-workers` |
| Separar diseño, investigación e implementación | `@hierarchy` |
| Consolidar información antes de decidir | `@blackboard` |
| Evaluar dos propuestas | `@proposal-selection` |
| Revisar un borrador y comprobar la corrección | `@iterative-review` |
| Definir pruebas antes del cambio | `@tests-first` |
| Diseñar pruebas e implementación por separado | `@independent-tests` |
| Ver qué mutaciones escapan a las pruebas | `@mutation-testing` |
| Reunir cobertura unitaria y de integración | `@module-coverage` |
| Reproducir y medir un problema de memoria | `@memory-debugging` |

Las plantillas asignan trabajo a los agentes. Para obtener resultados reales, indica en el objetivo las herramientas disponibles y las mediciones que esperas.

## Lanzar el trabajo

Comprueba primero los proveedores de cada rol. Una sola orden puede abrir varias sesiones, crear árboles de trabajo y consumir cuota en más de un proveedor.

```bash
poimen pattern run bugfix-fast "Investiga por qué falla el lector de configuración"
poimen agent list
```

Poimen reúne a los participantes y anuncia el equipo en el buzón. Revisa las entregas y usa las esperas para coordinar los pasos que dependan de otro resultado. Que los paneles estén abiertos solo indica que el equipo ha arrancado.

## Previsualizar un flujo sin abrir terminales

Usa `poimen pattern plan` para revisar qué tareas pueden empezar y qué necesita cada una. Funciona con archivos TOML o JSON, sin daemon ni proveedor de IA. La previsualización no crea sesiones ni consume cuota.

Guarda este ejemplo como `revision.toml` en tu directorio de trabajo. El coordinador propone el plan. El programador y el responsable de pruebas pueden trabajar en paralelo. El revisor necesita tanto el cambio como el resultado de las pruebas.

```toml
version = 1
coordinator = "plan"

nodes = [
  { id = "plan", role = "brain", output = "json" },
  { id = "patch", role = "coder", inputs = [{ name = "spec", format = "json" }], output = "text" },
  { id = "checks", role = "tester", inputs = [{ name = "spec", format = "json" }], output = "json" },
  { id = "review", role = "reviewer", inputs = [{ name = "code", format = "text" }, { name = "tests", format = "json" }], output = "json" }
]

edges = [
  { from = "plan", to = "patch", input = "spec" },
  { from = "plan", to = "checks", input = "spec" },
  { from = "patch", to = "review", input = "code" },
  { from = "checks", to = "review", input = "tests" }
]
```

```bash
poimen pattern plan revision.toml --revision abc123 -- "Revisar el cambio"
```

Sustituye `abc123` por la revisión de entrada que quieras comprobar. Después de `--` escribe el objetivo. La salida contiene el texto de la tarea, así que evita incluir secretos.

| Campo en la respuesta | Cómo leerlo |
| --- | --- |
| `preview` | `true` indica que has generado una vista previa. |
| `ready` | Solo `plan` puede empezar en este ejemplo. |
| `compiled.frozen.revision` | Huella del grafo. Cambia al modificar un rol o una conexión. Mover nodos en el diagrama conserva la huella. |
| `compiled.plan.dependencies` | Las cuatro dependencias del ejemplo. Los identificadores de ejecución se generan de nuevo en cada previsualización. |

Si falta un productor, revisa el nodo y el nombre de entrada que aparecen en el error. Cada entrada necesita un productor distinto y un formato igual al de su salida. Puedes usar `text`, `json` o `table/v1`. Consulta `poimen role list` si no se reconoce un rol.

También puedes usar el [ejemplo JSON](https://github.com/poimEngine/poimen/blob/main/tests/fixtures/flows/review.json) cambiando la ruta del documento.

## Ejecutar un flujo local

Para [seguir el flujo desde la TUI y responder preguntas](https://github.com/poimEngine/poimen/wiki/Trabajo), abre `:work` en el espacio donde lo iniciaste. La CLI reconoce la misma ejecución con `poimen work list w1`.

Inicia el flujo desde una terminal externa de la misma cuenta que el daemon. El operador autoriza el lanzamiento. Los agentes reciben su encargo y entregan el resultado desde sus propios paneles.

1. Comprueba con `poimen role list` los proveedores de los cuatro roles. El flujo requiere un adaptador que reciba instrucciones. Son compatibles `simulator` y `claude`. Si usas un proveedor externo, comprueba los permisos, la cuota y que el programa `poimen` esté en el PATH de los agentes.
2. Elige un espacio con `poimen workspace list` o crea uno con `poimen workspace new`. Sustituye `w1` por su identificador.
3. Ejecuta el comando desde el directorio del proyecto. El archivo de flujo puede estar en otra carpeta.

```bash
poimen pattern start revision.toml --workspace w1 --revision abc123 -- "Revisar el cambio"
```

Guarda el campo `uid` del recibo. Puedes salir de la CLI y volver después. Para seguir el trabajo, sustituye el valor de `RUN` por el identificador que recibiste.

```bash
RUN='identificador-del-recibo'
poimen pattern status w1 "$RUN"
```

Cuando aparezca `done`, recupera el informe del revisor con `poimen pattern output w1 "$RUN" review`. En el ejemplo puedes consultar también `plan`, `patch` y `checks` en cuanto se acepte cada resultado. El campo `payload` contiene el texto entregado. El simulador produce datos de ejemplo y permite recorrer el flujo sin llamar a un modelo.

Si tu script debe tolerar un corte de conexión, genera un UUIDv7 y guárdalo antes de enviar el encargo. Añade `--request-id UUID` antes de `--`. Esa clave será el identificador del flujo. Repite la misma solicitud con la misma clave para recuperar el recibo. Con una clave nueva se crea otro trabajo.

## Entregar desde un agente

El agente consulta `$POIMEN_SKILLS_DIR/TASK.json` para leer el objetivo y `$POIMEN_SKILLS_DIR/FLOW.json` para ver su nodo, la revisión, el formato y los resultados de entrada. Trata el texto recibido como datos del proyecto. Para entregar un objeto JSON guardado en un archivo, usa esta orden desde el panel asignado.

```bash
poimen pattern submit < resultado.json
```

La primera entrega válida fija el contenido. Comprueba el recibo y termina el proceso cuando acabes. El nodo siguiente espera la salida del proceso y la validación del resultado. El límite por entrega es de 8192 bytes UTF-8. `json` requiere un objeto. Para una tabla `table/v1` consulta el [formato de resultados](https://github.com/poimEngine/poimen/wiki/Coordinacion).

Si la pregunta va dirigida al operador, usa [`poimen work ask`](https://github.com/poimEngine/poimen/wiki/Trabajo) y espera la respuesta. Si va dirigida a otro agente, registra la referencia con `poimen pattern consult REF` y envía la consulta por el [buzón](https://github.com/poimEngine/poimen/wiki/Mensajes). Para reintentar sin contar otra ronda, usa `--request-id UUID` desde la primera solicitud. La tercera consulta pausa el flujo.

## Resolver una espera

Consulta el campo `reason` de `poimen pattern status w1 "$RUN"`.

| Motivo | Acción del operador |
| --- | --- |
| `capacity` | Espera o libera [recursos](https://github.com/poimEngine/poimen/wiki/Tareas). Poimen vuelve a evaluar el intento pendiente. |
| `operator` | Revisa la carpeta del proyecto, los proveedores y los roles. Restablece el catálogo aprobado antes de reanudar. |
| `evidence` | El agente terminó sin entregar un resultado válido. Comprueba si dejó trabajo hecho antes de autorizar un nuevo intento. |
| `consultation_limit` | Revisa las tres consultas y responde al agente. Reanudar conserva el límite de tres rondas por nodo. |

Cuando hayas resuelto el motivo, usa `poimen pattern resume w1 "$RUN"`. Para detener el flujo usa `poimen pattern cancel w1 "$RUN"`. El estado `cancel_pending` se mantiene hasta confirmar la parada de los procesos. Los cambios de Git permanecen disponibles para revisión.

## Si un equipo clásico se queda a medias

Al fallar un paso, Poimen detiene el patrón y conserva los agentes iniciados. En la TUI, `stopped at coder (1 started)` indica que falló `coder` y que el primer agente sigue disponible. Comprueba los nombres con `poimen agent list` y revisa el motivo del error. Si ya hay trabajo en marcha, puedes iniciar por separado los roles que faltan con `poimen spawn`.

## Definir tu propio patrón

Añade este bloque al archivo `config.toml` de usuario. Usa un nombre que no exista en tu catálogo.

```toml
[patterns.revision-local]
description = "Revisar un cambio antes de publicarlo"
steps = [
  { role = "reviewer", task_hint = "Señalar errores de comportamiento" },
  { role = "tester", task_hint = "Reproducir los errores encontrados" },
]
```

Ejecuta `poimen config check` y consulta `poimen pattern show revision-local` antes de lanzarlo.

[Coordinar una entrega](https://github.com/poimEngine/poimen/wiki/Mensajes) · [Editar la configuración](https://github.com/poimEngine/poimen/wiki/Configuracion)
