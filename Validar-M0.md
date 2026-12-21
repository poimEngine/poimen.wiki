# Cómo probar los cambios de M0

La [guía de uso diario](https://github.com/poimEngine/poimen/wiki/Primeros-pasos) corresponde a `main` en `953d5d6`. Esta página describe cambios en revisión del [hito M0](https://github.com/poimEngine/poimen/milestone/10). Cada ejercicio usa una rama distinta. No presupongas que una de ellas contiene las demás.

## Preparar una copia temporal

Desde un clon de `poimEngine/poimen`, abre Bash y comprueba que `origin` apunta al repositorio de Poimen. Necesitas Linux x86-64 glibc, Git, Rustup, un compilador C, Python 3 con SQLite y `ps` de procps. Usa una shell nueva para cada ejercicio. Sustituye el número por el PR que quieras validar.

```bash
git remote get-url origin
numero=192
raiz=$(mktemp -d)
git fetch origin "pull/$numero/head"
git worktree add --detach "$raiz/codigo" FETCH_HEAD
cd "$raiz/codigo"
git rev-parse HEAD
export XDG_RUNTIME_DIR="$raiz/run" XDG_STATE_HOME="$raiz/state"
export XDG_CONFIG_HOME="$raiz/config"
unset POIMEN_RUNTIME_DIR POIMEN_SOCKET
```

El checkout temporal deja intacta tu rama de trabajo. Evita usar esta shell para abrir tus sesiones habituales.

## P01 · Recuperación y rendimiento

Con el [PR #192](https://github.com/poimEngine/poimen/pull/192), ejecuta desde la copia temporal los controles de la [guía de validación](https://github.com/poimEngine/poimen/blob/97b8d3800b704dde42f356bf1f0014d2cee3ee04/docs/manual/validacion-local.md).

```bash
python3 -B -m unittest discover -s tests -p test_baseline.py
python3 -B scripts/baseline.py > "$raiz/informe.json"
resultado=$?
printf 'Código de salida %s\n' "$resultado"
python3 -m json.tool "$raiz/informe.json"
```

```mermaid
flowchart LR
    A["Seis shells y seis hijos"] --> B["Guardar PID y pantalla"]
    B --> C["Interrumpir el daemon de prueba"]
    C --> D["Adoptar los seis holders"]
    D --> E["Comparar pantallas y PID"]
    E --> F["Medir RSS y eco"]
    F --> G["Detener y buscar supervivientes"]
```

El código `0` indica una medición completa. Busca cinco entradas con `recovered=6` y `orphan_pids=[]`. Mira también `goals`. El código `1` indica una prueba fallida o incompleta. El `2` identifica permisos insuficientes durante la comprobación inicial o un destino pendiente. Revisa `stage` y `error` antes de repetir. No ejecutes el daemon como administrador para saltarte un bloqueo.

En el ensayo de referencia de `97b8d38` pasaron 135 pruebas sin omisiones y se recuperaron las 30 sesiones. Las cinco muestras de RSS sumado quedaron entre 100,34 y 101,14 MiB. Una de las cinco rondas superó el objetivo de eco P95 de 0,5 ms. Consulta los datos individuales en el PR. La suma RSS incluye páginas compartidas y depende del equipo.

## P01a · Consultar la política del daemon

En una copia del [PR #193](https://github.com/poimEngine/poimen/pull/193) preparada con `numero=193`, ejecuta este bloque. Abre un daemon temporal y lo cierra al salir del subshell.

```bash
cargo +1.96.1 build --release --locked --bin poimen
(
  bin="$PWD/target/release/poimen"
  "$bin" daemon &
  pid=$!
  trap 'kill "$pid" 2>/dev/null || true; wait "$pid" 2>/dev/null || true' EXIT
  for intento in {1..100}; do
    "$bin" list >/dev/null 2>&1 && break
    sleep 0.05
  done
  "$bin" policy 64 1024
  "$bin" policy 2048 1024
)
```

`compiled` identifica la política del cliente y `active` la del daemon. La compilación comunitaria muestra `community` y permite ambos ejemplos porque comprueba el número de sesiones en un host vacío. La primera cifra es la RAM prevista para un worker y la segunda su presupuesto en MiB. Una distribución con política de memoria puede devolver `queue` para la segunda carga. La consulta simula una decisión. No crea una sesión ni reserva memoria.

## P02 · Probar la migración sin tocar el buzón habitual

En la copia del [PR #194](https://github.com/poimEngine/poimen/pull/194) con `numero=194`, ejecuta estas pruebas. La segunda crea y retira su propio runtime temporal.

```bash
cargo +1.96.1 test --locked -p poimen-daemon sqlite_full_cannot_commit_a_partial_schema
cargo +1.96.1 test --locked -p poimen-cli --test durable_state -- --nocapture
```

| Dato | Ubicación en esta revisión |
| --- | --- |
| Sockets y metadatos de procesos | `$XDG_RUNTIME_DIR/poimen` |
| Buzón SQLite, esperas, IDs y directorio de historial | `$XDG_STATE_HOME/poimen` o `~/.local/state/poimen` |
| Ajustes y definiciones del usuario | `$XDG_CONFIG_HOME/poimen` o `~/.config/poimen` |

La prueba recupera un mensaje confirmado en WAL, conserva IDs, rechaza un segundo escritor y comprueba que una base anterior no sustituya a una ya activada. La pantalla en vivo aún depende de su holder. Lee la [guía de migración y retirada](https://github.com/poimEngine/poimen/blob/0da809ba4979f19ce82a30f75b8426f109151ced/docs/manual/estado-local.md) antes de actualizar. Conserva el runtime anterior hasta validar la migración. Evita copiar solo `state.db` con la base abierta.

## P02a · Comprobar dos escrituras simultáneas

Prepara el [PR #195](https://github.com/poimEngine/poimen/pull/195) con `numero=195`. Esta prueba usa la API interna del escritor. Todavía no hay un comando de usuario para editar recursos v2.

```bash
cargo +1.96.1 test --locked -p poimen-daemon --test resources
```

Dos operaciones leen la misma versión. Una puede escribir y la otra recibe un conflicto. Quien reciba el conflicto debe volver a leer el recurso antes de decidir si aún hace falta el cambio.

| Paso | Versión | Generación |
| --- | ---: | ---: |
| Crear la tarea | 1 | 1 |
| Modificar la especificación | 2 | 2 |
| Registrar la observación de la generación 2 | 3 | 2 |
| Repetir la misma observación | 3 | 2 |

La prueba también intenta cambiar el propietario y borrar el recurso con una limpieza pendiente. Ambas operaciones deben fallar. La [guía de recursos](https://github.com/poimEngine/poimen/blob/d1a1fac6751345e229d50857b23fb0fda8725856/docs/manual/recursos-versionados.md) detalla cómo solicitar el borrado, completar los finalizadores y comprobar que el UID retirado no se reutilice. El registro de eventos y la reconstrucción corresponden a [P02b](https://github.com/poimEngine/poimen/issues/137).

## Otras revisiones del hito

- [Creación concurrente](https://github.com/poimEngine/poimen/pull/186), [destinos SSH](https://github.com/poimEngine/poimen/pull/187) y [límites de configuración Lua](https://github.com/poimEngine/poimen/pull/188). Ejecuta `cargo +1.96.1 test --workspace --locked` en la rama que estés evaluando.
- [Concesiones duraderas](https://github.com/poimEngine/poimen/pull/190) y [autenticación de sockets](https://github.com/poimEngine/poimen/pull/191). En esta última revisión, termina las sesiones antiguas antes de cambiar de versión. Deja que Poimen gestione `daemon.auth` y `holder.auth`. No los incluyas en informes.
- El [mapa de arquitectura](https://github.com/poimEngine/poimen/pull/189) distingue el diseño objetivo de lo comprobado en cada entrega.

## Retirar la copia

Cierra las sesiones del ejercicio y su daemon. Desde `"$raiz/codigo"`, vuelve al clon original con `cd -` y ejecuta `git worktree remove "$raiz/codigo"`. El informe y los datos de prueba quedan en `"$raiz"` para revisarlos. Al cerrar la shell se recuperan las variables de entorno habituales.
