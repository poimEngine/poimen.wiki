# Agentes en terminal (`spawn`)

Además de las [conversaciones ACP (`:chat`)](https://github.com/poimEngine/poimen/wiki/Conversaciones-y-hilos), Poimen permite ejecutar **agentes de código dentro de paneles de terminal reales**, cada uno con su rol, sus skills, su propia copia de trabajo Git (*worktree*), presencia en el panel **Agents** y acceso al buzón de coordinación y a MCP.

## 1. Probar dos agentes en paralelo sin cuenta de IA

El ejecutable de Poimen incluye un **simulador offline** (`--vendor simulator`) para ensayar todo el flujo sin red ni cuota de modelos. Con `poimen tui` abierto, ejecuta en otra terminal desde la carpeta de tu proyecto:

```bash
poimen spawn tester --name pruebas --vendor simulator --no-worktree "Revisar el alcance"
poimen spawn coder --name desarrollo --vendor simulator --no-worktree "Preparar el cambio"
poimen agent list
```

En la TUI verás aparecer ambos agentes en el panel **Agents** y en sus propias pestañas. Entra al panel de `desarrollo`: verás su objetivo, que detectó a su compañero `pruebas` y las skills que recibió. Escribe `whoami` para actualizar la lista de compañeros o `exit` para terminar.

## 2. Lanzar un agente real por rol

Primero comprueba los proveedores detectados y el rol que vas a usar:

```bash
poimen vendor list
poimen role list
poimen role show reviewer
```

Luego lanza el rol desde la **TUI** (`Ctrl-b :` y escribe `spawn reviewer Revisa los cambios locales y resume los riesgos`, o pulsa `R` en `NAV` y `Enter` sobre el rol) o desde la **CLI**:

```bash
poimen spawn reviewer "Revisa los cambios locales y resume los riesgos"
```

### Opciones útiles de `poimen spawn`

| Opción | Qué hace |
| --- | --- |
| `--name NOMBRE` | Asigna un nombre legible único dentro del espacio (ej. `dev-api`) |
| `--vendor PROVEEDOR` / `--model MODELO` | Sobrescribe el proveedor o modelo del rol |
| `--skill NOMBRE` / `--no-skill NOMBRE` | Añade o excluye skills solo para esta sesión (colócalos antes de la tarea) |
| `--workspace w1` / `--cwd RUTA` | Espacio o directorio de trabajo destino |
| `--no-worktree` | Trabaja en la carpeta original en lugar de crear un worktree Git separado |
| `--command CMD` / `--shell-fallback` | Ejecuta un comando explícito o una shell de reserva (recibe los archivos de skills sin pegado automático) |
| `--no-prompt-paste` | Inicia el agente sin pegar automáticamente el texto de la tarea |

> **Proveedores ACP:** si el proveedor tiene `acp_mode`, `poimen spawn` lo rechaza porque los proveedores ACP se usan desde `:chat` y `poimen thread`.

## 3. Qué recibe el agente (`$POIMEN_SKILLS_DIR` y `delivery.json`)

Al lanzar un rol, Poimen crea un directorio privado (`0700`/`0600`) en `$POIMEN_SKILLS_DIR` con:

- `INSTRUCTIONS.md`: guía de confianza del sistema (incluyendo `poimen-comms` si está activa).
- `TASK.json`: instrucciones del rol y objetivo de la tarea separados como datos.
- `delivery.json`: registro exacto del adaptador, capacidades y cada skill entregada con su origen, motivos (`global`, `role`, `agent`, `language`) y huella **SHA-256**.
- `INDEX.md` y `<skill>/SKILL.md`: todas las skills resueltas para esa sesión.

El propio agente (o una shell dentro de su panel) puede consultar todo esto en una sola orden:

```bash
poimen agent whoami
```

### Cómo se entregan las instrucciones según el adaptador
- **`simulator` y `claude`:** cargan el archivo de instrucciones nativamente (`--instructions` / `--append-system-prompt-file`). Para Claude necesitas una versión con `--append-system-prompt-file`.
- **`generic` (`codex`, `gemini` / `agy`, comandos propios):** conservan todos los archivos en `$POIMEN_SKILLS_DIR` y reciben el objetivo por pegado seguro (se conservan texto, saltos de línea y tabulaciones, eliminando otros caracteres de control).

Evita incluir secretos en el texto de la tarea, ya que aparece en `TASK.json` y en la salida de lanzamiento.

## 4. Interactuar, vigilar y automatizar agentes desde la CLI

Además de interactuar directamente en la TUI, puedes enviar órdenes, esperar salida y controlar el estado desde scripts:

```bash
# Enviar un prompt mediante bracketed paste atómico y esperar respuesta
# (si el agente está esperando una aprobación en pantalla, rechaza con `agent_blocked`)
poimen agent prompt desarrollo "Ejecuta los tests unitarios" --wait --until "DONE" --timeout-ms 30000 --stall-ms 5000

# Esperar una señal o leer las últimas líneas del panel
poimen agent wait desarrollo --until "DONE" --timeout-ms 30000
poimen agent read desarrollo --mode recent --lines 60

# Registrar una shell o proceso propio como agente del espacio
poimen agent start --name ayudante --workspace w1 -- /bin/sh
```

## 5. Seguir la actividad desde la TUI

- **Panel Agents (barra lateral inferior):** ordena automáticamente a los agentes por urgencia: `!` bloqueado/esperando permiso → `●` trabajando → `○` en reposo → `✓` terminado → `✗` cerrado.
- **Saltar al siguiente que necesita atención:** pulsa **`Ctrl-b !`** (o `!` en `NAV`, o haz clic en la insignia **`!N`** de la barra superior).
- **Candado `[RO]`:** los roles de solo lectura (`reviewer`, `auditor`, `researcher`, `architect`) arrancan bloqueados para evitar pulsaciones accidentales. Pulsa **`Ctrl-b l`** para alternar a `[RW]` cuando quieras intervenir.
- **Etiquetas de panel:** puedes [renombrar el panel](https://github.com/poimEngine/poimen/wiki/Espacios-y-paneles#renombrar-espacios-pesta%C3%B1as-y-paneles) con `F2` para distinguir tareas; los mensajes del buzón siguen dirigiéndose al `@nombre` de `poimen agent list`.

---

**Siguientes pasos** · [Roles y permisos](https://github.com/poimEngine/poimen/wiki/Roles) · [Skills e instrucciones](https://github.com/poimEngine/poimen/wiki/Skills) · [Mensajes y esperas](https://github.com/poimEngine/poimen/wiki/Mensajes) · [Coordinación por CLI y MCP](https://github.com/poimEngine/poimen/wiki/Coordinacion)
