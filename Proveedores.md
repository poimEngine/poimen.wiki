# Proveedores y adaptadores de IA

Poimen no te ata a un único modelo ni proveedor. Mediante el **contrato de adaptadores v1**, traduce las capacidades de cada CLI o agente externo para que puedas combinarlos en terminal (`poimen spawn`), en flujos DAG (`poimen pattern start`) o en conversaciones estructuradas (`:chat` / `poimen thread`).

## Consultar los proveedores disponibles

```bash
poimen vendor list
```

La salida JSON indica para cada proveedor:
- `available`: si el ejecutable está disponible en tu `$PATH` (o integrado, en el caso de `simulator`).
- `adapter`: qué adaptador usa Poimen (`simulator`, `claude`, `acp` o `generic`).
- `capabilities`: qué funciones están conectadas en esta versión.
- `acp_mode` / `acp_modes`: presentes solo en proveedores configurados para conversaciones ACP.

## Los 4 proveedores integrados

| Proveedor | Ejecutable | Modelo por defecto | Adaptador | Transporte | Capacidades |
| --- | --- | --- | --- | --- | --- |
| **`simulator`** | `poimen` (integrado) | — | `simulator` | PTY | `launch`, `cancel`, `instructions` |
| **`claude`** | `claude` | `sonnet` (`--model`) | `claude` | PTY | `launch`, `cancel`, `instructions` |
| **`codex`** | `codex` | — (`--model`) | `generic` | PTY | `launch`, `cancel` |
| **`gemini`** | `agy` | — (`--model`) | `generic` | PTY | `launch`, `cancel` |

> Poimen no incluye cuentas ni claves de API: para usar `claude`, `codex`, `agy` o cualquier proveedor externo debes instalar su CLI y autenticar tu cuenta previamente. Los proveedores externos pueden consumir cuota.

## Los 4 adaptadores y qué significa cada capacidad

### Capacidades declaradas (`capabilities`)
- **`launch` / `cancel`:** iniciar y detener el proceso del agente a través del ciclo de vida del `holder`.
- **`instructions`:** el adaptador recibe un archivo privado de instrucciones al arrancar (`--instructions PATH` en `simulator`, `--append-system-prompt-file PATH` en `claude`). **Obligatorio** para flujos gestionados (`pattern start`) y delegación por archivo (`agent coord delegate`).
- **`structured_output`:** el adaptador habla **ACP v1 (Agent Client Protocol)** por pipes JSON-RPC sin PTY. Exclusivo de `:chat` y `poimen thread`.
- *(Reservadas para futuras integraciones: `resume`, `usage`, `mcp`.)*

### Cómo entrega instrucciones cada adaptador

| Adaptador | Cómo funciona |
| --- | --- |
| **`simulator`** | Agente offline integrado en `poimen`. Recibe `INSTRUCTIONS.md`, `TASK.json` y `FLOW.json` y permite probar `spawn`, roles, skills, buzón, coordinación y flujos completos sin red ni coste de API. |
| **`claude`** | Pasa `--append-system-prompt-file "$POIMEN_SKILLS_DIR/INSTRUCTIONS.md"` y, si hay tarea, indica al modelo que lea `TASK.json`. Requiere una versión de `claude` que soporte ese flag. |
| **`generic`** | Ejecuta el comando con sus argumentos literales. Las guías siguen disponibles en `$POIMEN_SKILLS_DIR` y, si corresponde, la tarea se envía mediante pegado seguro (salvo `--no-prompt-paste`, `--command` o `--shell-fallback`). |
| **`acp`** | No usa PTY ni pegado: se comunica en JSON-RPC 2.0 sobre pipes (`initialize` → `session/new` → `session/set_mode` → `session/prompt`). **No se puede usar con `poimen spawn`**; se usa en `:chat` y `poimen thread`. |

## Definir proveedores propios (`[vendors.<nombre>]`)

Solo puedes definir proveedores en tu **configuración de usuario** (`~/.config/poimen/config.toml` o `init.lua`). Por seguridad, `.poimen/config.toml` de un proyecto rechaza `[vendors]`.

### Ejemplo 1: CLI personalizada en terminal

```toml
schema_version = 1

[vendors.mi-cli]
command = "/usr/local/bin/mi-agente"
args = ["--no-color"]
default_model = "modelo-rapido"
model_flag = "--model"
skills_mode = "instructions"   # "native" | "instructions" | "prompt"
```

### Ejemplo 2: Proveedor ACP para `:chat` y `poimen thread`

Usa un nombre propio (como `mi-claude` o `mi-codex`) para conservar el `claude` o `codex` clásico de terminal:

```toml
[vendors.mi-claude]
command = "claude-agent-acp"
acp_mode = "default"
acp_modes = { deny = "plan", ask = "default", edit = "acceptEdits", full = "bypassPermissions" }

[vendors.mi-codex]
command = "codex-acp"
acp_mode = "read-only"
acp_modes = { ask = "read-only", edit = "workspace-write", full = "agent-full-access" }
```

*(Nota: estos nombres de modo proceden del código de los adaptadores `claude-agent-acp` 0.99.1 y `codex-acp` 2.18.0; verifícalos con tu versión concreta del adaptador.)*

### Campos admitidos en `[vendors.<nombre>]`

| Clave | Descripción |
| --- | --- |
| `command` | Nombre o ruta del ejecutable |
| `args` | Lista de argumentos fijos (pasados uno a uno, nunca por shell) |
| `default_model` | Modelo predeterminado opcional |
| `model_flag` | Flag para pasar el modelo (por ejemplo `--model`) |
| `skills_mode` | `"native"`, `"instructions"` o `"prompt"` |
| `acp_mode` | Activa el adaptador ACP y fija el modo de permiso predeterminado del agente |
| `acp_modes` | Mapa `{ deny = "...", ask = "...", edit = "...", full = "..." }` con los nombres nativos del adaptador |
| `disabled` | `true` para desactivar el proveedor (incluidos los integrados) |

Valida cualquier cambio con `poimen config check` y comprueba la detección con `poimen vendor list`.

---

**Siguientes pasos** · [Conversaciones ACP (hilos)](https://github.com/poimEngine/poimen/wiki/Conversaciones-y-hilos) · [Agentes en terminal](https://github.com/poimEngine/poimen/wiki/Agentes) · [Roles y permisos](https://github.com/poimEngine/poimen/wiki/Roles)
