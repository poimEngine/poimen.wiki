# Tu primera sesión

En diez minutos vas a recorrer el ciclo esencial de Poimen: abrir la interfaz, entender sus modos de teclado, dividir paneles, desconectarte sin detener tus procesos, volver desde la CLI y lanzar tu primer agente de prueba sin gastar cuota de IA.

## 1. Abrir la TUI

Sitúate en la carpeta de cualquier proyecto (mejor si es un repositorio Git) y ejecuta:

```bash
poimen tui
```

Si el daemon local no estaba activo, `poimen tui` lo arranca automáticamente en segundo plano y abre tu primera sesión (`s1`). Si prefieres terminal sin colores ni bordes Unicode, usa `poimen tui --ascii`.

### Qué ves en pantalla

- **Barra superior:** nombre del host, sesión activa y PID, indicador de modo (`PTY`, `NAV`, `PREFIX`), candado de escritura (`[RW]` / `[RO]`), número de paneles, avisos de atención de agentes (`!N`) y memoria atribuida.
- **Barra de pestañas:** pestañas del espacio activo y botones clickeables para abrir las vistas principales (`[Roles]`, `[Skills]`, `[Diff]`, `[Tasks]`, `[Hosts]`, `[Patterns]`, `[?]`).
- **Barra lateral izquierda:** arriba el árbol **Workspaces** (`Espacio → Pestaña → Panel`) y abajo la lista en vivo **Agents**.
- **Área central:** las terminales abiertas en la pestaña activa.
- **Barra inferior:** atajos clickeables, paleta de comandos (`:`), filtro (`/`) y avisos transitorios.

![Vista principal de poimen tui con espacios, pestañas, splits y panel Agents](images/tui-principal.png)

## 2. Entender los tres modos de teclado

Poimen nunca secuestra `Ctrl-c` ni `Esc` cuando estás escribiendo en un programa (`vim`, `nvim`, `k9s`, agentes interactivos). Por eso distingue claramente dónde van las teclas:

| Indicador | A dónde van tus teclas | Cómo entrar / salir |
| --- | --- | --- |
| **`PTY`** | Directamente al programa del panel enfocado | Por defecto. Pulsa **`Ctrl-\`** para salir a `NAV` sin tocar `Esc` ni `Ctrl-c`. |
| **`NAV`** | Al explorador lateral, atajos rápidos (`G`, `T`, `R`, `S`, `P`, `M`, `C`, `?`) y acordes `<Space>` | Pulsa `Enter` sobre un panel (o `Esc` / `Tab`) para volver a `PTY`. |
| **`PREFIX`** | Espera una orden de Poimen tras el prefijo (`Ctrl-b`) | Pulsa `Ctrl-b`, suéltalo y pulsa la tecla de acción (ej. `v`, `s`, `d`). |

## 3. Dejar un proceso en marcha y abrir un segundo panel

En la shell del primer panel arranca un proceso continuo (o tu servidor de desarrollo):

```sh
while true; do date; sleep 5; done
```

Ahora divide la vista en dos columnas:

1. Pulsa `Ctrl-b`, suelta ambas teclas y pulsa `v`.
2. En el nuevo panel tienes otra shell independiente. Prueba `pwd` o `git status`.
3. Cambia de panel con `Ctrl-b o`, o amplía el panel actual a pantalla completa con `Ctrl-b z` (repite `Ctrl-b z` para restaurar la división).
4. También puedes hacer clic directamente en cualquier panel, pestaña o botón de la interfaz (el ratón está activado por defecto).

## 4. Desconectarte sin detener nada y volver

Pulsa **`Ctrl-b`** y después **`d`**. Volverás a tu terminal original, pero tanto el bucle del reloj como la segunda shell siguen vivos en sus procesos `holder`.

Compruébalo desde tu terminal externa:

```bash
poimen list
poimen inspect s1
```

Verás `state: running` con `attached_clients: 0`. Ahora tienes dos formas de volver:

- **Volver a toda la interfaz:** ejecuta `poimen tui`.
- **Entrar directo a una sola sesión por CLI:** ejecuta `poimen attach s1` (y sal de nuevo con `Ctrl-]`).

Cuando termines la prueba, vuelve al panel del reloj y pulsa `Ctrl-c` para parar el bucle.

## 5. Probar las vistas integradas

Desde la TUI pulsa `Ctrl-\` para entrar en `NAV` y prueba:

- **`G`** (o `:diff`): revisa los cambios Git de tu repositorio, haz `s` (stage), `u` (unstage) o `c` (`:commit`).
- **`T`** (o `:tasks`): observa los procesos vivos y la memoria atribuida a cada sesión.
- **`?`** (o `:help`): abre la guía rápida de atajos dentro de la propia TUI.
- **`Esc`** o **`q`**: cierra cualquier vista modal.

## 6. Probar un agente sin cuenta de IA

Con `poimen tui` abierto, abre otra terminal del mismo usuario en la carpeta del proyecto y lanza el **simulador integrado**:

```bash
poimen spawn coder --vendor simulator --name prueba --no-worktree "Añadir una prueba de regresión"
poimen agent list
```

Poimen crea una pestaña nueva con el panel del agente, le entrega sus instrucciones y skills en `$POIMEN_SKILLS_DIR` y lo registra en el panel **Agents** de la TUI. Entra en su panel y escribe `whoami` para ver su rol y contexto, o `exit` para cerrarlo.

---

**Siguientes pasos**
- [Arquitectura y seguridad](https://github.com/poimEngine/poimen/wiki/Arquitectura-y-seguridad) para entender cómo protege y mantiene vivas tus sesiones.
- [Espacios, pestañas y paneles](https://github.com/poimEngine/poimen/wiki/Espacios-y-paneles) para organizar proyectos grandes.
- [Proveedores y adaptadores](https://github.com/poimEngine/poimen/wiki/Proveedores) para conectar Claude, Codex, Gemini o agentes ACP.
