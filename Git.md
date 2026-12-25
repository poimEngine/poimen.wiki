# Revisar cambios en Git

Poimen incluye un servicio Git integrado en el daemon y la vista **Git Changes** en la TUI para inspeccionar cambios de todos los worktrees del repositorio, preparar archivos y realizar commits locales sin abandonar la interfaz. Para subir ramas y crear Pull Requests en GitHub, consulta [Pull requests (`poimen pr`)](https://github.com/poimEngine/poimen/wiki/Pull-requests).

## Abrir la vista Git Changes

En la TUI puedes abrirla de cualquiera de estas formas:
- En `NAV`: pulsa **`G`** o **`Espacio g d`** / **`Espacio g s`**.
- Desde la paleta (`Ctrl-b :`): escribe `:diff`, `:changes`, `:git` o `:gs`.
- Con el ratón: haz clic en **`[Diff]`** en la barra superior.

La vista agrupa los archivos por **repositorio y worktree**. Si lanzaste un agente en su propio worktree (`_worktrees/poimen-...`), verás su árbol separado para revisar sus cambios de forma independiente.

![Vista Git Changes (:diff) agrupada por worktree con diff unificado](images/tui-diff.png)

## Leer el estado y los diffs

| Indicador | Significado |
| --- | --- |
| `Untracked` / `U` | Archivo nuevo sin seguimiento en Git |
| `Unstaged` | Modificaciones en el árbol de trabajo sin añadir al índice |
| `Staged` | Cambios listos para el siguiente commit |
| `!` | Conflicto de fusión pendiente |

- Muévete por las filas con `j` / `k`, las flechas o la rueda del ratón (o haz clic en cualquier archivo para ver su diff unificado con colores ANSI).
- Los nombres con espacios, acentos o ` -> ` se tratan como rutas literales; los saltos de línea se representan como `\n`.
- Para archivos sin seguimiento, Poimen analiza los primeros 4 KiB para detectar binarios y solo abre archivos regulares dentro del worktree (sin seguir enlaces simbólicos ni mostrar archivos ignorados por `.gitignore`).

## Avisos y límites de la vista previa

| Aviso | Qué significa y qué hacer |
| --- | --- |
| `[partial]` en el grupo | El worktree superó el límite de 4.096 entradas o 1 MiB de salida de Git. Ejecuta `git status --short --untracked-files=all` en ese árbol para ver la lista completa. |
| `[preview truncated]` | La vista previa toma hasta **64 KiB** y muestra hasta **180 líneas** de archivos nuevos o **200 líneas** de un diff. Usa `git diff` o `git diff --cached` antes de confirmar cambios grandes. **Atención:** pulsar `s` prepara el archivo completo aunque la vista esté recortada. |
| `Binary file` | Archivo binario; revísalo con su herramienta correspondiente. |
| `cannot read` | Error de permisos o archivo no regular / enlace simbólico. |

## Preparar archivos y hacer commit

1. Selecciona el archivo en el worktree correcto y revisa sus líneas añadidas y retiradas.
2. Pulsa **`s`** para añadir (**stage**) el archivo completo al índice, o **`u`** para retirarlo (**unstage**) conservando tus cambios locales (funciona incluso antes del primer commit).
3. Pulsa **`r`** para refrescar el estado y verificar todo lo que está en `Staged`.
4. Pulsa **`c`** para abrir la orden `:commit ` en la barra inferior, escribe el mensaje (hasta 16 KiB) y pulsa `Enter`.

### Seguridad de concurrencia y commits asíncronos

El daemon ejecuta Git en su propio proceso con varias garantías diseñadas para trabajar junto a agentes en paralelo:

- **Control optimista por versión:** `s`, `u` y `:commit` comprueban la huella actual de `HEAD` y del índice. Si otro programa o agente modificó el índice entre que miraste y actuaste, Poimen devuelve conflicto, no toca nada y refresca la vista para que revises de nuevo.
- **Commits asíncronos con hooks:** mientras se ejecutan los hooks de Git o la firma GPG/SSH, verás `committing...` y puedes seguir usando la TUI (o incluso desconectarte). El commit continúa en el daemon con un límite máximo de **10 minutos**. Si falla, se muestra la salida de Git y el índice permanece intacto.
- **Si aparece `outcome unknown, check git log`:** el commit se interrumpió (por ejemplo por un reinicio del daemon) y podría haberse creado. Ejecuta `git log -1 --oneline` antes de repetirlo.
- **Entorno controlado para hooks y firma:** solo se reenvían desde tu terminal `PATH`, `GPG_TTY`, `SSH_AUTH_SOCK` y el nombre/correo de autor y committer.
- **Solo el operador puede escribir:** los agentes dentro de paneles gestionados pueden consultar su propio worktree vía SDK (`git_open`/`status`/`diff`), pero las operaciones de escritura (`stage`, `unstage`, `commit`) están reservadas al operador.

---

**Siguientes pasos** · [Pull requests (`poimen pr`)](https://github.com/poimEngine/poimen/wiki/Pull-requests) · [Roles y worktrees](https://github.com/poimEngine/poimen/wiki/Roles#trabajar-en-un-worktree-git-aislado) · [Atajos de teclado](https://github.com/poimEngine/poimen/wiki/Atajos)
