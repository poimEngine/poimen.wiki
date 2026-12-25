# Espacios, pestañas y paneles

Imagina que mantienes una aplicación y su documentación. Puedes dedicar un **espacio de trabajo** a la aplicación y otro a la documentación. Dentro de cada espacio, las **pestañas** separan actividades. Los **paneles** de una pestaña se ven al mismo tiempo.

```text
Aplicación
├── Desarrollo
│   ├── Editor
│   └── Servidor
└── Revisión
    └── Agente
Documentación
└── Redacción
    └── Shell
```

Los nombres del esquema ilustran una forma de organizar el trabajo.

## Desde dónde ejecutar los comandos

En una terminal externa puedes listar y administrar todos tus espacios. Desde un panel que reconoce el daemon, `poimen list`, `poimen workspace list` y `poimen agent list` muestran su espacio. Si inicias una sesión desde una shell ordinaria de ese panel, heredará el mismo espacio por defecto.

Para crear otro espacio o gestionar sesiones de otro proyecto, abre una terminal externa. Desde un agente registrado, usa [la delegación por rol](https://github.com/poimEngine/poimen/wiki/Coordinacion#crear-un-hijo). El panel conserva sus límites aunque su programa cambie de sesión Unix con `setsid` mientras Poimen pueda seguir la cadena de procesos padre.

El proceso que mantiene viva cada terminal se llama *holder*. Para redimensionar una terminal o escribir en ella como propietario, usa la TUI o la CLI desde una terminal externa. Las escrituras delegadas requieren una concesión vigente. Si necesitas aislar programas de terceros, utiliza cuentas del sistema separadas. Un proceso que pierde tanto su sesión original como sus ancestros puede parecer un cliente externo.

## Montar esta distribución

1. Abre `poimen tui` en la carpeta del proyecto.
2. Usa `Ctrl-b v` para colocar el servidor junto al editor. Si prefieres una división horizontal, usa `Ctrl-b s`.
3. Pulsa `Ctrl-b t` para abrir la pestaña de revisión. Regresa con `Ctrl-b [` y avanza con `Ctrl-b ]`.
4. Crea otro espacio con `Ctrl-b W`. Usa `Ctrl-b e` para enfocar el explorador y seleccionar el espacio que necesitas.

## Reservar una pestaña vacía

Con el daemon activo, ejecuta `poimen workspace new`. Si devuelve `w2`, crea allí una pestaña con `poimen tab new --workspace w2`. Consulta sus IDs cuando quieras.

```bash
poimen workspace list
poimen tab list --workspace w2
```

El espacio y la pestaña se conservan al reiniciar el daemon aunque no hayas abierto una terminal. Un espacio vacío tiene `pane_count` igual a cero. Una pestaña vacía tiene `panes` igual a `[]`.

Busca la pestaña en el árbol lateral. La barra superior solo muestra pestañas con sesiones. Pulsa `Ctrl-b e`, recorre el árbol con `j` y `k` y pulsa Enter sobre la pestaña para abrir una shell. También puedes hacer clic en ella. Si prefieres la CLI y su ID es `w2:t3`, usa `poimen start --tab w2:t3 -- /bin/sh`. Sustituye los IDs del ejemplo por los que devolvió tu instancia.

## Poner nombres

Para renombrar cualquier fila visible, pulsa `Ctrl-b e`, selecciónala con `j` y `k` y pulsa `F2` o `Espacio r r`. La línea inferior muestra el ID de destino y su nombre actual. Puedes editar el nombre con Retroceso o vaciarlo con `Ctrl-u`. Enter guarda y Esc cancela. Guardar el campo vacío quita el nombre. La sesión que estabas usando sigue activa.

Para cambiar el elemento activo desde la paleta, pulsa `Ctrl-b :` y escribe `rename ws Aplicación` para nombrar el espacio activo. Usa `rename tab Desarrollo` para la pestaña y `rename pane Editor` para el panel. Para borrar el nombre del panel escribe `rename pane`.

También puedes usar la CLI con los identificadores de tu instancia.

```bash
poimen workspace rename w1 "Aplicación"
poimen tab rename w1:t1 "Desarrollo"
poimen pane rename w1:p1 "Editor"
```

Los nombres se guardan en la máquina y admiten hasta 32 caracteres. Elige un nombre distinto para cada elemento del mismo grupo. El identificador que usan tus scripts se mantiene aunque cambies el nombre.

### Cuando el panel pertenece a un agente

El nombre que pongas al panel se muestra en el árbol y en Agents. Si lo quitas, vuelve a aparecer el nombre del agente o, si no hay agente, el identificador del panel. Puedes filtrar con `/` por nombre visible, nombre del agente o ID.

Por ejemplo, un panel llamado `Revisión` puede pertenecer a `@dev`. Envía los mensajes a `@dev`. Consulta `poimen pane list` para ver la etiqueta en `name` y `poimen agent list` para ver el nombre registrado.

## Reconocer la actividad de una terminal

Fíjate en la marca entre corchetes del panel o del explorador. Los agentes registrados muestran su proveedor. Las demás terminales pueden mostrar el programa en primer plano. En macOS, un script aparece con el nombre de su intérprete.

| Marca | Significado |
| --- | --- |
| `[Cl]`, `[Cx]`, `[Gm]`, `[AI]` | Claude, Codex, Gemini u otro proveedor |
| `[Go]`, `[Rs]`, `[Py]`, `[Js]` | Go, Rust, Python o JavaScript |
| `[vi]`, `[git]`, `[ssh]` | Editor vi, Git o conexión SSH |
| `[dk]`, `[mk]`, `[sh]` | Docker, Make o shell |

Si Poimen desconoce el programa, deja ese espacio libre. También puedes usar estas marcas con `poimen tui --ascii`.

## Dónde se escriben las teclas

En `PTY` escribes directamente en el programa activo. Pulsa `Ctrl-\` para pasar a `NAV`. En el explorador, `j` y `k` recorren la lista, `h` y `l` pliegan o despliegan y `/` filtra. Pulsa Enter sobre un panel para escribir en él.

Con el ratón habilitado también puedes seleccionar una pestaña o un panel con un clic. El botón de cierre puede terminar el proceso de ese panel. Para salir dejando todo abierto usa `Ctrl-b d`.

[Todos los atajos](https://github.com/poimEngine/poimen/wiki/Atajos) · [Cómo volver a un proceso](https://github.com/poimEngine/poimen/wiki/Sesiones)
