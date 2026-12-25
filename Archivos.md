# Archivos y directorios

Para encontrar la configuración de tu cuenta ejecuta `poimen config path`. Las ubicaciones de la tabla corresponden a una instalación de Linux con las rutas habituales.

| Qué buscas | Dónde está |
| --- | --- |
| Ajustes y definiciones de usuario | `~/.config/poimen/config.toml` |
| Ajustes dinámicos de usuario | `~/.config/poimen/init.lua` |
| Instrucciones reutilizables | `~/.config/poimen/skills/<nombre>/SKILL.md` |
| Ajustes e instrucciones del proyecto | `.poimen/config.toml` y `.poimen/skills/` dentro del proyecto |
| Nombres, buzón, agentes, esperas y registro de eventos | `~/.local/state/poimen/state.db` |
| Copias temporales del historial de Lowmem | `~/.local/state/poimen/history/s1.spill` para la sesión `s1` |
| Espacios, pestañas y contadores de identificadores | `~/.local/state/poimen/topology.json` |
| Conexiones y procesos en curso | `$XDG_RUNTIME_DIR/poimen/` y su subdirectorio `sessions/`. En macOS, `poimen` dentro de la carpeta que muestra `getconf DARWIN_USER_DIR` |
| Último informe de cierre de `s1` | `$XDG_RUNTIME_DIR/poimen/sessions/s1/cleanup.json` |

El informe es privado y temporal. Registra la salida del proceso principal, los procesos recogidos, los que seguían vivos y el cambio de memoria observado. Si falta una medición, `reclaimed_bytes` puede ser `null`. Una sesión creada antes de actualizar Poimen puede carecer de este informe. No borres el directorio de una sesión con un [cierre pendiente](https://github.com/poimEngine/poimen/wiki/Tareas#resolver-un-cierre-incompleto).

Si defines rutas absolutas en `XDG_CONFIG_HOME` o `XDG_STATE_HOME`, sustituyen a `~/.config` y `~/.local/state` respectivamente. El subdirectorio `poimen` se mantiene.

## Varias instancias del mismo usuario

`POIMEN_RUNTIME_DIR` o `--runtime-dir` permiten usar otra instancia. Cada ruta de ejecución personalizada tiene estado propio bajo `poimen/instances/` en el directorio de estado. Para volver a las mismas sesiones utiliza la misma cuenta y la misma ruta.

## Si Poimen rechaza una ruta

El directorio de ejecución y las carpetas de las sesiones deben pertenecer a tu usuario y tener permisos `0700`. Los sockets y las credenciales usan `0600`. Comprueba con `ls -ld` la ruta que aparece en el error. Si encuentras un enlace simbólico, usa una carpeta real de tu cuenta. Conserva los archivos de las sesiones activas mientras revisas las rutas.

## Historial de terminal

Los archivos `.spill` pueden incluir texto privado que apareció en una terminal. La carpeta `history` tiene permisos `0700` y cada archivo `0600`. Conserva los archivos en su ubicación mientras la sesión siga abierta. Al recuperar las líneas se retira la copia correspondiente. Estos archivos dependen del proceso de la terminal y tienen una función distinta de las copias de seguridad.

En Linux, si `poimen inspect s1` muestra líneas en disco, puedes revisar los permisos sin abrir el archivo. Para la instancia predeterminada usa el ID de tu sesión en este ejemplo.

```bash
historial="${XDG_STATE_HOME:-$HOME/.local/state}/poimen/history"
stat -c '%U %a %h %n' -- "$historial" "$historial/s1.spill"
```

El comando muestra propietario, permisos, número de enlaces y ruta. Ambos elementos deben pertenecer a tu usuario. El archivo debe tener un solo enlace. Si usas otra instancia, busca `history` junto a su `state.db`. Poimen rechaza los cambios de permisos y conserva la copia para que puedas [reintentar la recuperación](https://github.com/poimEngine/poimen/wiki/Sesiones).

## Conservar los datos

- Mantén privados los directorios. Los archivos `daemon.auth` y `holder.auth` contienen credenciales locales. Evita compartirlos junto con los registros de diagnóstico.
- Para mover los ajustes a otra máquina, revisa y copia solo los archivos de configuración y las skills que necesites. Ajusta las rutas y los proveedores en el destino.
- Para guardar el estado, usa una copia consistente de SQLite y guarda el `topology.json` de la misma instancia y del mismo momento. Copiar solo `state.db` mientras está abierta puede dejar fuera escrituras recientes.
- Si falla el arranque, conserva la base, los archivos `-wal` y `-shm` y los bloqueos. Identifica primero qué instancia está activa.

Al actualizar desde una versión que solo guardaba contadores, se recuperan los espacios y pestañas que se pueden identificar por sus sesiones. Si un espacio vacío nunca se guardó, tendrás que volver a crearlo.

El [buzón](https://github.com/poimEngine/poimen/wiki/Mensajes) puede sobrevivir a un reinicio de la máquina. Poimen compacta el registro de recuperación de mensajes automáticamente. SQLite puede reutilizar espacio dentro del archivo aunque su tamaño en disco no disminuya. Conserva los archivos auxiliares de la base. Una sesión interactiva depende del proceso y de su terminal en ejecución.

[Cambiar los ajustes](https://github.com/poimEngine/poimen/wiki/Configuracion) · [Volver a una sesión](https://github.com/poimEngine/poimen/wiki/Sesiones) · [Preguntas frecuentes](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes)
