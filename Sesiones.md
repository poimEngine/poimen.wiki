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

Sustituye `s1` por el ID de tu sesión. Guarda los cambios antes de detenerla. Si sigue en `stopping` o ves `cleanup incomplete`, consulta [cómo resolver un cierre incompleto](https://github.com/poimEngine/poimen/wiki/Tareas#resolver-un-cierre-incompleto).

`poimen list` reúne todas las páginas de sesiones, muestra el último estado confirmado y solicita una actualización en segundo plano. Si necesitas comprobar una terminal concreta, usa `poimen inspect s1`. Una espera al consultar esa terminal puede retrasar su respuesta. Las demás sesiones siguen disponibles.

## Trabajar solo con la CLI

Si aún no hay un daemon, ejecuta `poimen daemon` en una terminal y déjala abierta. En otra terminal del mismo usuario inicia una shell en el directorio actual.

```bash
poimen start --cwd "$PWD" -- /bin/sh
poimen list
```

La respuesta de `start` muestra el ID de sesión y su panel. Usa ese ID para conectarte. Si ya abriste la TUI en esta máquina, puedes aprovechar el daemon existente.

Para comprobar si la sesión sigue viva al salir, pulsa `Ctrl-]` en `poimen attach s1` y ejecuta `poimen inspect s1`. Si aparece `state: running` con `attached_clients: 0`, el programa sigue en marcha sin clientes conectados. También puedes volver con `poimen attach s1` si se cerró la ventana del cliente.

Si gestionas varias instancias, elige la del daemon antes de indicar el programa. Por ejemplo, `poimen --runtime-dir "$XDG_RUNTIME_DIR/poimen" start -- /bin/sh` utiliza el directorio habitual de Linux cuando `XDG_RUNTIME_DIR` está definido. Puedes sustituirlo por el que usa tu daemon.

El separador `--` marca dónde empieza el programa. Si lo omites, las opciones de Poimen terminan al encontrar el nombre del ejecutable. En `poimen start mi-programa --runtime-dir ./datos`, el argumento `--runtime-dir ./datos` llega a `mi-programa`.

## Abrir una sola terminal desde un script

Elige una clave para el trabajo y úsala desde el primer intento. Este ejemplo abre una shell para revisar el cambio 42.

```bash
poimen start --request-id revision-42 -- /bin/sh
```

Si se pierde la respuesta, comprueba que el daemon esté activo y repite **el mismo comando con la misma clave**. Si la sesión sigue activa, recibirás su ID y su estado. Puedes seguir por CLI con `poimen attach s1` o entrar desde la TUI con `Ctrl-\`, `T` y Enter sobre la fila de esa sesión.

- Si ves `starting` o `AmbiguousRecovery`, consulta `poimen list` y `poimen inspect s1` con el ID que corresponda. Poimen espera a identificar el proceso y mantiene su reserva de memoria. Comprueba el resultado del trabajo antes de probar otra clave.
- Si ves `IdempotencyConflict`, revisa el programa, los argumentos, el directorio y el destino del primer intento. Usa otra clave solo cuando quieras abrir otra sesión.
- Sin `--request-id`, cada llamada a `start` pide una terminal nueva. Si ya la abriste, vuelve a ella mediante su ID.

## Volver a una terminal con historial guardado

Selecciona el panel en la TUI o ejecuta `poimen attach s1`. En la edición con LowMem puedes volver desde una ventana de otro ancho. Poimen recupera primero las líneas guardadas y después adapta la terminal a las nuevas columnas.

Desde otra terminal ejecuta `poimen inspect s1`. Sustituye `s1` por tu sesión.

| Campo | Qué indica |
| --- | --- |
| `history_saved_lines` | Líneas asociadas a la copia en disco. Vuelve a cero al completar la recuperación. |
| `history_disk_bytes` | Tamaño del historial guardado. Vuelve a cero al retirar la copia. |
| `history_trimmed_lines` | Líneas que la terminal descartó al reducir el historial. |
| `history_error` | La última operación falló. Deja abierta la sesión y [revisa el historial](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes). |

Si falla la lectura, se conserva el ancho anterior. Cuando se resuelva el problema vuelve al panel. Si las líneas ya se habían recuperado y solo falló la retirada del archivo, Poimen vuelve a intentar ese último paso sin duplicarlas.

## Si se interrumpe la conexión

Si un programa imprime más rápido de lo que puede leer tu terminal, Poimen puede cerrar esa conexión. **La sesión puede seguir trabajando**. Antes de repetir una orden, mira qué llegó a ejecutar el programa.

- En la TUI, deja abierto el panel. Poimen intenta volver a conectarlo y recuperar la pantalla. Si cerraste la interfaz, vuelve con `poimen tui`.
- En la CLI, ejecuta `poimen inspect s1`. Si ves `state: running`, usa `poimen attach s1`. Al reconectar por CLI se reproducen hasta 64 KiB de salida reciente. Para conservar un registro completo, guarda también la salida en un archivo.
- Si quieres confirmar que has vuelto al mismo proceso, compara `child_pid` con el valor anterior. Tras un reinicio del equipo, el buzón puede conservar mensajes aunque el programa ya haya terminado.

## Si la terminal deja de responder

Si al pegar texto aparece `resource_capacity`, espera a que el programa vuelva a leer. Comprueba qué parte recibió antes de enviar el resto. Si revocas un permiso de escritura, Poimen descarta la entrada pendiente de ese escritor. El programa todavía puede procesar los datos que ya recibió el sistema operativo.

Una pantalla con muchos colores puede pasar a texto plano. Si al leerla aparece `FrameTooLarge`, reduce el tamaño de la ventana o del panel y vuelve a entrar.

[Automatizar una sesión](https://github.com/poimEngine/poimen/wiki/Comandos) · [No encuentro mi panel](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes)
