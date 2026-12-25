# Configuración (TOML y Lua)

Poimen funciona de fábrica sin configuración. Cuando quieras adaptarlo, ofrece un sistema validado en capas (estilo Neovim): **TOML** para ajustes declarativos y **Lua 5.4 restringido** opcional para configuración dinámica, con recarga en caliente (`Ctrl-b r`) sin cerrar tus sesiones.

## Comandos de configuración

```bash
poimen config path                           # rutas de config.toml e init.lua
poimen config init                           # crea ~/.config/poimen/config.toml (0600)
poimen config init --lua                     # crea ~/.config/poimen/init.lua (0600)
poimen config check                          # valida TOML, Lua, roles, vendors y skills
poimen config show                           # muestra los valores efectivos y su origen
poimen config explain terminal.history_bytes # explica una clave concreta y qué capa ganó
```

Usa `--force` en `config init` solo si quieres sobrescribir un archivo regular existente.

## Orden de prioridad y reglas de seguridad por capa

Poimen resuelve cuatro capas de menor a mayor prioridad:

| Orden | Capa | Ruta | Qué puede configurar |
| --- | --- | --- | --- |
| 1 | **Integrados** | Valores de fábrica | Todo |
| 2 | **TOML de usuario** | `~/.config/poimen/config.toml` | Todo (única capa permitida para `[plugins]`) |
| 3 | **Lua de usuario** | `~/.config/poimen/init.lua` | Ajustes dinámicos sobre `config.toml` (excepto `[plugins]`) |
| 4 | **TOML de proyecto** | `<proyecto>/.poimen/config.toml` | Solo subconjunto seguro: elegir un perfil de shell existente, `agents.default_provider`, reducir límites, añadir/endurecer roles, skills y patrones nuevos |

### Reglas estrictas de seguridad
- **Claves desconocidas rechazadas:** todo archivo TOML requiere `schema_version = 1` y rechaza cualquier campo desconocido.
- **Permisos de archivos:** `~/.config/poimen/`, `config.toml` e `init.lua` deben ser reales (sin enlaces simbólicos), pertenecer a tu usuario, no ser escribibles por grupo ni otros (`chmod go-w`), y pesar como máximo **64 KiB**.
- **`.poimen/config.toml` nunca puede elevar privilegios:** nunca ejecuta Lua y rechaza `[vendors]`, `[shell_profiles]`, `[machines]`, `[mesh]`, `[threads]`, `[plugins]`, `[validation]`, `[tui]`, `[theme]`, `[keymap]` y `[skills].global`. Tampoco puede subir límites de memoria/historial ni ampliar los permisos de un rol existente.
- **Recarga atómica:** si `Ctrl-b r` o `:reload` detecta un error, Poimen mantiene activa la última configuración válida.

---

## Ejemplo completo de `~/.config/poimen/config.toml`

```toml
schema_version = 1

[session]
max_concurrent = 32               # 1..=256
default_shell_profile = "bash"

[shell_profiles.bash]
program = "/bin/bash"
args = ["-l"]

[terminal]
scrollback_lines = 10000          # 0..=1_000_000 (alias: history_lines)
history_bytes = 8388608           # 1..=67_108_864 (opcional)
max_paste_bytes = 262144          # 1..=16_777_216
confirm_multiline_paste = true

[tui]
sidebar_open = true
sidebar_width = 26                # 16..=60
border_style = "rounded"          # "rounded" | "plain" | "ascii"
ascii_only = false
show_top_bar = true
show_footer = true
mouse = true

[theme]
preset = "dark"                   # "dark" | "light" | "ansi"
# Sobrescrituras opcionales en #RRGGBB:
# bar_bg = "#181e2a"
# bar_fg = "#e6edf3"
# accent_pty = "#2e8b57"
# accent_nav = "#3b82f6"
# accent_prefix = "#eab308"
# border_inactive = "#4b5563"
# selection_bg = "#2563eb"
# selection_fg = "#ffffff"

[keymap]
prefix = "ctrl-b"                 # ctrl-<a-z> (excepto ctrl-c) o ctrl-space
split_vertical = "v"              # puedes usar "%" estilo tmux
split_horizontal = "s"            # puedes usar '"' estilo tmux
next_pane = "o"
zoom_pane = "z"
new_session = "n"
detach = "d"
toggle_sidebar = "b"
focus_nav = "tab"
next_session = "j"
prev_session = "k"
stop_session = "x"
reload_config = "r"

[validation]                      # solo usuario
mode = "strict"                   # "strict" | "adaptive" | "explicit"
# En modo "explicit" añade ambos:
# workers = 2
# max_concurrent = 2

[threads]                         # solo usuario
quota_mib = 256                   # 1..=1_048_576 (se lee al arrancar el daemon)
permission_ceiling = "edit"       # "deny" | "ask" | "edit" | "full"

[agents]
default_provider = "claude"

[skills]
global = []                       # solo usuario
disabled = []
auto_detect_language = true

[mesh]                            # solo usuario
enabled = false
relays = []                       # hasta 8 URLs https://
allowed = []                      # hasta 256 IDs de 64 hex
# ssh_port = 22                   # puerto del sshd local en 127.0.0.1

# También disponibles en usuario: [vendors.<nombre>], [roles.<nombre>],
# [patterns.<nombre>], [machines.<nombre>] y [plugins.<id>].
```

