# Conversaciones ACP (hilos)

Poimen permite mantener **conversaciones estructuradas** con agentes que hablan **ACP (Agent Client Protocol v1)**, sin terminal PTY de por medio. Puedes usar la interfaz de chat a pantalla completa en la TUI (**`:chat`**) o los comandos JSON (**`poimen thread`**): ambas vías comparten las mismas conversaciones guardadas en el daemon.

Cerrar la vista, salir de la TUI o incluso reiniciar el daemon **no detiene al agente**: el turno continúa donde estaba y puedes retomar la conversación desde cualquier cliente del mismo usuario.

> [!NOTE]
> Las conversaciones ACP son **exclusivas del operador local**: los paneles de agentes y los equipos remotos del mesh no pueden leer ni responder hilos.

## 1. Configurar un proveedor ACP y modos de permiso

Para usar `:chat` o `poimen thread`, declara un proveedor con `acp_mode` en `~/.config/poimen/config.toml` (usa un nombre propio para no sobrescribir `claude` o `codex` de terminal):

```toml
schema_version = 1

[vendors.mi-claude]
command = "claude-agent-acp"
acp_mode = "default"
acp_modes = { deny = "plan", ask = "default", edit = "acceptEdits", full = "bypassPermissions" }

[threads]
quota_mib = 256              # espacio máximo en disco para todas las conversaciones (1..1048576)
permission_ceiling = "edit"  # techo global del equipo: "deny" | "ask" | "edit" | "full"
```

Comprueba los ajustes con `poimen config check` y `poimen vendor list`.

### Cómo funcionan los modos de permiso

Un modo indica cuánto puede hacer el agente con sus propias herramientas antes de pedirte confirmación:

| Modo Poimen | Qué permite | Equivalente `claude-agent-acp` (0.99.1) | Equivalente `codex-acp` (2.18.0) |
| --- | --- | --- | --- |
| `deny` | Solo leer y planificar | `plan` | *(no disponible)* |
| `ask` | Preguntar antes de cada acción | `default` | `read-only` *(pide permiso para editar)* |
| `edit` | Editar archivos y preguntar lo demás | `acceptEdits` | `workspace-write` |
| `full` | Todo, sin preguntar | `bypassPermissions` | `agent-full-access` |

**Reglas importantes de seguridad:**
- El modo efectivo es siempre el **más restrictivo de tres**: `[threads].permission_ceiling` del usuario, el techo del rol del hilo (un rol con `read_only_default = true` queda en `deny`) y el modo elegido. `.poimen/config.toml` del proyecto solo puede bajar el límite del rol, nunca subirlo.
- Si el proveedor no soporta el modo efectivo, Poimen **no envía el mensaje** (`mode_unavailable`): nunca degrada en silencio ni aprueba por ti.
- Si estableces un techo (`permission_ceiling`), el `acp_mode` predeterminado del proveedor también debe aparecer dentro de `acp_modes` (si no, `mode_unclassified`).
- Cambiar de modo aplica a partir del **siguiente turno** (incluidos los mensajes en cola); el turno en curso conserva su modo hasta terminar o ser interrumpido.
- **Un modo no aísla el sistema de archivos:** lo aplica el agente a sus propias herramientas junto a sus reglas locales.

## 2. Conversar desde la TUI (`:chat`)

