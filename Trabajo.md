# Consola de trabajo (`work`)

`poimen work` (CLI) y `:work` (TUI) son la consola unificada para lanzar, supervisar, responder preguntas y recoger resultados verificados de los [flujos gestionados](https://github.com/poimEngine/poimen/wiki/Patrones#2-flujos-tipados-dag-v1-y-las-10-plantillas-integradas) que corren en el daemon local.

> **Diferencia rápida:**
> - `:work` / `poimen work` → flujos gestionados (`Task`/`Run`/`Node`/preguntas/evidencias).
> - `:tasks` → procesos vivos, PIDs y consumo de RAM.
> - `:chat` / `poimen thread` → conversaciones directas con un agente ACP.

## 1. Lanzar y seguir un trabajo desde la CLI

Desde una terminal externa del operador en el directorio del proyecto (sustituye `w1` por un espacio de `poimen workspace list` y `abc123` por tu revisión):

```bash
# Previsualizar primero (sin lanzar nada)
poimen pattern plan @tests-first --revision abc123 -- "Revisar el módulo de pagos"

# Enviar el trabajo al daemon (alias de `pattern start`)
poimen work submit @tests-first --workspace w1 --revision abc123 -- "Revisar el módulo de pagos"
```

Guarda el `uid` del recibo en `RUN` y sigue su progreso:

```bash
RUN='<uid-del-recibo>'

poimen work list w1                                # todos los trabajos del espacio
poimen work show w1 "$RUN"                         # estado, nodos y preguntas pendientes/respondidas
poimen work wait w1 "$RUN" --timeout-ms 30000      # bloquea hasta pregunta, pausa o estado final
poimen work result w1 "$RUN" verify                # leer el resultado verificado de un nodo terminado
```

- `work wait` sale inmediatamente si aparece una pregunta para ti, una espera del controlador (`waiting`) o un estado final (`done`/`error`/`cancelled`). Si vence el plazo devuelve `"timed_out": true` y el flujo continúa trabajando en el daemon.
- `work result` devuelve el `payload`, `format`, `input_revision`, `attempt_uid` y huella `sha256`.
- Para cancelar o reanudar: `poimen work cancel w1 "$RUN"` y `poimen work resume w1 "$RUN"`.

## 2. Continuar y responder desde la TUI (`:work`)

En `poimen tui`, abre la consola desde la paleta (`Ctrl-b :` o `:` en `NAV`):

- **`:work`** (espacio activo) o **`:work w1`** (espacio concreto): abre la bandeja priorizando primero los trabajos con preguntas pendientes (`?`).
- **`:work submit @tests-first abc123 Revisar pagos`**: muestra una vista previa de confirmación (directorio, nodos, entradas, roles y límites); pulsa `y` para lanzar o `Esc` para cancelar.

![Consola :work en la TUI mostrando los nodos de un flujo @tests-first](images/tui-work.png)

### Atajos dentro de `:work`

| Acción | Teclas |
| --- | --- |
| Mover la selección | `j` / `k` o flechas |
| Responder una pregunta marcada con `?` | `a` o `Enter`, escribe una línea (hasta 8.192 bytes) y pulsa `Enter` (`Ctrl-u` borra, `Esc` descarta) |
| Leer una respuesta guardada o la evidencia de un nodo terminado | `Enter` sobre la fila (`j`/`k` para desplazar, `Esc`/`q` para volver) |
| Cancelar el trabajo seleccionado | `x` y confirmar con `y` |
| Reanudar un trabajo en espera | `r` y confirmar con `y` |
| Cerrar la consola | `Esc` o `q` |

## 3. Preguntar al operador desde un agente

Durante un intento activo de un flujo gestionado, un agente puede hacer una pregunta directa al operador sin salir del proceso:

```bash
# Desde el panel del agente:
poimen work ask -- "¿Qué serie de referencia debo usar para la comparativa?"
```

El agente guarda `question_uid` en `Q`, mantiene su proceso vivo y espera la respuesta:

```bash
poimen work question "$POIMEN_WORKSPACE_ID" "$Q" --wait-ms 15000
```

- Si `question.phase` sigue en `waiting`, repite la espera.
- Cuando pasa a `satisfied`, el agente lee `question.answer` como dato y entrega su salida final con `poimen pattern submit`.

### Responder desde la CLI (alternativa a la TUI)

Si el operador no tiene la TUI abierta, toma el identificador `Q` del campo `pending` de `poimen work show w1 "$RUN"`:

```bash
poimen work question w1 "$Q"
poimen work answer w1 "$Q" -- "Usa la serie A"
```

### Reglas y límites de las preguntas
- Una línea de hasta **8.192 bytes UTF-8** por pregunta y por respuesta. Evita secretos en argumentos.
- Responder **no concede nuevos permisos** al agente.
- Cada intento admite **una pregunta pendiente** a la vez y bloquea `pattern submit` mientras esté abierta.
- Las preguntas (`work ask`) y las consultas a otros agentes (`pattern consult`) comparten el **límite de 3 rondas por nodo**; al llegar a la tercera, además de responder, el operador debe reanudar el flujo (`resume`).
- Usa `--request-id <UUIDv7>` antes de `--` en `submit`, `ask` o `answer` si necesitas reintentos idempotentes en scripts.
- Solo la primera respuesta cuenta; si el intento falla o el trabajo se cancela, la pregunta pendiente pasa a `cancelled`.

---

**Siguientes pasos** · [Equipos y flujos](https://github.com/poimEngine/poimen/wiki/Patrones) · [Mensajes y esperas](https://github.com/poimEngine/poimen/wiki/Mensajes) · [Referencia completa de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos)