---

## Capa dinámica en Lua (`~/.config/poimen/init.lua`)

Genera una plantilla con `poimen config init --lua`. Puedes llamar a `poimen.setup({ ... })` (hasta 64 veces) y/o devolver una tabla Lua:

```lua
poimen.setup({
  theme = {
    preset = "dark",
    accent_pty = "#2e8b57",
  },
  keymap = {
    prefix = "ctrl-a",
    split_vertical = "%",
    split_horizontal = '"',
  },
  shell_profiles = {
    login = { program = "/bin/sh", args = { "-l" } },
  },
})
```

### Límites del entorno Lua y fusión de perfiles
- **Entorno aislado:** cada carga crea una VM de Lua 5.4 con **8 MiB de heap** y un presupuesto de **250.000 instrucciones**, y se destruye al terminar (coste `0` en tiempo de ejecución). No existen `os`, `io`, `debug`, `package`, `require`, `load`, `pcall` ni corrutinas.
- **Perfiles de shell:** los nombres distintos de `config.toml` e `init.lua` se combinan; si Lua usa el mismo nombre que TOML, reemplaza ese perfil completo.
- **Modo seguro:** si un fallo en `init.lua` o en un plugin impide trabajar, ejecuta `poimen --safe-mode tui` o `poimen --safe-mode daemon` (omite `init.lua` y no arranca plugins).

## Limitar compilaciones y pruebas (`[validation]`)

Para compartir límites de [`poimen validate`](https://github.com/poimEngine/poimen/wiki/Tareas#5-limitar-compilaciones-y-pruebas-en-paralelo-poimen-validate) entre proyectos:

- `mode = "strict"`: 1 orden y 1 trabajador (omite `workers` y `max_concurrent`).
- `mode = "adaptive"`: en `community` equivale a `strict`; en `poimen-lowmem` elige según la RAM libre (omite `workers` y `max_concurrent`).
- `mode = "explicit"`: exige `workers` y `max_concurrent` (enteros de `1` a `65535`).

## Resolver conflictos con `.poimen/config.toml`

Si `poimen config check` rechaza una clave del proyecto:

| Clave en conflicto | Solución |
| --- | --- |
| `roles.coder.worktree` | Quita `worktree = false` del proyecto (usa `poimen spawn coder --no-worktree` para una sola sesión). |
| `roles.reviewer.must_differ_from` | Conserva el valor del usuario o crea un rol nuevo con otro nombre. |
| `roles.<nombre>.prompt` | No sobrescribas el prompt de un rol existente desde el proyecto; crea un rol nuevo con nombre propio. |
| `patterns.<nombre>` | Dale al patrón del proyecto un nombre distinto de los integrados y de tus patrones personales. |

---

**Siguientes pasos** · [Plugins locales en Lua](https://github.com/poimEngine/poimen/wiki/Plugins) · [Atajos de teclado y TUI](https://github.com/poimEngine/poimen/wiki/Atajos) · [Esquema completo en el repositorio](https://github.com/poimEngine/poimen/blob/main/docs/configuration/schema.md)
