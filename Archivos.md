# Archivos y directorios

Poimen sigue la especificación XDG en Linux y el directorio privado de usuario en macOS, separando **configuración**, **estado duradero** y **archivos temporales de ejecución**. Ejecuta `poimen config path` para localizar tus archivos de configuración activos.

## Mapa de ubicaciones (instalación estándar en Linux)

| Qué buscas | Ubicación por defecto | Permisos |
| --- | --- | --- |
| Configuración TOML de usuario | `~/.config/poimen/config.toml` | `0600` (dir sin `g+w`/`o+w`) |
| Configuración dinámica Lua de usuario | `~/.config/poimen/init.lua` | `0600` |
| Skills personalizadas de usuario | `~/.config/poimen/skills/<nombre>/SKILL.md` (y `_global/`) | privados |
| Flujos/patrones personalizados de usuario | `~/.config/poimen/patterns/<nombre>.toml` | privados |
| Plugins locales en Lua | `~/.config/poimen/plugins/<id>/{plugin.toml,main.lua}` | privados |
| Configuración, skills y flujos de proyecto | `<repo>/.poimen/{config.toml,skills/,patterns/}` | archivos regulares |
| Base de datos SQLite (WAL) | `~/.local/state/poimen/state.db` (+ `-wal`, `-shm`, `writer.lock`, `state.ready`) | `0600` (dir `0700`) |
| Espacios, pestañas y contadores | `~/.local/state/poimen/topology.json` | `0600` |
| Clave privada y membresía de la red mesh | `~/.local/state/poimen/mesh.key` y `mesh-network.json` | `0600` |
| Copias temporales de historial (LowMem) | `~/.local/state/poimen/history/<sesión>.spill` | `0600` (dir `0700`) |
| Sockets y metadatos en curso | `$XDG_RUNTIME_DIR/poimen/` *(en macOS: `poimen` dentro de `getconf DARWIN_USER_DIR`)* | `0700` / sockets `0600` |
| Credenciales locales de sockets | `$XDG_RUNTIME_DIR/poimen/daemon.auth` y `sessions/<id>/holder.auth` | `0600` |
| Puertas internas de red (`poimen-net`) | `$XDG_RUNTIME_DIR/poimen/terminals.sock` y `terminal-client.sock` | `0600` |
| Paquetes privados de skills de agentes | `$XDG_RUNTIME_DIR/poimen/skills/<uuidv7>/` (`$POIMEN_SKILLS_DIR`) | `0700` / `0600` |
| Metadatos e informe de cierre de sesión | `$XDG_RUNTIME_DIR/poimen/sessions/<id>/{meta.json,cleanup.json,holder.sock}` | `0700` / `0600` |
| Cola compartida de `poimen validate` | `$XDG_RUNTIME_DIR/poimen-validation-v1/` | `0700` |
| Worktrees Git creados para roles | `<padre_del_repo>/_worktrees/poimen-<slug>` | estándar de Git |

Si defines rutas absolutas en `XDG_CONFIG_HOME` o `XDG_STATE_HOME`, sustituyen a `~/.config` y `~/.local/state` (conservando el subdirectorio `poimen`).

## Varias instancias aisladas del mismo usuario

Si pasas `--runtime-dir <RUTA>` o defines `POIMEN_RUNTIME_DIR`, Poimen aísla automáticamente el estado persistente de esa instancia bajo `~/.local/state/poimen/instances/<ruta-en-hex>/`. Usa siempre la misma cuenta y el mismo `--runtime-dir` para reconectarte a esa instancia.

## Si Poimen rechaza una ruta al arrancar

Poimen valida estrictamente las rutas sensibles antes de iniciar o leer configuración:
- El directorio de ejecución, `sessions/`, las carpetas de sesión, `~/.config/poimen/` y los plugins deben ser **directorios reales** (sin enlaces simbólicos), propiedad de tu UID y **sin permiso de escritura para grupo ni otros** (`chmod 700` o `chmod go-w`).
- Si aparece un error de permisos en `~/.config/poimen` tras crearlo manualmente bajo `umask 0002`, ejecuta `chmod go-w ~/.config/poimen ~/.config/poimen/config.toml`.
- Nunca borres manualmente la carpeta de una sesión con un [cierre pendiente](https://github.com/poimEngine/poimen/wiki/Tareas#2-resolver-un-cierre-incompleto).

## Archivos `.spill` de historial (LowMem)

Los archivos `history/<sesión>.spill` pueden contener texto privado que apareció en una terminal. Poimen valida propietario, permisos (`0600`), un único enlace duro y contenido antes de restaurarlos; al completar la recuperación los retira automáticamente.

En Linux puedes comprobar sus permisos sin abrir el contenido:

```bash
historial="${XDG_STATE_HOME:-$HOME/.local/state}/poimen/history"
stat -c '%U %a %h %n' -- "$historial" "$historial/s1.spill"
```

## Copias de seguridad y privacidad

- **Nunca compartas ni incluyas en reportes:** `daemon.auth`, `holder.auth`, `mesh.key`, archivos `.spill` ni tu `state.db` (contiene mensajes del buzón, historial de hilos ACP y propuestas de PR).
- **Migrar configuración a otro equipo:** copia solo `config.toml`, `init.lua`, tus `skills/`, `patterns/` y `plugins/` (revisando rutas, proveedores y aprobaciones de plugins en destino).
- **Respaldar estado local:** haz siempre una copia consistente de SQLite (incluyendo `-wal` y `-shm` o con el daemon detenido / backup online de SQLite) junto con el `topology.json` del mismo instante. Copiar solo `state.db` en caliente puede omitir transacciones recientes.
- **Guardado de archivos vía SDK (`files_save`):** si el daemon se interrumpe bruscamente durante un guardado, puede quedar un temporal `.poimen-save-*.tmp` en la carpeta del proyecto; puedes eliminarlo sin riesgo.

---

**Siguientes pasos** · [Arquitectura y seguridad](https://github.com/poimEngine/poimen/wiki/Arquitectura-y-seguridad) · [Configuración (TOML y Lua)](https://github.com/poimEngine/poimen/wiki/Configuracion) · [Preguntas frecuentes](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes)
