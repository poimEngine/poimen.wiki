# Sesiones persistentes

En Poimen, una **sesión** (`s1`, `s2`, …) es un proceso hijo conectado a su terminal mediante un proceso dedicado llamado **`holder`**. Como el `holder` es independiente de la TUI y del daemon, tus programas siguen ejecutándose y conservando su pantalla VT aunque te desconectes, cierres la ventana de terminal o reinicies el daemon.

## Acciones esenciales

| Lo que necesitas | Acción |
| --- | --- |
| Salir de la TUI dejando las sesiones vivas | `Ctrl-b d` (o `q` en `NAV`) |
| Volver a todos los paneles en la TUI | `poimen tui` |
| Listar todas las sesiones del usuario | `poimen list` |
| Ver estado, topología, PID, memoria e historial | `poimen inspect s1` |
| Conectarte en crudo a una sesión desde la CLI | `poimen attach s1` |
| Salir de `poimen attach` dejando la sesión viva | `Ctrl-]` |
| Detener una sesión y limpiar sus procesos hijos | `poimen stop s1` (o `Ctrl-b x` en TUI) |

Sustituye `s1` por el ID de tu sesión. `poimen list` reúne automáticamente todas las páginas con el último estado confirmado y refresca en segundo plano; `poimen inspect s1` consulta directamente al `holder` de esa sesión.

## Ciclo de vida de una sesión

```mermaid
stateDiagram-v2
    [*] --> starting
    starting --> running
    starting --> failed
    running --> stopping
    running --> exited : El programa terminó por sí mismo
    running --> failed : Se perdió el holder
    stopping --> exited
    stopping --> terminated : Detenido por Poimen
    stopping --> failed
```

- **`exited`:** el programa acabó por sí solo (este es el evento `session.exited` que pueden observar los [plugins](https://github.com/poimEngine/poimen/wiki/Plugins)).
- **`terminated`:** detuviste la sesión desde Poimen (`poimen stop`, `Ctrl-b x` o `x` en Tasks).
- **`stopping`:** se ha solicitado el cierre y Poimen está confirmando la limpieza del árbol de procesos. Si aparece `cleanup incomplete`, consulta [Resolver un cierre incompleto](https://github.com/poimEngine/poimen/wiki/Tareas#2-resolver-un-cierre-incompleto).
- **`failed`:** falló el arranque o el `holder` desapareció sin confirmar salida.

## Trabajar solo desde la CLI

Si aún no has abierto `poimen tui`, arranca el daemon manualmente en una terminal (o en segundo plano) y crea sesiones desde otra:

```bash
poimen daemon &
poimen start --cwd "$PWD" -- /bin/sh
poimen list
poimen inspect s1
poimen attach s1
```

Puedes ubicar la sesión en un espacio o pestaña concreta con `--workspace w1` o `--tab w1:t2`.

### Reglas de argumentos y `--runtime-dir`

- Para usar otra instancia del daemon, pasa `--runtime-dir RUTA` antes del programa: `poimen --runtime-dir "$XDG_RUNTIME_DIR/poimen" start -- /bin/sh`.
- El separador `--` indica dónde empieza el comando a ejecutar. Incluso si omites `--`, Poimen deja de interpretar opciones en cuanto encuentra el nombre del ejecutable (en `poimen start mi-app --runtime-dir ./datos`, `--runtime-dir ./datos` llega íntegro a `mi-app`).

## Arranque idempotente desde scripts (`--request-id`)

Si un script crea una sesión y se corta la conexión antes de recibir la respuesta, usa `--request-id` con una clave estable desde el primer intento:

```bash
poimen start --request-id revision-42 -- /bin/sh
```

Si pierdes la respuesta, comprueba que el daemon esté activo y **repite exactamente el mismo comando con la misma clave**:

| Respuesta | Qué significa y qué hacer |
| --- | --- |
| ID de sesión + `running` | La sesión existe; reutilízala con `poimen attach` o desde `:tasks` en la TUI. |
| `starting` o `AmbiguousRecovery` | El daemon está verificando la identidad del `holder` y conserva su reserva de memoria. Consulta `poimen list` e `inspect` antes de crear otro intento. |
| `IdempotencyConflict` | Cambiaste el comando, argumentos, directorio o destino respecto al primer intento con esa clave. Usa otra clave solo si quieres abrir una sesión distinta. |
| `ResourceCapacity` | No había memoria disponible durante la ventana de espera (750 ms) y no se lanzó el proceso. Libera capacidad y reintenta. |

Sin `--request-id`, cada llamada a `poimen start` crea una terminal nueva independiente.

## Reconexión, límites de pantalla y clientes lentos

- **Tamaño máximo de pantalla:** hasta **256 filas**, **512 columnas** y **32.768 celdas**. Una pantalla con demasiados estilos puede degradarse a texto plano; si recibes `FrameTooLarge`, reduce el tamaño de la ventana o del panel y vuelve a entrar.
- **Lector lento:** si un programa imprime más rápido de lo que el cliente lee y llena la cola de salida (512 KiB), Poimen desconecta ese lector **sin detener la sesión**. La TUI reintenta reconectar el panel automáticamente; en la CLI comprueba `poimen inspect s1` y vuelve con `poimen attach s1` (reproduce hasta 64 KiB de salida reciente; guarda la salida en un archivo si necesitas un registro completo).
- **Programa que deja de leer entrada:** la cola de entrada reserva 1 MiB. Si al pegar aparece `resource_capacity`, espera a que la aplicación consuma datos y comprueba qué recibió antes de enviar el resto.
- **Confirmar que sigues en el mismo proceso:** compara `child_pid` en `poimen inspect s1`.

## Historial guardado en disco (LowMem)

En instalaciones con la política LowMem, Poimen puede volcar a disco el historial antiguo (`.spill`) de terminales inactivas sin clientes conectados y restaurarlo automáticamente al volver al panel (incluso si tu ventana ahora tiene otro ancho: recupera primero las líneas y después redimensiona).

Comprueba el estado con `poimen inspect s1`:

| Campo | Qué indica |
| --- | --- |
| `history_lines` | Líneas antiguas en memoria |
| `history_saved_lines` | Líneas en disco pendientes de restaurar (vuelve a `0` al completar la recuperación) |
| `history_disk_bytes` | Bytes ocupados en disco (vuelve a `0` al retirar el archivo `.spill`) |
| `history_trimmed_lines` | Líneas descartadas al compactar historial |
| `history_rss_reclaimed_bytes` | Descenso de RSS observado tras la última operación (`unknown` si faltó medición) |
| `history_error` | Error en el último guardado o recuperación; mantén abierta la sesión y revisa [Preguntas frecuentes](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes#qu%C3%A9-hago-si-aparece-history_error-en-poimen-inspect) |

---

**Siguientes pasos** · [Procesos, memoria y validación](https://github.com/poimEngine/poimen/wiki/Tareas) · [Referencia completa de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos) · [Archivos y directorios](https://github.com/poimEngine/poimen/wiki/Archivos)
