# Revisar cambios en Git

La vista **Git Changes** permite revisar los archivos de tus sesiones y preparar un commit local desde Poimen. Necesitas Git y un proyecto con repositorio.

## Buscar un archivo

Pulsa `Ctrl-b :`, escribe `diff` y confirma con Enter. En navegación también puedes usar `G`. La vista agrupa los archivos por repositorio y árbol de trabajo (*worktree*). Si un agente trabaja en su propio árbol, selecciona ese grupo antes de continuar.

| Indicador | Qué significa |
| --- | --- |
| `Untracked` o `U` | Git todavía no sigue el archivo. |
| `Unstaged` | Hay cambios sin preparar. |
| `Staged` | Los cambios están preparados para el siguiente commit. |
| `!` | El archivo tiene un conflicto pendiente. |

Usa `j` y `k` o la rueda para cambiar de fila. Un nombre como `informe -> versión final` se trata como una sola ruta. Poimen representa los saltos de línea en el nombre con `\n`.

## Si aparece un aviso

| Aviso | Qué hacer |
| --- | --- |
| `[partial]` en el grupo | Ejecuta `git status --short --untracked-files=all` en ese árbol. La vista admite hasta 4096 filas o 1 MiB de salida de Git por árbol. |
| `[preview truncated]` en el contenido | Para revisar cambios completos usa `git diff` o `git diff --cached`. Para un archivo nuevo, ábrelo en el editor. Poimen toma hasta 64 KiB y muestra hasta 180 líneas de archivos nuevos o 200 de un diff. |
| `Binary file` | Revisa el archivo con la aplicación que corresponda a su formato. |
| `cannot read` | Comprueba los permisos y el tipo de archivo. La vista de archivos nuevos solo lee archivos regulares y evita seguir enlaces simbólicos. |

## Guardar un commit

1. Selecciona un archivo y revisa las líneas añadidas y retiradas.
2. Pulsa `s` para preparar **el archivo completo**, incluso cuando solo ves una parte. Usa `u` para retirarlo del área de preparación conservando las modificaciones locales. Funciona también antes del primer commit.
3. Pulsa `r` para actualizar la vista. Revisa todos los archivos de `Staged` en el árbol elegido.
4. Pulsa `c` para abrir la orden `:commit`. Escribe el mensaje y confirma con Enter.

El commit queda en el repositorio local. Para verlo en la shell del mismo árbol de trabajo, ejecuta `git log -1 --oneline`.

[Cómo trabajan los roles con Git](https://github.com/poimEngine/poimen/wiki/Roles) · [Teclas de la interfaz](https://github.com/poimEngine/poimen/wiki/Atajos)
