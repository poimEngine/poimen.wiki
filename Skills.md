# Skills e instrucciones

Una **skill** es una guía reutilizable en Markdown (`SKILL.md` con cabecera YAML `name` y `description`) que Poimen empaqueta y entrega a los agentes al arrancar. Sirve para codificar estándares de revisión, convenciones del repositorio, protocolos de coordinación o buenas prácticas de cada lenguaje.

## Catálogo en 3 niveles y las 17 skills integradas

Poimen resuelve cada skill por orden de prioridad: **Proyecto (`.poimen/skills/`) → Usuario (`~/.config/poimen/skills/`) → Integradas (`built-in`)**. Las skills globales están protegidas: un proyecto nunca puede sustituir una skill global del usuario ni una integrada global.

### Las 17 skills integradas de fábrica

| Categoría | Skills integradas |
| --- | --- |
| **Coordinación Poimen** | `poimen-comms` *(global por defecto)*, `poimen-bus`, `poimen-orchestrate` |
| **Ingeniería y flujo** | `plan-tasks`, `implement-task`, `code-review`, `security-review`, `write-tests`, `debug`, `conventional-commits`, `pr-workflow`, `docs-lookup`, `manual-sync` |
| **Lenguajes (autodetección)** | `lang-rust` (`Cargo.toml`), `lang-ts` (`package.json`/`tsconfig.json`), `lang-python` (`pyproject.toml`/`requirements.txt`), `lang-go` (`go.mod`) |

- **`poimen-comms`** se entrega automáticamente a todos los agentes para explicarles sus variables `POIMEN_*`, cómo consultar compañeros (`poimen agent whoami`/`list`) y cómo usar el buzón y las esperas. Si no la quieres, puedes desactivarla con `poimen skill disable poimen-comms`.
- La detección automática de lenguaje se controla con `[skills].auto_detect_language` (`true` por defecto).

## Inspeccionar y explicar qué skill ganó

```bash
poimen skill list
poimen skill show poimen-comms
poimen skill explain poimen-comms
```

En la TUI pulsa **`S`** en `NAV` (o `:skills`) para abrir el catálogo interactivo y pulsar `Espacio` para activar o desactivar el estado global de una skill de usuario/integrada.

### Por qué un agente recibió cada skill

Consulta `delivery.skills` en la salida de `poimen spawn`, en `poimen agent whoami` o en `$POIMEN_SKILLS_DIR/delivery.json`. Cada entrada incluye `source`, `shadowed`, la huella `sha256` exacta del archivo entregado y los motivos (`reasons`):

| Motivo | Cuándo se añade |
| --- | --- |
| `global` | Activa para todos los roles (`poimen-comms`, `[skills].global` o `~/.config/poimen/skills/_global/`). |
| `role` | Incluida en la lista `skills` del rol. |
| `agent` | Añadida puntualmente en ese lanzamiento con `--skill`. |
| `language` | Detectada automáticamente por los archivos del repositorio. |

Cada skill aparece una sola vez aunque coincidan varios motivos. Las skills en `[skills].disabled` quedan siempre excluidas. Si modificas un `SKILL.md`, abre un agente nuevo para recibir la nueva versión.

## Ajustar skills solo para una sesión

Coloca `--skill` y `--no-skill` **antes del texto de la tarea**:

```bash
poimen spawn coder --skill debug --no-skill write-tests "Investigar la regresión"
```

También funciona en la paleta de la TUI: `:spawn coder --skill debug --no-skill write-tests Investigar la regresión`. Una skill deshabilitada en tu configuración sigue bloqueada aunque pases `--skill`.

## Crear, asignar, compartir y restaurar skills

### Crear una skill propia (usuario o proyecto)

```bash
poimen skill create revision-local \
  --user \
  --description "Revisar cambios y anotar riesgos" \
  --role reviewer

poimen skill explain revision-local
```

Desde la TUI, `:skill new revision-local Revisar cambios` crea `~/.config/poimen/skills/revision-local/SKILL.md` (modo `0600`) y lo abre automáticamente en tu `$EDITOR` dentro de una pestaña nueva.

**Reglas de archivo:** UTF-8 válido, máximo **64 KiB** (incluyendo cabecera y cuerpo), archivos y directorios reales (sin enlaces simbólicos) y permisos privados en ámbito de usuario.

### Asignar, hacer global, desactivar y restaurar

```bash
poimen skill attach revision-local --role tester   # adjuntar a otro rol
poimen skill global revision-local                 # aplicar a todos los roles (solo usuario)
poimen skill global revision-local --off           # quitar de globales
poimen skill disable lang-go                       # desactivar globalmente
poimen skill disable lang-go --off                 # volver a activar
poimen skill reset revision-local --project        # eliminar sustitución de proyecto
```

### Copiar, exportar e importar con vista previa (`catalog`)

```bash
poimen catalog copy skill debug diagnostico
poimen catalog export skill diagnostico SKILL.md
poimen catalog import skill diagnostico SKILL.md --project
```

En la TUI usa `:catalog copy skill debug diagnostico` o `:catalog import skill diagnostico SKILL.md --project`, revisa el orden de precedencia y confirma con `y` (o cancela con `Esc`).

> [!WARNING]
> **Revisa siempre las skills de un repositorio ajeno** (`.poimen/skills/`) antes de lanzar agentes sobre él. Un proyecto puede aportar guías para roles concretos y desactivar skills adicionales, pero nunca puede crear skills globales (`.poimen/skills/_global` y `[skills].global` en proyecto son rechazados) ni reactivar una skill que tú hayas desactivado.

---

**Siguientes pasos** · [Roles y permisos](https://github.com/poimEngine/poimen/wiki/Roles) · [Equipos y flujos](https://github.com/poimEngine/poimen/wiki/Patrones) · [Archivos y directorios](https://github.com/poimEngine/poimen/wiki/Archivos)
