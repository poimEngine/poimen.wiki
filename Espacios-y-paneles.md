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

## Montar esta distribución

1. Abre `poimen tui` en la carpeta del proyecto.
2. Usa `Ctrl-b v` para colocar el servidor junto al editor. Si prefieres una división horizontal, usa `Ctrl-b s`.
3. Pulsa `Ctrl-b t` para abrir la pestaña de revisión. Regresa con `Ctrl-b [` y avanza con `Ctrl-b ]`.
4. Crea otro espacio con `Ctrl-b W`. Usa `Ctrl-b e` para enfocar el explorador y seleccionar el espacio que necesitas.

## Poner nombres

En la TUI pulsa `Ctrl-b :` y escribe `rename ws Aplicación` para nombrar el espacio activo. Usa `rename tab Desarrollo` para la pestaña y `rename pane Editor` para el panel. Para borrar el nombre del panel escribe `rename pane`.

También puedes usar la CLI con los identificadores de tu instancia.

```bash
poimen workspace rename w1 "Aplicación"
poimen tab rename w1:t1 "Desarrollo"
poimen pane rename w1:p1 "Editor"
```

Los nombres se guardan en la máquina y admiten hasta 32 caracteres. Elige un nombre distinto para cada elemento del mismo grupo. El identificador que usan tus scripts se mantiene aunque cambies el nombre.

## Reconocer la actividad de una terminal

Fíjate en la marca entre corchetes del panel o del explorador. Los agentes registrados muestran su proveedor. En Linux, las demás terminales pueden mostrar el programa en primer plano.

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
