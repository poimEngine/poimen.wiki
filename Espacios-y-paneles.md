# Espacios, pestañas y paneles

Poimen organiza todas tus terminales en una jerarquía estable de cuatro niveles: **Máquina → Espacio de trabajo (`w1`) → Pestaña (`w1:t1`) → Panel (`w1:p1`)**.

```text
local (máquina)
├── w1  "Aplicación"
│   ├── w1:t1  "Desarrollo"
│   │   ├── w1:p1  "Editor"
│   │   └── w1:p2  "Servidor"
│   └── w1:t2  "Revisión"
│       └── w1:p3  @reviewer [RO]
└── w2  "Documentación"
    └── w2:t3  "Redacción"
        └── w2:p4  Shell
```

- **Espacio de trabajo (`workspace`):** agrupa todo el trabajo de un proyecto o línea de tareas (y delimita el buzón y la visibilidad de agentes).
- **Pestaña (`tab`):** separa actividades dentro de un espacio. Cada pestaña conserva su propio árbol de divisiones (*splits*) independiente.
- **Panel (`pane`):** una terminal concreta dentro de una pestaña, respaldada por una sesión `sN` y su proceso `holder`.

Los identificadores (`w1`, `w1:t1`, `w1:p1`) son monotónicos e inmutables; los nombres visibles son etiquetas opcionales para las personas.

![Árbol de Workspaces, pestañas, paneles divididos y panel Agents en poimen tui](images/tui-principal.png)

## Variables de entorno inyectadas

Cada terminal iniciada por Poimen recibe automáticamente estas seis variables autoritativas (sobrescribiendo cualquier valor previo del entorno):

| Variable | Ejemplo | Significado |
| --- | --- | --- |
| `POIMEN_ENV` | `1` | Indica que estás dentro de un panel gestionado |
| `POIMEN_MACHINE_ID` | `local` | Identificador de la máquina |
| `POIMEN_WORKSPACE_ID` | `w1` | Espacio del panel |
| `POIMEN_TAB_ID` | `w1:t1` | Pestaña del panel |
| `POIMEN_PANE_ID` | `w1:p1` | Panel actual |
| `POIMEN_SOCKET` | `/run/user/1000/poimen/daemon.sock` | Socket del daemon (permite omitir `--runtime-dir`) |

> Cambiar `POIMEN_WORKSPACE_ID` o `POIMEN_PANE_ID` en la shell no cambia los permisos ni la identidad real: el daemon identifica cada panel por la sesión Unix y la cadena de procesos padre.

## Montar tu distribución en la TUI

