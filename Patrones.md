# Equipos y flujos (patrones)

Poimen ofrece **dos niveles de orquestación** para trabajar con varios roles en paralelo:

| Tipo | Comando / vista | Qué es | Cuándo usarlo |
| --- | --- | --- | --- |
| **Patrones clásicos** (3 integrados + propios en `config.toml`) | `poimen pattern run` · `:patterns` (`P`) | Lista ordenada de roles que se lanzan en pestañas dedicadas y se presentan en el buzón | Cuando quieres abrir rápido un equipo interactivo y coordinarlo a mano |
| **Flujos tipados gestionados (DAG v1)** (10 plantillas `@...` + archivos TOML/JSON) | `poimen pattern plan` / `start` · `poimen work` · `:work` | Grafo dirigido acíclico con entradas/salidas tipadas (`text`, `json`, `table/v1`), ejecución durable en SQLite, evidencias SHA-256 y preguntas al operador | Cuando quieres un flujo repetible, verificable y recuperable tras desconexiones |

---

## 1. Patrones clásicos (`pattern run`)

Poimen incluye 3 patrones clásicos listos para usar: **`feature-flow`**, **`bugfix-fast`** y **`audit-hardening`**.

```bash
poimen pattern list
poimen pattern show feature-flow
poimen pattern run bugfix-fast "Investiga por qué falla el lector de configuración"
poimen agent list
```

En la TUI, pulsa **`P`** en `NAV` (o `:patterns`) para ver el árbol ASCII del equipo y pulsar `Enter` para lanzarlo.

![Modal Patterns (:patterns) mostrando los patrones integrados y el árbol ASCII de delegación](images/tui-patterns.png)

- Comprueba antes los proveedores configurados para cada rol: un solo patrón abre varias sesiones y puede consumir cuota en varios proveedores.
- Si falla un paso intermedio, Poimen detiene el lanzamiento y conserva los agentes ya iniciados (`stopped at coder (1 started)`), para que puedas revisar el error y completar los pasos restantes con `poimen spawn` sin duplicar trabajo.

### Definir tu propio patrón clásico

Añade una tabla en `~/.config/poimen/config.toml` (o con nombre nuevo en `.poimen/config.toml`; un proyecto no puede sobrescribir un patrón integrado o de usuario):

```toml
[patterns.revision-local]
description = "Revisar un cambio antes de publicarlo"
steps = [
  { role = "reviewer", task_hint = "Señalar errores de comportamiento" },
  { role = "tester", task_hint = "Reproducir los errores encontrados" },
]
```

Comprueba con `poimen config check` y `poimen pattern show revision-local`.

---

## 2. Flujos tipados (DAG v1) y las 10 plantillas integradas

Un **flujo v1** (TOML o JSON de hasta 1 MiB) describe un grafo de nodos con roles y puertos de entrada/salida estrictos, **sin contener comandos, credenciales ni permisos** (los roles se resuelven siempre contra tu catálogo local):

```mermaid
flowchart LR
    plan["plan · brain"] -->|json| patch["patch · coder"]
    plan -->|json| checks["checks · tester"]
    patch -->|text| review["review · reviewer"]
    checks -->|json| review
```

### Las 10 plantillas integradas (`@<nombre>`)

Puedes listarlas con `poimen catalog list` o `:catalog list`:

| Plantilla | Para qué sirve |
| --- | --- |
| `@coordinator-workers` | Repartir ramas en paralelo y consolidar resultados |
| `@hierarchy` | Separar diseño, investigación e implementación por niveles |
| `@blackboard` | Reunir hallazgos compartidos antes de decidir |
| `@proposal-selection` | Comparar y evaluar dos propuestas independientes |
| `@iterative-review` | Revisar un borrador y verificar correcciones |
| `@tests-first` | Escribir pruebas (`red`), implementar (`green`) y verificar (`verify`) |
| `@independent-tests` | Diseñar pruebas e implementación por separado |
| `@mutation-testing` | Identificar qué mutaciones escapan a la suite de pruebas |
| `@module-coverage` | Combinar cobertura unitaria y de integración |
| `@memory-debugging` | Reproducir y medir una regresión de memoria |

### Copiar, personalizar y compartir plantillas con `catalog`

```bash
poimen catalog show pattern tests-first
poimen catalog copy pattern tests-first pruebas --project       # devuelve `waiting` + `receipt`
poimen catalog copy pattern tests-first pruebas --project --accept <RECEIPT>
poimen catalog assign pruebas red reviewer --project            # cambia el rol de un nodo (también con --accept)
poimen catalog export pattern pruebas pruebas.json              # exportar JSON v1 o TOML
poimen catalog import pattern pruebas pruebas.json --project    # importar verificando roles y puertos
```