Abre `poimen tui` y entra en Chat pulsando **`C`** en modo `NAV` (tras `Ctrl-\`), o escribiendo **`:chat`** (o `:chat w1`) en la paleta.

- La lista ordena primero las conversaciones que esperan tu respuesta (**`[asks you]`**).
- Pulsa **`n`** para crear una nueva conversación en el directorio del panel activo (si tienes varios proveedores ACP, se abre un selector de proveedor).
- Si hay varias líneas en el portapapeles, el pegado encuadrado las inserta en el borrador **sin enviar el mensaje accidentalmente**.
- Los borradores sin enviar se conservan al cambiar de hilo o cerrar `:chat` (mientras no salgas de la TUI).
- La vista mantiene en pantalla los últimos 2 MiB de texto; para historial anterior usa `poimen thread read`.

![Conversación ACP en la TUI (:chat) con llamada a herramienta y aviso de permiso pendiente](images/tui-chat.png)

![Tarjeta de permiso ACP mostrando el comando exacto antes de aprobar o rechazar](images/tui-chat-permiso.png)

### Atajos en la vista Chat

| Contexto | Teclas |
| --- | --- |
| **Lista de hilos** | `j`/`k` o flechas mover · `Enter` abrir · `n` nuevo hilo · `?` ayuda · `Esc`/`q` volver al terminal |
| **Leer conversación** | `i` escribir · `a` abrir petición/permiso pendiente · `Q` ver cola de mensajes · `j`/`k`/`PgUp`/`PgDn`/`g`/`G` desplazar · `Enter` desplegar/plegar herramienta, resultado o resumen · `Esc`/`q` volver a la lista |
| **Escribir mensaje** | `Enter` enviar (o encolar si trabaja) · `Alt+Enter` / `Shift+Enter` / `Ctrl+J` nueva línea · `Ctrl+U` borrar · `Ctrl+T` corregir turno en curso (`steer`) · `Esc` volver a leer |
| **Tarjeta de permiso** | `1`–`9` o `Tab` elegir opción · `x` rechazar · `Enter` confirmar · `j`/`k`/`PgUp`/`PgDn` leer detalle completo · `Esc` posponer |
| **Formulario de pregunta** | `Tab`/`Shift+Tab`/flechas moverse · `Espacio` marcar radio/casilla · escribir texto/números · `Enter` avanzar o enviar · `Esc` posponer |
| **Cola (`Q`)** | `j`/`k` seleccionar · `e` editar · `d` y luego `y` quitar · `r` reanudar cola pausada · `Esc`/`q` volver |
| **Siempre** | `Ctrl+C` detener el turno activo · `Ctrl+\` salir al explorador `NAV` |

> Ninguna opción de permiso viene preseleccionada, y las teclas que escribes redactando un mensaje nunca responden una tarjeta de permiso.

## 3. Conversar desde la CLI (`poimen thread`)

Todos los comandos devuelven JSON (con caracteres de control escapados para no alterar tu terminal; evita `jq -r` sobre texto crudo de un agente si vas a imprimirlo directamente).

### Crear, enviar y seguir en vivo

```bash
T=$(poimen thread create w1 --cwd "$PWD" --title "Revisar pagos" | jq -r .thread.thread)
poimen thread send "$T" --vendor mi-claude -- "Revisa el módulo de pagos y señala riesgos"
poimen thread follow "$T"
```

- El proveedor se fija con el primer mensaje y se mantiene en ese hilo.
- Si omites `--`, `thread send` lee el mensaje por entrada estándar (ideal para prompts largos: `poimen thread send "$T" < prompt.md`).
- `thread follow` imprime un evento JSON por línea hasta que el agente queda `idle` sin cola activa (permanece abierto mientras espera permisos y se reconecta solo si el daemon se reinicia). Usa `--after N` para continuar desde el evento `N`.
- `thread read "$T" [--after N] [--wait-ms 15000]` devuelve una página y termina (espera hasta 15 s si indicas `--wait-ms`).
- `thread list [w1]`, `thread show "$T"` y `thread rename "$T" "Nuevo título"` gestionan la lista de hilos.
- Pasa `--request-id <UUIDv7>` en `create`, `send`, `steer` o `answer` para reintentar de forma idempotente sin duplicar acciones.

### Responder a permisos y preguntas con formulario

```bash
# Ver peticiones pendientes de todos los hilos (añade --all para ver las resueltas)
poimen thread requests
poimen thread requests "$T" --wait-ms 15000

# Aprobar una opción concreta (usa el `id` devuelto en ask.options tras revisar ask.detail)
poimen thread answer "$T" "$REQUEST" --option allow_once

# Responder una pregunta con formulario JSON (validado contra el esquema; `-` lee de stdin)
poimen thread answer "$T" "$REQUEST" --form '{"entorno":"staging","ejecutar_tests":true}'

# Rechazar siempre está disponible
poimen thread answer "$T" "$REQUEST" --reject
```

- Solo cuenta la **primera respuesta** (las demás reciben `conflict` junto con la decisión original).
- Las opciones de tipo `allow_always` las recuerda el propio agente y pueden persistir más allá de este hilo.
- Si el proceso del agente se pierde justo después de enviar una respuesta pero antes de confirmar el fin de la herramienta, la petición aparece con estado **`unconfirmed`**: comprueba qué hizo el agente antes de repetir la orden.

### Detener, corregir en vivo (`steer`) y gestionar la cola

Enviar un mensaje mientras hay un turno activo lo pone en la **cola del hilo** (hasta 50 mensajes por hilo). Si interrumpes un turno, ocurre un error, se llena la cuota o se reinicia el daemon, la cola queda **en pausa** hasta que la reanudes explícitamente.

| Comando | Qué hace |
| --- | --- |
| `poimen thread stop "$T" [--turn UID]` | Pide al agente cancelar el turno en curso y pausa la cola |
| `poimen thread steer "$T" [--turn UID] -- TEXTO` | Envía una corrección en vivo al turno actual (solo si el agente anuncia soporte de `steering`; nunca se encola) |
| `poimen thread queue list "$T"` | Lista los mensajes en espera y sus números de `version` |
| `poimen thread queue edit "$T" "$MSG" --version N -- TEXTO` | Modifica un mensaje en espera |
| `poimen thread queue remove "$T" "$MSG"` | Elimina un mensaje de la cola |
| `poimen thread queue clear "$T" --version N` | Vacía toda la cola |
| `poimen thread queue resume "$T" --version N` | Reanuda una cola en pausa |

### Cerrar el proceso y borrar el historial

```bash
poimen thread close "$T"         # detiene el proceso del agente (el historial se conserva; el próximo agente empieza sin memoria previa)
poimen thread delete "$T" --yes  # borra el título, carpeta y texto de la base de datos y del WAL (requiere haber cerrado antes)
```

- Un agente en reposo sigue abierto consumiendo memoria hasta que ejecutes `thread close`.
- Todas las conversaciones comparten la cuota `[threads].quota_mib` (256 MiB por defecto). Al alcanzar el 80 %, `nearly_full` pasa a `true`; al llenarse, Poimen bloquea nuevos turnos sin borrar historial por su cuenta.

---

**Siguientes pasos** · [Proveedores y adaptadores](https://github.com/poimEngine/poimen/wiki/Proveedores) · [Configuración (TOML y Lua)](https://github.com/poimEngine/poimen/wiki/Configuracion) · [Referencia completa de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos)
