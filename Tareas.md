# Procesos, memoria y validación

Poimen incluye herramientas integradas para controlar cuánta RAM consumen tus sesiones, evitar que el equipo se quede sin memoria al abrir varios agentes, limpiar árboles de procesos sin dejar huérfanos y coordinar compilaciones pesadas en paralelo.

## 1. Monitor de procesos y RAM (`:tasks`)

Abre la vista **Tasks** en la TUI pulsando `T` en modo `NAV`, `Espacio l`, `:tasks` (o `:top`, `:lowmem`, `:ps`) o haciendo clic en `[Tasks]` en la barra superior.

Muestra una tabla en vivo con cada sesión:
- Identificador de sesión, PID, agente/rol, espacio y pestaña.
- **RAM atribuida** (en Linux vía cgroup v2 delegado o suma RSS en `/proc`; en macOS vía llamadas del sistema).
- Estado (`running`, `stopping`, …) y candado de entrada (`[RO]` / `[RW]`).

![Vista Tasks (:tasks) mostrando sesiones, PIDs, roles y RAM atribuida](images/tui-tasks.png)

### Atajos en Tasks
- `j` / `k` o flechas: seleccionar sesión.
- `Enter` (o clic en `[Focus]`): saltar al panel de esa sesión.
- `r`: refrescar mediciones de memoria.
- `x` (o clic en `[Stop]`): solicitar el cierre de la sesión seleccionada (guarda tu trabajo antes).
- `Esc` o `q`: cerrar la vista.

### Consultar los mismos datos por CLI

```bash
poimen inspect s1
```

| Campo | Interpretación |
| --- | --- |
| `memory_bytes` | Memoria atribuida a la sesión en bytes (`unknown` si no hay medición). |
| `memory_source` | `cgroup_v2` (consumo exacto del cgroup de la sesión) o `rss` (suma de memoria residente de sus procesos; puede contar páginas compartidas más de una vez). |
| `descendant_count` | Número de procesos descendientes vivos bajo el programa principal. |
| `cleanup_capability` | `cgroup_v2_delegated` (limpieza completa garantizada por cgroup) o `process_group_limited` (un proceso que se independice con `setsid` puede sobrevivir). |

## 2. Resolver un cierre incompleto

Si al parar una sesión aparece `cleanup incomplete` o `stop unconfirmed`, el proceso principal puede haber salido mientras aún quedan hijos vivos, o falló la confirmación del informe `cleanup.json`. Poimen mantiene la sesión en `stopping` y conserva su reserva de memoria hasta confirmarlo.

1. Consulta `poimen inspect s1` y revisa `cleanup_status: incomplete` y `cleanup_survivors`.
2. Espera unos segundos y repite `poimen stop s1` (o pulsa `r` y luego `x` sobre la fila en `:tasks`). El reintento vuelve a observar los procesos reales sin reutilizar una lista vieja de PIDs.
3. Verifica con `poimen list` o `poimen inspect s1`. Si persiste, **no borres** el directorio temporal de la sesión (`$XDG_RUNTIME_DIR/poimen/sessions/s1/`) y revisa permisos y espacio en disco.

## 3. Admisión de sesiones y presupuesto de memoria

Antes de abrir una terminal o un agente (incluido un agente ACP), el daemon evalúa las sesiones activas, las reservas pendientes y la memoria disponible del equipo mediante el **`ResourceGovernor`**:

- En Linux usa como presupuesto el **70 %** del menor límite entre la RAM física y los cgroups v2 visibles.
- Puedes fijar un presupuesto máximo explícito al arrancar el daemon (ejemplo: 2 GiB):

```bash
POIMEN_MEMORY_BUDGET_MIB=2048 poimen daemon
```

- Se reserva el **15 %** del presupuesto para coordinación y sobrecoste del sistema. Estimaciones iniciales por tipo de rol (`resource_role`):

| Nivel (`resource_role`) | Estimación inicial | Margen mínimo libre |
| --- | ---: | ---: |
| `lead` (p. ej. `brain`, `architect`) | 256 MiB | 128 MiB |
| `active` / `worker` (p. ej. `coder`, `tester`, shells) | 128 MiB | 256 MiB |
| `idle` | 64 MiB | 256 MiB |

- Solo una **terminal externa del operador** o una delegación autorizada (`poimen agent coord delegate`) obtiene la reserva `lead`; lanzar un rol desde una shell ordinaria dentro de un panel usa la reserva de trabajador (128 MiB), aunque modifiques `POIMEN_ROLE`.
- Si no cabe otra sesión, la solicitud espera brevemente en la cola FIFO (hasta 750 ms) y termina con `queued: resource_capacity`. Libera memoria y vuelve a intentarlo.

