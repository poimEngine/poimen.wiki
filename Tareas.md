# Procesos y memoria

Si el equipo va lento, abre la vista **Tasks**. Pulsa `Ctrl-b :`, escribe `tasks` y confirma con Enter. Desde `NAV` también puedes pulsar `T`.

## Encontrar el proceso

Localiza la sesión por su ID, el rol del agente o la pestaña. La lista muestra el PID, la RAM atribuida, el estado y el bloqueo de entrada. En Linux la información depende de `/proc` y de las capacidades de cgroup disponibles. En macOS se mide con las llamadas del sistema. Una cifra ausente significa que la medición no está disponible.

- Usa las flechas y Enter para enfocar una sesión.
- Pulsa `r` para actualizar la lista.
- Guarda el trabajo antes de usar `Stop` o `x`. Estas acciones solicitan el cierre de la sesión seleccionada.

## Consultar el consumo desde la CLI

Ejecuta `poimen inspect s1` con el ID de tu sesión. Al responder la terminal verás los mismos datos de memoria que utiliza la columna **RAM** de Tasks. La CLI los muestra en bytes. Las dos lecturas pueden cambiar entre consultas.

| Campo | Cómo leerlo |
| --- | --- |
| `memory_bytes` | Memoria atribuida a la sesión. `unknown` indica que falta la medición. |
| `memory_source` | `cgroup_v2` usa el consumo del grupo de la sesión. `rss` suma la memoria residente de sus procesos y puede contar páginas compartidas varias veces. |
| `descendant_count` | Procesos vivos por debajo de la shell o programa principal. |
| `cleanup_capability` | `cgroup_v2_delegated` indica que Poimen puede gestionar el grupo. Con `process_group_limited` un proceso que se independiza puede sobrevivir a la parada. |

## Resolver un cierre incompleto

Si aparece `cleanup incomplete`, el programa principal puede haber terminado mientras quedan procesos en la sesión. Poimen mantiene la reserva de memoria y muestra `stopping`. Si aparece `stop unconfirmed`, también puede haber fallado la comunicación o la escritura del informe.