1. Abre `poimen tui` en la carpeta del proyecto.
2. **Dividir el panel:** pulsa `Ctrl-b v` para dividir en columnas (vertical) o `Ctrl-b s` para dividir en filas (horizontal).
3. **Moverte y hacer zoom:** usa `Ctrl-b o` para rotar entre paneles visibles y `Ctrl-b z` para ampliar o restaurar el panel enfocado.
4. **Pestañas:** `Ctrl-b t` (o `Ctrl-b c`) crea una pestaña nueva; `Ctrl-b [` / `Ctrl-b ]` (o `H`/`L` en `NAV`) cambia de pestaña; `Ctrl-b 1`..`9` salta por posición.
5. **Espacios:** `Ctrl-b W` crea un nuevo espacio de trabajo. Pulsa `Ctrl-b e` (o `Ctrl-\`) para entrar al explorador lateral **Workspaces**.

### En el explorador lateral (`NAV`)

- `j` / `k` (o flechas): moverte por el árbol.
- `h` / `l` (o `←` / `→`): plegar y desplegar nodos, o enfocar un panel.
- `Enter`: entrar en `PTY` sobre un panel existente, o abrir la primera shell si seleccionas una pestaña/espacio vacío.
- `a`: añadir hijo (sobre un espacio crea una pestaña; sobre una pestaña crea un panel; sobre un panel hace un split vertical).
- `/`: filtrar en vivo por nombre visible, nombre de agente o ID (Enter mantiene el filtro, Esc lo borra).
- `Ctrl-b b`: ocultar o mostrar la barra lateral.

Si el ratón está activo (`tui.mouse = true`, por defecto), puedes hacer clic en cualquier panel, pestaña, fila del árbol, botón `[×]` o botón de la barra superior/inferior. Para copiar texto con el emulador de tu terminal mientras el ratón está activo, mantén `Shift` al arrastrar.

## Reservar espacios y pestañas vacías

Poimen guarda la topología en `topology.json`, incluidos los espacios y pestañas vacías, así que sobreviven a reinicios del daemon:

```bash
poimen workspace new
poimen tab new --workspace w2
poimen workspace list
poimen tab list --workspace w2
```

- Un espacio vacío aparece con `"pane_count": 0`.
- Una pestaña vacía aparece con `"panes": []` y solo se muestra en el **árbol lateral** (la barra superior muestra las pestañas con sesiones abiertas).
- Puedes abrir una shell en una pestaña vacía pulsando `Enter` o haciendo clic sobre ella en el explorador, o desde la CLI con `poimen start --tab w2:t3 -- /bin/sh`.

## Renombrar espacios, pestañas y paneles

Las etiquetas admiten de **1 a 32 caracteres**, deben ser únicas entre hermanos y sobreviven a reinicios del daemon. Los scripts siguen usando los IDs (`w1`, `w1:p1`).

- **Desde el explorador (`NAV`):** selecciona cualquier fila con `j`/`k` y pulsa **`F2`** o **`Espacio r r`**. Edita el texto (`Ctrl-u` lo vacía), pulsa `Enter` para guardar o `Esc` para cancelar. Guardar vacío borra la etiqueta.
- **Desde la paleta (`Ctrl-b :`):** `:rename ws Aplicación`, `:rename tab Desarrollo`, `:rename pane Editor` (o `:rename Editor`, que actúa sobre el panel enfocado). `:rename pane` sin nombre la elimina.
- **Desde la CLI:**

```bash
poimen workspace rename w1 "Aplicación"
poimen tab rename w1:t1 "Desarrollo"
poimen pane rename w1:p1 "Editor"
poimen pane rename w1:p1             # quita la etiqueta
```

### Prioridad del nombre en paneles de agentes

El árbol lateral y el panel **Agents** muestran primero la etiqueta manual del panel, después el `@nombre` del agente y por último el ID del panel. Si renombras el panel de `@dev` como `Revisión`, los mensajes siguen enviándose a `dev` (`poimen agent list` muestra el nombre registrado y `poimen pane list` muestra la etiqueta en `name`).

## Marcas ASCII de agente y proceso

Cada panel y cada fila del árbol muestran una etiqueta corta entre corchetes (funciona incluso con `--ascii` y en 80×24). Si hay un agente registrado, aparece su proveedor; si no, el proceso en primer plano (en macOS los scripts muestran su intérprete):

| Marca | Significado |
| --- | --- |
| `[Cl]`, `[Cx]`, `[Gm]`, `[AI]` | Claude, Codex, Gemini u otro proveedor registrado |
| `[Go]`, `[Rs]`, `[Py]`, `[Js]` | Go, Rust (`cargo`/`rustc`), Python o JavaScript (`node`/`npm`/`deno`/`bun`) |
| `[vi]`, `[git]`, `[ssh]` | Editor vi/vim/nvim, Git o SSH |
| `[dk]`, `[mk]`, `[sh]` | Docker, Make o shell en reposo |

Además, los agentes muestran iconos de estado en vivo: `!` (bloqueado / esperando aprobación), `●` (trabajando), `○` (en reposo), `✓` (terminado) y `✗` (finalizado).

## Candado de solo lectura `[RO]` y escape `Ctrl-\`

- **Candado `[RO]` / `[RW]`:** pulsa `Ctrl-b l`, `Espacio a l`, `:ro` / `:rw` o haz clic en `[RO]` en la barra superior. Evita que envíes pulsaciones accidentales a un panel (los roles de solo lectura como `reviewer`, `auditor`, `researcher` y `architect` arrancan bloqueados en `[RO]`). Este candado solo bloquea tu entrada en la TUI; no limita los permisos del programa hijo.
- **Escape universal `Ctrl-\`:** desde `PTY`, `Ctrl-\` pasa siempre a `NAV`. Si realmente necesitas enviar `SIGQUIT` (`0x1c`) al programa del panel, ejecuta `:send-sigquit`.

## Alcance desde dentro de un panel frente a terminal externa

- **Desde una terminal externa:** puedes listar y gestionar todos tus espacios de trabajo.
- **Desde una shell dentro de un panel:** `poimen list`, `poimen workspace list` y `poimen agent list` solo muestran el espacio de ese panel, y las nuevas sesiones sin `--workspace` heredan ese espacio. Para administrar otros espacios usa una terminal externa; desde un agente registrado usa [la delegación por rol](https://github.com/poimEngine/poimen/wiki/Coordinacion#4-delegar-un-hijo-desde-un-coordinador-delegate).

## Automatizar paneles desde la CLI

Puedes dividir, ejecutar comandos, leer pantalla, esperar salida y enviar teclas validadas desde scripts:

```bash
poimen pane split --pane w1:p1 --no-focus --cwd "$PWD"
poimen pane resolve w1:p2
poimen pane run w1:p2 "printf 'LISTO_%s\n' OK"
poimen pane wait-output w1:p2 --match LISTO_OK --timeout-ms 3000
poimen pane read w1:p2 --mode visible --lines 30
poimen pane send-keys w1:p2 C-c Enter
```

---

**Siguientes pasos** · [Sesiones persistentes](https://github.com/poimEngine/poimen/wiki/Sesiones) · [Atajos de teclado y TUI](https://github.com/poimEngine/poimen/wiki/Atajos) · [Referencia completa de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos)