### Depurar decisiones de admisión

```bash
POIMEN_ADMISSION_LOG=1 poimen daemon
```

Emite registros JSON con `"event": "admission"`, `reason`, `wait_ms`, `outcome`, `sample_age_ms` y `reused`.

## 4. Política comunitaria frente a LowMem

El binario público de `poimEngine/poimen` incluye la política **`community`**. La distribución con **`poimen-lowmem`** (integrada en el mismo binario `poimen` a través del trait público `ResourceGovernor`) añade admisión consciente del presupuesto, perfiles adaptativos de validación y recuperación automática de memoria en terminales inactivas.

Comprueba qué política está activa con:

```bash
poimen policy 64 1024
```

El primer número es la memoria estimada del trabajo (MiB) y el segundo el presupuesto simulado (MiB). La consulta no crea sesiones ni modifica reservas.

| `compiled` | `active` | Significado |
| --- | --- | --- |
| `community` | `community` | Cliente y daemon usan la política comunitaria. |
| `poimen-lowmem` | `poimen-lowmem` | Ambos tienen LowMem activo. |
| `poimen-lowmem` | `community` | El cliente se conectó a un daemon compilado sin LowMem; revisa `command -v poimen` y `--runtime-dir`. |

### Recuperación automática del historial (LowMem)

Cada 2 segundos, LowMem revisa el consumo. Solo actúa sobre terminales **sin clientes conectados**, **inactivas al menos 30 segundos**, **no `lead`**, y con **al menos 256 KiB** de historial antiguo. Nunca cierra sesiones ni congela procesos (`SIGSTOP` está prohibido por contrato):

- **Desde el 75 % del presupuesto:** puede compactar el historial a los últimos 64 KiB (**las líneas recortadas se pierden**).
- **Desde el 85 %:** prefiere volcar el historial de roles `worker`/`idle` a disco (`.spill`) y restaurarlo al volver al panel.

## 5. Limitar compilaciones y pruebas en paralelo (`poimen validate`)

Cuando varios agentes o terminales ejecutan `cargo check`, `cargo test` o compilaciones pesadas a la vez, pueden saturar la CPU y la RAM. **`poimen validate`** comparte una cola de permisos por usuario en `$XDG_RUNTIME_DIR/poimen-validation-v1` (funciona incluso con el daemon apagado).

### Ejemplo con límites explícitos

```bash
poimen validate --input Cargo.toml --workers 2 --max-concurrent 2 -- cargo check
```

Si cuatro agentes ejecutan esta orden a la vez, solo entran dos simultáneamente. Poimen inyecta automáticamente:
- `POIMEN_VALIDATION_WORKERS=2`
- `CARGO_BUILD_JOBS=2`
- `RUST_TEST_THREADS=2`

### Modo exclusivo y plazo máximo

```bash
poimen validate --input Cargo.toml --exclusive --timeout-ms 60000 -- cargo fmt --check
```

- `--input ARCHIVO` (repetible): registra la huella del archivo; si cambia mientras el trabajo esperaba en cola, Poimen detiene el lanzamiento con `outcome: "input_changed"`.
- `--timeout-ms`: plazo total entre cola y ejecución (por defecto 600.000 ms = 10 minutos).
- La orden se ejecuta sin interacción y su salida no se mezcla con el informe JSON; si necesitas logs de la herramienta, redirígelos a un archivo privado.

### Modo adaptativo según la memoria libre (`--adaptive`)

```bash
poimen validate --input Cargo.toml --adaptive -- cargo check
```

| Edición / margen disponible | Perfil | Trabajadores | Órdenes simultáneas |
| --- | --- | ---: | ---: |
| `community` (siempre) | `Strict` | 1 | 1 |
| `poimen-lowmem` con ≥ 512 MiB de margen | `Balanced` | 2 | Hasta 4 |
| `poimen-lowmem` con < 512 MiB o sin mediciones | `Strict` | 1 | 1 |

Puedes fijar estos valores de forma permanente en `~/.config/poimen/config.toml` bajo `[validation]` (ver [Configuración](https://github.com/poimEngine/poimen/wiki/Configuracion#limitar-compilaciones-y-pruebas-validation)).

---

**Siguientes pasos** · [Sesiones persistentes](https://github.com/poimEngine/poimen/wiki/Sesiones) · [Configuración](https://github.com/poimEngine/poimen/wiki/Configuracion) · [SDK, archivos y protocolo](https://github.com/poimEngine/poimen/wiki/SDK-y-protocolo)
