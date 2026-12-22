# Roles y permisos

Un rol reúne el proveedor, las instrucciones, las skills y las preferencias de ejecución que quieres reutilizar. Puedes abrir el catálogo con `R` en navegación o con `poimen role list`.

| Rol | Cuándo usarlo |
| --- | --- |
| `brain` | Dividir y coordinar un encargo. |
| `architect` | Evaluar el diseño de un cambio. |
| `researcher` | Investigar una pregunta antes de implementar. |
| `coder` | Cambiar código en el proyecto. |
| `tester` | Preparar y ejecutar comprobaciones. |
| `reviewer` | Revisar los cambios. |
| `auditor` | Examinar permisos y riesgos. |
| `docs` | Redactar o actualizar documentación. |

## Crear un rol propio

Este ejemplo guarda un rol de usuario llamado `verificador`. Cambia el proveedor si usas otro y elige un nombre libre.

```bash
poimen role create verificador --vendor codex --permission-ceiling ask --skill write-tests
poimen role show verificador
poimen config check
```

## Compartir un rol

```sh
poimen catalog export role verificador verificador.role.toml
poimen catalog import role verificador.role.toml
```

Ejecuta la primera orden en el origen y la segunda en el destino. El archivo debe ser nuevo. Revisa sus instrucciones antes de compartirlo e instala las skills que necesita. La importación devuelve `waiting`. Lee los permisos y orígenes en `lines`. Si estás de acuerdo, repite el comando añadiendo `--accept` y el valor de `receipt`. `saved` confirma el guardado.

En la TUI abre `:catalog import role verificador.role.toml` y pulsa `y` para guardar o `Esc` para cancelar. Puedes crear una variante con `:catalog copy role tester qa`. La copia desactiva la delegación, limita el techo a `edit` y retira la prioridad `lead` si la tenía.

Usa `:catalog show role qa` para comprobar el resultado. Los campos se resuelven desde el proyecto, Lua del usuario, TOML del usuario y los valores integrados, en ese orden. Si un rol del lote eleva permisos o hace referencia a una skill desconocida se rechaza el lote completo.

El comando anterior `poimen role import ARCHIVO` sigue guardando directamente los nombres nuevos y pide revisión si alguno se repite. Añade `--preview` para revisar siempre.

## Pedir una función obligatoria

Si un rol necesita instrucciones por archivo, añade una sección como esta a `~/.config/poimen/config.toml`, debajo de `schema_version = 1`. Usa un nombre de rol libre.

```toml
[roles.inspector]
vendor = "simulator"
required_capabilities = ["instructions"]
skills = ["code-review"]
prompt = "Analiza los cambios y explica los riesgos."
```

Comprueba la configuración con `poimen config check`. Abre la paleta con `Ctrl-b :` y escribe `spawn inspector Revisar los cambios`. También puedes ejecutar `poimen spawn inspector "Revisar los cambios"` desde una shell.

Si ves `missing_capability`, compara `required_capabilities` en `poimen role show inspector` con `capabilities` en `poimen vendor list`. Elige un proveedor compatible. Poimen se detiene antes de crear la pestaña del agente. Un proyecto puede añadir requisitos a un rol de usuario y debe conservar los que ya tenía.

## Trabajar en una copia de Git

Desde un repositorio con al menos un commit, prueba con un nombre de agente libre.

```bash
poimen spawn coder --vendor simulator --name cambios "Revisar el alcance"
poimen agent list
git worktree list
```

Busca `worktree` y `worktree_branch` en la respuesta de `spawn`. La copia parte del commit actual. Los cambios locales sin confirmar permanecen en la carpeta original. En la TUI abre `Ctrl-b :` y escribe `spawn coder` para usar el proveedor configurado para ese rol.

Si aparece `worktree failed` o `worktree_failed`, revisa `git status`, `git worktree list` y el directorio `_worktrees` situado junto al repositorio. Confirma que Git está disponible y que el proyecto tiene un primer commit. Poimen se detiene antes de abrir la pestaña del agente.

Fuera de un repositorio, el rol trabaja en el directorio actual. Si quieres usar la carpeta original dentro de Git, añade `--no-worktree` a `poimen spawn`.

## Qué protegen los controles

`permission_ceiling` expresa el límite configurado para el rol. Sus valores son `deny`, `ask`, `edit` y `full`. Comprueba qué permisos aplica realmente el proveedor. Un rol con `worktree` puede usar una copia de trabajo separada del repositorio.

El candado `[RO]` evita que envíes teclas por accidente al proceso. Para intervenir, pulsa `Ctrl-b l` y comprueba el indicador `[RW]`. Este candado solo controla tu entrada en el panel. El programa mantiene sus propios permisos de acceso a archivos.

[Asignar una skill](https://github.com/poimEngine/poimen/wiki/Skills) · [Revisar el árbol de trabajo](https://github.com/poimEngine/poimen/wiki/Git) · [Combinar roles](https://github.com/poimEngine/poimen/wiki/Patrones)
