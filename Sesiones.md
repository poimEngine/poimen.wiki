# Desconectar y volver

Una sesión es un programa conectado a su terminal. El daemon local conoce las sesiones del usuario y cada una tiene un proceso propio, llamado *holder*, que conserva la terminal y su pantalla.

| Lo que necesitas | Acción |
| --- | --- |
| Salir de la interfaz y dejar los procesos vivos | `Ctrl-b d` |
| Volver a los paneles | `poimen tui` |
| Enumerar las sesiones | `poimen list` |
| Ver el estado, el panel y el PID | `poimen inspect s1` |
| Entrar directamente en una sesión | `poimen attach s1` |
| Salir de `attach` y mantener el programa | `Ctrl-]` |
| Terminar una sesión y sus procesos asociados | `poimen stop s1` |

Sustituye `s1` por el ID de tu sesión. Guarda los cambios antes de detenerla.

`poimen list` devuelve el último estado confirmado y solicita una actualización en segundo plano. Si necesitas comprobar una terminal concreta, usa `poimen inspect s1`. Una espera al consultar esa terminal puede retrasar su respuesta. Las demás sesiones siguen disponibles.

## Trabajar solo con la CLI

Si aún no hay un daemon, ejecuta `poimen daemon` en una terminal y déjala abierta. En otra terminal del mismo usuario inicia una shell en el directorio actual.

```bash
poimen start --cwd "$PWD" -- /bin/sh
poimen list
```

La respuesta de `start` muestra el ID de sesión y su panel. Usa ese ID para conectarte. Si ya abriste la TUI en esta máquina, puedes aprovechar el daemon existente.

## Volver a una terminal con historial guardado

Selecciona el panel en la TUI o ejecuta `poimen attach s1`. La terminal recupera las líneas que Lowmem haya guardado en disco. Puedes consultar el resultado con `poimen inspect s1` desde otra terminal. El campo `history_saved_lines` vuelve a cero cuando la copia se ha instalado y retirado. Si aparece `history_error`, deja abierta la sesión y consulta [cómo revisar el historial](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes).

## Si se interrumpe la conexión

Vuelve a abrir la TUI. Cuando el holder y el programa permanecen vivos, el daemon puede recuperar la sesión. Si el equipo se reinició o el programa terminó, el historial del buzón puede seguir disponible aunque el proceso ya haya desaparecido.

[Automatizar una sesión](https://github.com/poimEngine/poimen/wiki/Comandos) · [No encuentro mi panel](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes)
