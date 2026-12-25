# Atajos de teclado y guía de la TUI

Esta referencia recoge todos los modos, atajos, acordes estilo LazyVim, comandos `:` y controles de las vistas modales y del chat de `poimen tui`.

> Para ejecutar `Ctrl-b v`, pulsa `Ctrl` y `b` a la vez, suéltalos y pulsa `v`. Una mayúscula como `W` requiere `Mayús`. Los atajos con prefijo son personalizables en `[keymap]` ([Configuración](https://github.com/poimEngine/poimen/wiki/Configuracion)).

## 1. Modos de foco

| Indicador | Qué recibe las teclas | Cómo cambiar |
| --- | --- | --- |
| **`PTY`** | El programa del panel enfocado (`Ctrl-c` y `Esc` pasan intactos) | **`Ctrl-\`** pasa a `NAV` (para enviar `SIGQUIT` literal al programa usa `:send-sigquit`). |
| **`PREFIX`** | Espera la siguiente tecla tras el prefijo (`Ctrl-b`) | Pulsa la tecla de acción, o repite `Ctrl-b` para enviar un `Ctrl-b` literal al programa. |
| **`NAV`** | Explorador lateral **Workspaces**, atajos directos y acordes `<Space>` | `Enter`, `Esc` o `Tab` vuelven a `PTY`. |
| **`CMD`** / **`FILTER`** | Barra inferior `:` o filtro en vivo `/` | `Enter` ejecuta/fija, `Esc` cancela (`Ctrl-u` borra texto en renombres). |

*(En una conexión directa con `poimen attach` o `poimen mesh terminal`, la tecla para desconectarse es **`Ctrl-]`**.)*

## 2. Atajos con prefijo (`Ctrl-b` por defecto, en modo `PTY`)

| Teclas | Acción |
| --- | --- |
| `Ctrl-b v` / `Ctrl-b s` | Dividir verticalmente (columnas) / horizontalmente (filas) |
| `Ctrl-b o` / `Ctrl-b z` | Siguiente panel / alternar zoom (`[ZOOM]`) |
| `Ctrl-b n` | Nueva sesión / pestaña |
| `Ctrl-b t` o `Ctrl-b c` | Nueva pestaña en el espacio activo |
| `Ctrl-b W` | Nuevo espacio de trabajo |
| `Ctrl-b [` / `Ctrl-b ]` (o `H` / `L`) | Pestaña anterior / siguiente |
| `Ctrl-b 1` a `Ctrl-b 9` | Ir a la pestaña 1..9 |
| `Ctrl-b j` / `Ctrl-b k` (o `↓` / `↑`) | Sesión siguiente / anterior |
| `Ctrl-b e` / `Ctrl-b Tab` / `Ctrl-b ←` | Enfocar el explorador lateral (`NAV`) |
| `Ctrl-b b` | Mostrar u ocultar la barra lateral |
| `Ctrl-b !` | Saltar al siguiente agente que necesita atención (`blocked`/`done`) |
| `Ctrl-b l` | Alternar candado de solo lectura `[RO]` / `[RW]` |
| `Ctrl-b :` | Abrir la paleta de comandos `:` |
| `Ctrl-b r` | Recargar `config.toml` e `init.lua` en caliente |
| `Ctrl-b d` (o `Ctrl-b q`) | Desconectar la TUI dejando las sesiones vivas |
| `Ctrl-b x` | Solicitar parada de la sesión activa |
| `Ctrl-b Ctrl-b` | Enviar un `Ctrl-b` literal al programa del panel |

## 3. Navegación y acordes `<Space>` (modo `NAV`)

### Teclas directas en `NAV`

| Teclas | Acción |
| --- | --- |
| `j` / `k` o `↓` / `↑` | Moverse por el árbol **Workspaces** (y filas remotas `@ID`) |
| `h` / `←` y `l` / `→` | Plegar / desplegar o enfocar |
| `Enter` | Entrar en el panel, abrir shell en pestaña vacía o abrir terminal remota |
| `a` | Añadir hijo (pestaña en espacio, panel en pestaña, o split vertical) |
| `F2` | Renombrar en línea el espacio, pestaña o panel seleccionado |
| `/` | Filtrar el árbol en vivo por nombre, agente o ID |
| `:` | Abrir la paleta de comandos |
| `t` / `W` | Nueva pestaña / nuevo espacio |
| `H` / `[` y `L` / `]` y `1`..`9` | Cambiar de pestaña |
| `!` | Saltar al siguiente agente que requiere atención |
| **`R`** / **`S`** / **`G`** / **`T`** | Abrir modal **Roles** / **Skills** / **Git Diff** / **Tasks** |
| **`M`** / **`P`** / **`C`** / **`?`** | Abrir **Hosts (Mesh)** / **Patterns** / **Chat ACP** / **Ayuda** |
| `q` o `d` | Desconectar la TUI |

### Acordes `<Space>` estilo LazyVim (en `NAV`)

| Secuencia | Acción |
| --- | --- |
| `Space e` | Mostrar / ocultar barra lateral |
| `Space r r` | Renombrar la fila seleccionada en el explorador |
| `Space r l` / `Space r s` / `Space r n` | Modal **Roles** / prellenar `:spawn ` / prellenar `:role new ` |
| `Space s l` / `Space s n` / `Space s a` | Modal **Skills** / prellenar `:skill new ` / prellenar `:skill add ` |
| `Space g d` o `Space g s` | Abrir **Git Changes / Diff** |
| `Space l` / `Space m` / `Space p` | Abrir **Tasks** / **Hosts** / **Patterns** |
| `Space w v` / `Space w s` / `Space w w` / `Space w z` | Split vertical / horizontal / siguiente panel / zoom |
| `Space w n` / `Space w q` | Nuevo espacio / detener sesión activa |
| `Space t n` / `Space t l` / `Space t h` | Nueva pestaña / siguiente / anterior |
| `Space a n` / `Space a l` | Siguiente agente bloqueado / alternar `[RO]` |
| `Space c r` | Recargar configuración |

## 4. Vistas modales y atajos internos

En todos los modales estándar: `j`/`k` o flechas o rueda desplazan, `Esc` o `q` cierran, y `R`/`S`/`G`/`T`/`M`/`P`/`?` cambian directamente a otro modal.

| Vista | Cómo abrir | Acciones internas |
| --- | --- | --- |
| **Roles** | `R` · `:roles` | `Enter` lanza el rol seleccionado en una pestaña nueva |
| **Skills** | `S` · `:skills` | `Espacio` / `Enter` activa o desactiva el estado `[global]` (no en skills de proyecto) |
| **Git Changes** | `G` · `:diff` | `s` stage · `u` unstage · `r` refrescar · `c` abrir `:commit ` |
| **Tasks (RAM)** | `T` · `:tasks` | `Enter` enfocar sesión · `r` refrescar memoria · `x` parar sesión |
| **Hosts (SSH + Mesh)** | `M` · `:hosts` | `Enter` conectar por SSH a máquina estática · `m` mostrar/ocultar equipos mesh en sidebar · `a`→`y` aprobar petición `WAITING TO JOIN` · `d` denegar |
| **Plugins** | `:plugins` | `e` / `Enter` revisar permisos (`y` aprueba, `n` cancela) · `r` recargar · `d` desactivar |
| **Patterns** | `P` · `:patterns` | `Enter` lanza el patrón clásico seleccionado |
| **Catalog** | `:catalog ...` | `j`/`k` leer propuesta · `y` confirmar recibo y guardar · `Esc`/`q` cancelar |
| **Work (Flujos)** | `:work [w1]` | `a`/`Enter` en `?` responder pregunta · `Enter` en resultado leer detalle · `x`→`y` cancelar · `r`→`y` reanudar |
| **Remote Terminal** | `:remote ...` o sidebar | `Ctrl-\` salir dejando la terminal remota viva (`Esc` mientras conecta). En modo `WRITE` envía teclas; en `WATCH` solo observa |
| **Chat ACP** | `C` · `:chat [w1]` | Pantalla completa: lista (`n` nuevo, `Enter` abrir), lectura (`i` escribir, `a` permiso/pregunta, `Q` cola, `Enter` plegar herramienta), escritura (`Enter` enviar, `Alt+Enter`/`Ctrl-J` nueva línea, `Ctrl-T` steer), permiso (`1`–`9`/`Tab`/`x`/`Enter`), `Ctrl-C` parar turno, `Ctrl-\` volver a `NAV` |

## 5. Paleta de comandos (`:`)

Abre con `Ctrl-b :` desde `PTY` o `:` desde `NAV`:

- **Topología y paneles:** `:ws new` · `:tabnew` · `:tab next|prev` · `:vs` / `:sp` · `:zoom` · `:rename [ws|tab|pane] [nombre]` · `:stop` · `:neotree` / `:sidebar`
- **Agentes, roles y skills:** `:spawn <rol> [--skill S|--no-skill S] [tarea]` · `:agent <nombre> [cmd]` · `:role list` · `:role new <nombre> [vendor] [skills...]` · `:role add-skill <rol> <skill>` · `:skill list` · `:skill new <nombre> [desc]` · `:skill add <skill> <rol>` · `:skill global <skill>` · `:nb`
- **Patrones, catálogo y trabajo:** `:patterns` · `:pattern run <nombre> [tarea]` · `:catalog <subcomando...>` · `:work [w1]` · `:work submit <doc|@plantilla> <rev> <objetivo>`
- **Chat, Git, red y sistema:** `:chat [w1]` · `:diff` · `:commit <mensaje>` · `:tasks` · `:hosts` · `:remote <prefijo-id> <sesión> [write]` · `:plugins` · `:ro` / `:rw` · `:send-sigquit` · `:reload` · `:q` / `:detach` · `:help`

## 6. Uso con ratón (`tui.mouse = true`)

- **Clic:** enfoca paneles, selecciona pestañas o filas del árbol/Agents, abre botones `[+Tab]`, `[+WS]`, `[Roles]`, `[Skills]`, `[Diff]`, `[Tasks]`, `[Hosts]`, `[Patterns]`, `[?]`, alterna `PTY`/`NAV`, `[RO]`/`[RW]`, `[ZOOM]`, cierra con `[×]` o acciona la barra inferior.
- **Rueda:** desplaza el árbol, la lista **Agents** independientemente, modales y el historial del chat.
- **Programas internos:** si `vim`, `nvim` o `htop` activan captura de ratón, Poimen les reenvía clics y rueda en coordenadas locales del panel. Mantén `Shift` al arrastrar para copiar con tu terminal.

---

**Siguientes pasos** · [Configuración (TOML y Lua)](https://github.com/poimEngine/poimen/wiki/Configuracion) · [Referencia completa de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos) · [Conversaciones ACP](https://github.com/poimEngine/poimen/wiki/Conversaciones-y-hilos)