1. Sustituye `s1` por tu sesión y ejecuta `poimen inspect s1`. Si responde el proceso que gestiona la terminal, busca `cleanup_status: incomplete`. El campo `cleanup_survivors` indica cuántos procesos seguían vivos. Con cero aún puede faltar la confirmación de salida del proceso principal.
2. Espera unos segundos y ejecuta `poimen stop s1` de nuevo. Desde la TUI abre **Tasks**, pulsa `r` para actualizar, selecciona la sesión y pulsa `x`. El reintento vuelve a comprobar los procesos que quedan.
3. Consulta `poimen list` o `poimen inspect s1` para confirmar el estado. Si el cierre sigue pendiente, conserva el [directorio de la sesión](https://github.com/poimEngine/poimen/wiki/Archivos) y revisa sus permisos y el espacio disponible.

Si solo quieres salir de la interfaz y volver más tarde, usa `Ctrl-b d` para [desconectarte](https://github.com/poimEngine/poimen/wiki/Sesiones).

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

Con los roles incluidos, `poimen spawn brain` desde una terminal externa solicita la reserva Lead de 256 MiB. Desde una shell administrada, la misma orden solicita la reserva ordinaria de 128 MiB. Cambiar `POIMEN_ROLE` en el panel no eleva su prioridad. Para delegar trabajo desde un agente registrado, usa [la delegación por rol](https://github.com/poimEngine/poimen/wiki/Coordinacion#crear-un-hijo).

El daemon comprueba los cambios en `config.toml` e `init.lua` antes de reutilizar las reservas por rol. Si falla la lectura, se aplica la reserva de trabajador. Revisa los archivos con `poimen config check`.

Si aparece `queued: resource_capacity`, el daemon ya ha esperado brevemente y la solicitud ha terminado. Guarda tu trabajo, libera memoria y vuelve a pedir la sesión. Un presupuesto de cero o mal escrito impide abrir nuevas sesiones. Corrige el valor en el entorno del daemon.

Si Poimen solo puede medir parte de la memoria, puedes abrir una primera terminal con la política comunitaria o LowMem cuando no haya sesiones ni reservas pendientes y los límites conocidos lo permitan. Para abrir otra, cierra la anterior o recupera las mediciones. En Linux comprueba el acceso a `/proc` y los límites del servicio. Poimen localiza el montaje de cgroup v2 y tiene en cuenta los límites de los grupos superiores visibles.

### Averiguar por qué una terminal espera

Si quieres ver las decisiones de memoria al abrir terminales, inicia el daemon con el registro activo.

```bash
POIMEN_ADMISSION_LOG=1 poimen daemon
```

Abre una sesión desde otro cliente. En la terminal del daemon busca un registro JSON con `event` igual a `admission`. Lee `reason` para conocer el motivo, `wait_ms` para ver la espera y `outcome` para saber si se reservó memoria. `sample_age_ms` indica la antigüedad de las mediciones y `reused` cuántas se reutilizaron. El motivo `unmeasured first terminal` indica que la primera terminal arrancó con mediciones incompletas. Para dejar de registrar estas decisiones, inicia el daemon sin esa variable la próxima vez.

## Compartir recursos entre compilaciones

Puedes limitar cuántas órdenes finitas ejecutan a la vez tus terminales y agentes. Haz que cada uno use `poimen validate`. Funciona con el daemon apagado. Desde un proyecto Rust con `Cargo.toml`, ejecuta por ejemplo lo siguiente.

```bash
poimen validate --input Cargo.toml --workers 2 --max-concurrent 2 -- cargo check
```

Si cuatro terminales ejecutan esta orden, entran hasta dos a la vez. A cada herramienta se le solicitan dos trabajadores mediante `POIMEN_VALIDATION_WORKERS`, `CARGO_BUILD_JOBS` y `RUST_TEST_THREADS`. El programa decide si respeta esas variables. Los procesos iniciados directamente fuera de Poimen quedan fuera de la cola.

Para ejecutar una orden a solas y esperar como máximo un minuto entre cola y ejecución, usa `--exclusive` y `--timeout-ms`.

```bash
poimen validate --input Cargo.toml --exclusive --timeout-ms 60000 -- cargo fmt --check
```

- Repite `--input` por cada archivo que quieras vigilar. Si uno cambia o se sustituye durante la espera, verás `input_changed` y tendrás que revisar el cambio antes de volver a ejecutar la orden.
- La cola se comparte entre procesos de tu cuenta con el mismo `XDG_RUNTIME_DIR`. Si ves `unsafe_runtime`, comprueba que sea un directorio absoluto privado de tu propiedad con modo `0700`, sin enlaces simbólicos en la ruta.
- Si recibes `invalid_config`, ejecuta `poimen config check`. Además de la sintaxis, revisa los permisos del directorio de configuración. Poimen rechaza los ajustes si otros usuarios o el grupo pueden escribir en él.
- Si no indicas plazo, dispones de diez minutos. Pulsa `Ctrl+C` para cancelar. Con `process_group_limited` la limpieza de procesos que se independicen puede quedar incompleta.

Poimen devuelve un informe JSON. `queue_ms` mide la espera, `workers` muestra el límite solicitado y `outcome` indica el resultado. Si lees `failed`, consulta `exit_code`. La orden se ejecuta sin interacción y su salida se descarta. Cuando necesites los mensajes de la herramienta, configúrala para escribir en un archivo privado.

### Ajustar el paralelismo a la memoria disponible

Desde un proyecto Rust puedes dejar que Poimen elija el paralelismo de una orden.

```bash
poimen validate --input Cargo.toml --adaptive -- cargo check
```

El campo `profile` del informe indica qué eligió Poimen. `reason` explica la decisión. Los límites de una orden ya iniciada se mantienen.

| Si usas LowMem | Perfil | Trabajadores por orden | Órdenes simultáneas |
| --- | --- | --- | --- |
| Hay al menos 512 MiB de margen | `Balanced` | 2 | Hasta 4 |
| Quedan menos de 512 MiB o faltan mediciones | `Strict` | 1 | 1 |

Poimen usa el menor valor entre la RAM disponible, el margen de los cgroups y el presupuesto. Con 4 GiB disponibles y un presupuesto de 2 GiB quedan 2 GiB para decidir, salvo que un cgroup deje menos. Si quieres limitar una sola invocación, coloca la variable delante de la orden, por ejemplo `POIMEN_MEMORY_BUDGET_MIB=256 poimen validate --input Cargo.toml --adaptive -- cargo check`.

El perfil adaptativo comunitario usa `Strict`. Para pedir valores concretos en cualquiera de las ediciones sustituye `--adaptive` por `--workers 2 --max-concurrent 2`. La herramienta que ejecutas decide cuánta RAM consume.

Puedes [guardar los límites en tu configuración](https://github.com/poimEngine/poimen/wiki/Configuracion) para compartirlos entre proyectos.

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
