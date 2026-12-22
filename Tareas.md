# Procesos y memoria

Si el equipo va lento, abre la vista **Tasks**. Pulsa `Ctrl-b :`, escribe `tasks` y confirma con Enter. Desde `NAV` también puedes pulsar `T`.

## Encontrar el proceso

Localiza la sesión por su ID, el rol del agente o la pestaña. La lista muestra el PID, la RAM atribuida, el estado y el bloqueo de entrada. En Linux la información depende de `/proc` y de las capacidades de cgroup disponibles. Una cifra ausente significa que la medición no está disponible.

- Usa las flechas y Enter para enfocar una sesión.
- Pulsa `r` para actualizar la lista.
- Guarda el trabajo antes de usar `Stop` o `x`. Estas acciones terminan la sesión seleccionada.

## Consultar el consumo desde la CLI

Ejecuta `poimen inspect s1` con el ID de tu sesión. Al responder la terminal verás los mismos datos de memoria que utiliza la columna **RAM** de Tasks. La CLI los muestra en bytes. Las dos lecturas pueden cambiar entre consultas.

| Campo | Cómo leerlo |
| --- | --- |
| `memory_bytes` | Memoria atribuida a la sesión. `unknown` indica que falta la medición. |
| `memory_source` | `cgroup_v2` usa el consumo del grupo de la sesión. `rss` suma la memoria residente de sus procesos y puede contar páginas compartidas varias veces. |
| `descendant_count` | Procesos vivos por debajo de la shell o programa principal. |
| `cleanup_capability` | `cgroup_v2_delegated` indica que Poimen puede gestionar el grupo. Con `process_group_limited` un proceso que se independiza puede sobrevivir a la parada. |

Si aparece `stop unconfirmed`, revisa el estado con `poimen inspect s1`. Espera la confirmación antes de dar por terminado el proceso.

## Abrir una sesión con poca memoria

Al pedir otra terminal desde la CLI o la TUI, el daemon comprueba el consumo de las sesiones, las reservas pendientes y la memoria disponible en el equipo. En Linux toma como presupuesto el 70 % del menor límite entre la RAM física y los grupos de memoria de Linux (cgroup v2).

Para reservar más memoria a otras aplicaciones, puedes fijar un máximo al iniciar el daemon. Este ejemplo limita el presupuesto gestionado a 2 GiB.

```bash
POIMEN_MEMORY_BUDGET_MIB=2048 poimen daemon
```

El cálculo deja el 15 % del presupuesto para coordinación. Estos son los valores iniciales por tipo de trabajo.

| Tipo | Estimación inicial | RAM que debe quedar libre |
| --- | ---: | ---: |
| Lead | 256 MiB | 128 MiB |
| Active o Worker | 128 MiB | 256 MiB |
| Idle | 64 MiB | 256 MiB |

Las reservas se usan para decidir si cabe otra sesión. Los programas que ya están abiertos pueden seguir consumiendo memoria.

Si aparece `queued: resource_capacity`, el daemon ya ha esperado brevemente y la solicitud ha terminado. Guarda tu trabajo, libera memoria y vuelve a pedir la sesión. Si el mensaje indica que falta una medición, comprueba el acceso a `/proc` y los límites del servicio. Una medición ausente también pausa las aperturas.

## Qué ocurre con el historial al faltar memoria

En una instalación con Lowmem, Poimen revisa el consumo cada dos segundos. Para reducirlo elige una terminal sin clientes conectados, con al menos 30 segundos sin actividad y 256 KiB de líneas antiguas. La pantalla visible y la salida reciente siguen disponibles.

- A partir del 75 % del presupuesto puede conservar solo las últimas líneas que caben en 64 KiB. **Las líneas que se recortan se pierden**.
- A partir del 85 % prefiere guardar en disco el historial de los roles Worker e Idle. Al volver al panel, la terminal recupera las líneas guardadas.
- Poimen comprueba el consumo de nuevo después de cada operación. La recuperación automática de memoria nunca cierra tus sesiones.

Para comprobar una sesión, sustituye `s1` por su identificador.

```bash
poimen inspect s1
```

| Campo | Qué te indica |
| --- | --- |
| `history_lines` | Líneas antiguas que permanecen en la memoria de la terminal. |
| `history_saved_lines` | Líneas guardadas en disco que esperan la confirmación de recuperación. |
| `history_disk_bytes` | Tamaño del contenido guardado en disco. |
| `history_trimmed_lines` | Líneas descartadas por la compactación. |
| `history_rss_reclaimed_bytes` | Descenso de memoria residente observado en la última operación. Cero indica que no bajó. `unknown` indica que falta una medición. |
| `history_error` | Motivo por el que surgió un problema al guardar o recuperar el historial. |

Si hay un error, [conserva la sesión y revisa la copia](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes). Después de reiniciar el daemon, las terminales que siguen vivas pueden recuperar el historial guardado. Poimen evita recortar esas terminales si desconoce su rol original.

## Consultar la política de memoria

Desde otra terminal conectada al mismo daemon puedes consultar qué política usa y cómo evaluaría una tarea.

```bash
poimen policy 64 1024
```

El primer número es la memoria estimada del trabajo y el segundo es el presupuesto, ambos en MiB. `compiled` identifica la política del cliente y `active` la del daemon.

`probe.decision` informa de una simulación sobre una máquina vacía. `allow` indica que la política admitiría el trabajo, `queue` que lo aplazaría y `deny` que lo rechazaría. Esta consulta deja intactas las sesiones y la memoria disponible.

## ¿Cómo sé si estoy usando Lowmem?

Con el daemon abierto, ejecuta `poimen policy` y compara los campos `compiled` y `active`.

| `compiled` | `active` | Qué estás usando |
| --- | --- | --- |
| `community` | `community` | El cliente y el daemon utilizan la política comunitaria. |
| `poimen-lowmem` | `poimen-lowmem` | El ejecutable incluye Lowmem y el daemon lo tiene activo. |
| `poimen-lowmem` | `community` | El cliente está conectado a un daemon con otra política. Comprueba `command -v poimen` y el [directorio de ejecución](https://github.com/poimEngine/poimen/wiki/Archivos). |

La distribución con Lowmem utiliza el mismo comando `poimen`. Lowmem va dentro del ejecutable. Puedes usarlo sin instalar otro programa ni arrancar un servicio adicional. Una decisión en `probe` solo describe la consulta simulada. Por sí sola no reserva memoria para futuras sesiones.

[Inspeccionar una sesión](https://github.com/poimEngine/poimen/wiki/Sesiones) · [Consultar otra máquina](https://github.com/poimEngine/poimen/wiki/Equipos-remotos)
