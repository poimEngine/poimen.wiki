# CLI y sesiones

Si ya abriste la TUI, puedes desconectarte con `Ctrl-b d` y reutilizar el daemon. Para trabajar solo con la CLI, ejecuta `poimen daemon` en una terminal y usa otra para las órdenes. Ambas deben compartir el mismo directorio de ejecución.

## Sesiones, espacios y paneles

```bash
poimen start -- /bin/sh
poimen list
poimen workspace list
```

En un entorno nuevo, el primer arranque puede devolver `s1` y el panel `w1:p1`. Sustituye siempre los identificadores por los de tu ejecución.

| Ejemplo | Significado | Cómo se consulta |
| --- | --- | --- |
| `s1` | Sesión del proceso y su terminal | `poimen inspect s1` |
| `w1` | Espacio de trabajo | `poimen workspace list` |
| `w1:t1` | Pestaña del espacio | `poimen tab list --workspace w1` |
| `w1:p1` | Panel donde se presenta la sesión | `poimen pane list --workspace w1` |

`poimen attach s1` conecta la terminal directamente al proceso. Para salir de `attach` y mantener la sesión viva pulsa `Ctrl-]`. La TUI usa `Ctrl-b d` para ese mismo fin. Para terminar el proceso deliberadamente, usa `poimen stop s1`.

## Ejercicio reproducible de automatización

Selecciona un panel que ejecute una shell disponible. `pane run` escribe en la terminal elegida. Comprueba el destino antes de usarlo con un editor o agente activo.

```bash
poimen pane run w1:p1 "printf 'PANEL_%s\n' OK"
poimen pane wait-output w1:p1 --match PANEL_OK --timeout-ms 3000
poimen pane read w1:p1 --mode recent --lines 6
```

El texto `PANEL_OK` solo aparece completo cuando `printf` produce la salida. Así la espera no coincide con el eco de la orden. Busca `"matched": true` y verifica el campo `text` en la lectura. Una coincidencia indica que apareció texto. Para automatizar un proceso real incluye una señal que compruebe su resultado.

## Procesar JSON

Las familias `workspace`, `tab`, `pane` y `agent` dan respuestas estructuradas. El código de salida `0` indica éxito, `1` un fallo de ejecución y `2` un uso incorrecto. Comprueba el código antes de analizar la salida. Los comandos clásicos `list` e `inspect` muestran texto para personas.

Desde un panel puedes usar `poimen pane read --current --mode visible`. En una terminal externa consulta el identificador de panel. Si abres otra terminal con un directorio de ejecución distinto, verás otra instancia.

[Probar el buzón entre dos shells](https://github.com/poimEngine/poimen/wiki/Agentes-y-mensajes) · [Recuperar una sesión](https://github.com/poimEngine/poimen/wiki/Diagnostico)
