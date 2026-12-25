# Pull requests (`poimen pr`)

Poimen permite preparar, revisar y publicar **Pull Requests en GitHub** directamente desde cualquier worktree de tu repositorio, combinando propuestas redactadas por agentes con confirmación y publicación seguras a cargo del operador.

## Requisitos y modelo de seguridad

- **CLI de GitHub (`gh`)** instalada y con sesión iniciada (`gh auth login`). Poimen **nunca lee ni guarda tu token** y descarta variables `GH_TOKEN`/`GITHUB_TOKEN` heredadas por el daemon.
- **Autenticación Git sin contraseña interactiva:** la subida corre en el daemon, así que debes tener configurado `ssh-agent` o el ayudante de credenciales de Git (`gh auth setup-git`).
- **Remoto compatible:** actualmente solo funciona con **GitHub** y con remotos `https://` o SSH que nombren el host real (no alias personalizados de `~/.ssh/config`).
- **Separación operador / agente:**
  - Un agente en su worktree **solo puede proponer** un borrador con `poimen pr propose`.
  - Solo una **terminal externa del operador** (fuera de los paneles de la TUI) puede inspeccionar (`pr show`), vincular issues (`pr link`) o publicar (`pr create`).

## 1. (Opcional) Que un agente proponga título y descripción

Desde su propio panel y worktree, un agente puede dejar redactada su propuesta de PR para que tú la revises:

```bash
poimen pr propose --title "Corregir cierre incompleto en holders" --description-file resumen.md
# O leyendo la descripción desde stdin:
cat resumen.md | poimen pr propose --title "Corregir cierre incompleto" --description-file -
```

- El título admite una línea de hasta 256 caracteres; la descripción hasta 16 KiB.
- La propuesta se guarda en `state.db` asociada a la rama (sobrevive a reinicios del daemon e incluso si se recrea el worktree).

## 2. Revisar qué se va a publicar (`poimen pr show`)

Desde una **terminal externa** situada dentro del repositorio o worktree (y con el daemon activo):

```bash
poimen pr show
poimen pr show --base develop --remote origin
poimen pr show --json
```

`pr show` **no sube ni modifica nada** en remoto. Muestra:
- Repositorio, rama actual, rama base y `HEAD`.
- Lista de commits respecto a la base según tu último `git fetch` (muestra los 30 más recientes y el recuento total).
- Título y descripción efectivos (indicando qué panel propuso el texto, si aplica).
- Si ya existe un Pull Request abierto para esa rama.
- Vínculos a issues o PRs asociados y aviso si hay cambios locales sin confirmar.

## 3. Vincular issues o PRs a la rama (`poimen pr link`)

```bash
poimen pr link https://github.com/org/repo/issues/123
poimen pr link                                          # ver vínculos actuales (o --json)
poimen pr link --remove https://github.com/org/repo/issues/123
```

Se admiten hasta 32 URLs de issues o PRs por rama, y se conservan al reiniciar el daemon.

## 4. Subir la rama y crear el Pull Request (`poimen pr create`)

```bash
poimen pr create
poimen pr create --title "Mi cambio" --description-file notas.md --draft
poimen pr create --base main --remote origin
```

### Cómo funciona la confirmación y la publicación segura

1. **Vista previa y confirmación:** en una terminal interactiva, `pr create` muestra el borrador completo y pregunta `[y/N]`. Fuera de una TTY (por ejemplo en un script), **no publica nada** y devuelve un recibo para confirmar explícitamente:
   ```bash
   poimen pr create --accept <RECIBO>
   ```
   Si cambia un commit, el texto, la base o el remoto antes de confirmar, el recibo caduca (`conflict`) y debes revisar de nuevo.
2. **Push estricto:** Poimen sube exactamente el commit revisado (`<head>:refs/heads/<rama>`), **sin `--force`**, sin etiquetas (`--no-follow-tags`) y sin submódulos (`--recurse-submodules=no`). Los hooks `pre-push` sí se ejecutan. Si la rama remota avanzó por otro lado, el push falla sin tocarla.
3. **Idempotencia:** si la rama ya tiene un PR abierto, Poimen solo sube los commits nuevos y conserva el título y descripción existentes. Si se pierde la conexión durante la publicación, repetir el comando encuentra el PR en lugar de duplicarlo.
4. **Ejecución en el daemon:** la subida continúa en el daemon aunque cierres la terminal (límite de 10 minutos). Si ves `it is not known whether...`, ejecuta `poimen pr show` o repite el comando para verificar el estado.

## Errores frecuentes

| Código | Causa | Qué hacer |
| --- | --- | --- |
| `gh_missing` / `gh_signed_out` | Falta `gh` o no tiene sesión iniciada | Instala `gh` y ejecuta `gh auth login` |
| `no_branch` / `branch_is_base` | `HEAD` separado o estás en la rama base | Crea o cambia a una rama de trabajo |
| `nothing_to_publish` | No hay commits por delante de la base | Haz commit o ejecuta `git fetch` |
| `unsupported_remote` | El remoto no es GitHub o usa un alias de `~/.ssh/config` | Usa una URL real `https://github.com/...` o `git@github.com:...` |
| `forbidden` | Intentaste `show`/`create`/`link` desde dentro de un panel | Ejecútalo en una terminal externa de operador |

---

**Siguientes pasos** · [Cambios en Git](https://github.com/poimEngine/poimen/wiki/Git) · [Agentes en terminal](https://github.com/poimEngine/poimen/wiki/Agentes) · [Referencia completa de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos)
