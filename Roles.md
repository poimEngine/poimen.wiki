# Roles y permisos

Un **rol** reúne el proveedor, el modelo, las alternativas (`fallback`), las skills, el uso de worktree Git, las capacidades obligatorias y los controles de permisos de un perfil de agente reutilizable. Puedes consultar el catálogo con `R` en `NAV` (`:roles`) o con `poimen role list`.

## Los 8 roles integrados

| Rol | Proveedor por defecto | Nivel de recursos | Techo de permisos | Worktree | `[RO]` inicial | Otros controles |
| --- | --- | --- | --- | :---: | :---: | --- |
| **`brain`** | `claude` (opus) | `lead` (256 MiB) | `full` | No | No | `can_spawn = true` (puede delegar hijos) |
| **`architect`** | `claude` (opus) | `lead` (256 MiB) | `ask` | No | Sí | Diseño y revisión arquitectónica |
| **`researcher`** | `gemini` | `worker` (128 MiB) | `ask` | No | Sí | Investigación antes de implementar |
| **`coder`** | `codex` | `active` (128 MiB) | `edit` | **Sí** | No | Cambios de código en worktree aislado |
| **`tester`** | `claude` (sonnet) | `worker` (128 MiB) | `edit` | No | No | Pruebas y depuración |
| **`reviewer`** | `gemini` | `worker` (128 MiB) | `ask` | No | Sí | `must_differ_from = "coder"` (revisión cruzada de proveedor) |
| **`auditor`** | `claude` (opus) | `worker` (128 MiB) | `ask` | No | Sí | `must_differ_from = "coder"` (seguridad y riesgos) |
| **`docs`** | `gemini` | `worker` (128 MiB) | `edit` | No | No | Documentación y sincronización de manuales |

> **`must_differ_from`:** si `coder` usa un proveedor y tienes más de un proveedor instalado, `reviewer` y `auditor` buscan automáticamente un proveedor distinto para evitar que el mismo modelo revise su propio código. Si solo hay un proveedor disponible, Poimen lo indica con una nota y continúa con él.

## Crear y editar roles propios

Desde la CLI (guarda en tu configuración de usuario por defecto, o añade `--project` para `.poimen/config.toml`):

```bash
poimen role create verificador \
  --vendor codex \
  --permission-ceiling ask \
  --read-only \
  --skill write-tests \
  --prompt "Comprueba regresiones y casos límite."

poimen role show verificador
poimen role add-skill verificador debug
poimen role remove-skill verificador debug
poimen role delete verificador
poimen config check
```

También puedes crear roles desde la TUI con `:role new verificador codex write-tests` o `:role add-skill verificador debug`.

## Copiar, exportar e importar con vista previa (`catalog`)

El comando `poimen catalog` (y `:catalog` en la TUI) aplica un flujo de **revisión antes de escribir** mediante recibo SHA-256:

```bash
# Exportar en origen
poimen catalog export role verificador verificador.role.toml

# Previsualizar importación en destino
poimen catalog import role verificador.role.toml
# Revisa permisos y orígenes en `lines`; si estás de acuerdo, confirma con el recibo:
poimen catalog import role verificador.role.toml --accept <RECEIPT>
```

En la TUI:
- `:catalog import role verificador.role.toml` → revisa el modal y pulsa `y` para guardar o `Esc` para cancelar.
- `:catalog copy role tester qa` → crea una variante segura: **desactiva `can_spawn`, baja `lead` a `worker` y limita `permission_ceiling` a `edit`**.
- `:catalog show role qa` → muestra la resolución final y qué capa ganó (`project > user Lua > user TOML > built-in`).

Si un lote de importación intenta elevar permisos de un rol existente o referencia una skill inexistente, **se rechaza el lote completo** sin modificar el archivo anterior.

*(Para scripts antiguos, `poimen role export` y `poimen role import ARCHIVO [--preview]` siguen disponibles.)*

## Exigir capacidades obligatorias (`required_capabilities`)

Si un rol requiere entrega de instrucciones por archivo (por ejemplo para auditorías reproducibles o flujos), añádelo en `~/.config/poimen/config.toml`:

```toml
[roles.inspector]
vendor = "simulator"
required_capabilities = ["instructions"]
skills = ["code-review"]
prompt = "Analiza los cambios y explica los riesgos."
```

Antes de crear el worktree, la pestaña o la terminal, Poimen verifica que el proveedor seleccionado (o su `fallback`) tenga todas las `required_capabilities`. Si no las tiene, detiene el lanzamiento con `missing_capability`. Un proyecto puede añadir requisitos obligatorios a un rol existente, pero nunca quitar los que definió el usuario.

## Trabajar en un worktree Git aislado

Cuando un rol tiene `worktree = true` (como `coder`), Poimen crea automáticamente una copia de trabajo independiente antes de abrir la terminal:

```bash
poimen spawn coder --vendor simulator --name cambios "Revisar el alcance"
poimen agent list
git worktree list
```

- El worktree se crea en `<padre_del_repo>/_worktrees/poimen-<slug>` sobre la rama `poimen/<slug>` partiendo de **`HEAD`** (tus cambios sin confirmar se quedan intactos en tu carpeta original).
- Si falla el arranque del agente, Poimen retira el worktree recién creado de forma segura (sin borrar nada que tenga cambios o commits).
- Si aparece `worktree_failed`, comprueba que Git está disponible y que el repositorio tiene al menos un commit.
- Fuera de un repositorio Git, el rol trabaja en el directorio actual. Para forzar la carpeta original dentro de un repo, pasa `--no-worktree`.

## Qué controlan los permisos de un rol

- **`permission_ceiling` (`deny`, `ask`, `edit`, `full`):** define el límite máximo del rol. En [conversaciones ACP](https://github.com/poimEngine/poimen/wiki/Conversaciones-y-hilos) se aplica directamente al modo ACP del agente; en delegación (`agent coord delegate`) los hijos heredan la intersección más restrictiva; en agentes PTY orienta la política de Poimen y debes comprobar qué permisos aplica la CLI del proveedor.
- **Candado `[RO]` (`read_only_default`):** bloquea tu teclado en el panel de la TUI para observar sin interrumpir (`Ctrl-b l` alterna a `[RW]`). No limita lo que el proceso puede leer o escribir en disco bajo tu cuenta Unix.
- **Reglas de proyecto (`.poimen/config.toml`):** un repositorio puede añadir roles nuevos (con techo máximo `edit`) o endurecer roles existentes, pero **nunca puede** activar `can_spawn`, conceder `lead`, elevar `permission_ceiling`, quitar `worktree` ni alterar el `prompt` o `must_differ_from` de un rol ya definido por el usuario.

---

**Siguientes pasos** · [Skills e instrucciones](https://github.com/poimEngine/poimen/wiki/Skills) · [Cambios en Git](https://github.com/poimEngine/poimen/wiki/Git) · [Equipos y flujos](https://github.com/poimEngine/poimen/wiki/Patrones)