En la TUI puedes ejecutar los mismos comandos en la paleta (`:catalog copy pattern tests-first pruebas --project`) y aprobar con `y` o cancelar con `Esc`. Los flujos personalizados se guardan en `.poimen/patterns/<nombre>.toml` (proyecto) o `~/.config/poimen/patterns/<nombre>.toml` (usuario), con prioridad `proyecto > usuario > integrado`.

---

## 3. Previsualizar un flujo sin abrir terminales (`pattern plan`)

`poimen pattern plan` valida el grafo y tu catálogo local **sin daemon ni proveedor de IA**, sin crear sesiones ni consumir cuota.

Guarda este flujo de ejemplo como `revision.toml`:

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

Previsualízalo (sustituyendo `abc123` por tu revisión Git):

```bash
poimen pattern plan revision.toml --revision abc123 -- "Revisar el cambio"
# O usando una plantilla del catálogo:
poimen pattern plan @tests-first --revision abc123 -- "Revisar el módulo de pagos"
```

- `ready` indica qué nodos pueden arrancar de inmediato (en el ejemplo, solo `plan`).
- `compiled.frozen.revision` es la huella SHA-256 de la estructura lógica del grafo (mover posiciones visuales no la cambia; cambiar roles o aristas sí).
- Formatos de salida soportados: **`text`**, **`json`** (objeto JSON) y **`table/v1`** (tabla de métricas en milisegundos).
- Se rechazan ciclos, entradas sin productor, formatos incompatibles o roles desconocidos.

---

## 4. Ejecutar un flujo local y seguirlo (`pattern start`)

> **Requisitos:** los roles participantes deben usar un adaptador con capacidad `instructions` (actualmente `simulator` o `claude`). Si usas `claude`, asegúrate de que `poimen` esté en el `PATH` del agente.

Inicia el flujo desde una terminal externa del operador:

```bash
poimen pattern start revision.toml --workspace w1 --revision abc123 -- "Revisar el cambio"
# Guarda el campo `uid` del recibo en RUN:
RUN='<uid-del-recibo>'

poimen pattern status w1 "$RUN"
poimen pattern output w1 "$RUN" review
```

- Puedes pasar `--request-id <UUIDv7>` antes de `--` para hacer idempotente el inicio (si se corta la conexión, repetir con la misma clave devuelve el mismo recibo sin duplicar el trabajo).
- Para una experiencia completa con bandeja de preguntas y resultados en vivo, usa [`poimen work` y `:work`](https://github.com/poimEngine/poimen/wiki/Trabajo).

### Entregar resultados desde un agente de flujo

El agente lee `$POIMEN_SKILLS_DIR/TASK.json` (objetivo) y `$POIMEN_SKILLS_DIR/FLOW.json` (nodo, revisión, formato y entradas aceptadas) y entrega su resultado por entrada estándar (máx. 8.192 bytes UTF-8):

```bash
poimen pattern submit < resultado.json
```

La primera entrega válida fija el contenido de ese intento; el nodo siguiente se desbloquea cuando el proceso sale y Poimen valida la huella y el formato. Para pedir datos al operador usa [`poimen work ask`](https://github.com/poimEngine/poimen/wiki/Trabajo#3-preguntar-al-operador-desde-un-agente); para registrar una consulta a otro agente usa `poimen pattern consult <REF>` (hasta 3 rondas por nodo; la tercera pausa el flujo).

### Resolver pausas, reanudar y cancelar

Consulta `phase` y `reason` con `poimen pattern status w1 "$RUN"`:

| `reason` | Qué ocurrió y cómo actuar |
| --- | --- |
| `capacity` | Falta memoria/plazas; el daemon reevalúa automáticamente al liberarse [recursos](https://github.com/poimEngine/poimen/wiki/Tareas). |
| `operator` | Cambió el directorio, el catálogo o un proveedor; restablece la configuración aprobada y reanuda. |
| `evidence` | El agente terminó sin entregar un resultado válido; revisa qué dejó hecho antes de autorizar un nuevo intento con `resume`. |
| `consultation_limit` | El nodo alcanzó 3 consultas/preguntas; resuelve las dudas y ejecuta `resume` (no concede una cuarta ronda). |

```bash
poimen pattern resume w1 "$RUN"
poimen pattern cancel w1 "$RUN"
```

Durante la cancelación verás `cancel_pending` hasta que Poimen confirme la parada de todos los procesos activos. Los cambios en worktrees Git se conservan para revisión.

---

**Siguientes pasos** · [Consola de trabajo (`work`)](https://github.com/poimEngine/poimen/wiki/Trabajo) · [Mensajes y esperas](https://github.com/poimEngine/poimen/wiki/Mensajes) · [Coordinación por CLI y MCP](https://github.com/poimEngine/poimen/wiki/Coordinacion)
