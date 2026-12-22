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

## Guardar un commit

1. Selecciona un archivo y revisa las líneas añadidas y retiradas.
2. Pulsa `s` para prepararlo. Usa `u` para retirarlo del área de preparación conservando las modificaciones locales.
3. Pulsa `r` para actualizar la vista. Revisa todos los archivos de `Staged` en el árbol elegido.
4. Pulsa `c` para abrir la orden `:commit`. Escribe el mensaje y confirma con Enter.

El commit queda en el repositorio local. Para verlo en la shell del mismo árbol de trabajo, ejecuta `git log -1 --oneline`.

[Cómo trabajan los roles con Git](https://github.com/poimEngine/poimen/wiki/Roles) · [Teclas de la interfaz](https://github.com/poimEngine/poimen/wiki/Atajos)
