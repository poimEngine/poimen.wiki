# Plugins locales en Lua

Los plugins permiten reaccionar automáticamente a eventos del daemon mediante pequeños scripts en Lua 5.4 ejecutados en **procesos aislados** (`poimen plugin-host`) y sujetos a **aprobación criptográfica explícita por el operador**.

En **API v1**, un plugin puede suscribirse a la finalización natural de sesiones (`session.exited`) y mostrar avisos en la barra de estado de la TUI (`poimen.notify`). Está verificado en **Linux x86-64** y **macOS arm64**.

> [!IMPORTANT]
> Ejecuta todos los comandos `poimen plugin` desde una **terminal externa fuera de Poimen** (o desde `:plugins` en la TUI). Desde un panel de agente nunca se puede aprobar ni desactivar un plugin.

## 1. Crear un plugin de ejemplo (`aviso`)

Los plugins viven junto a tu `config.toml` de usuario, en `~/.config/poimen/plugins/<id>/`, con dos archivos obligatorios (`plugin.toml` y `main.lua`, sin enlaces simbólicos y privados para tu usuario):

```bash
umask 077
mkdir -p ~/.config/poimen/plugins/aviso
cd ~/.config/poimen/plugins/aviso

cat > plugin.toml <<'FIN'
id = "aviso"
version = "1.0.0"
api = 1
entry = "main.lua"
permissions = ["sessions.read", "ui.notify"]
FIN

cat > main.lua <<'FIN'
poimen.on("session.exited", function(event)
  poimen.notify("Terminó la sesión " .. event.uid)
end)
FIN
```

### Reglas del manifiesto (`plugin.toml`)
Todos los campos son obligatorios y se rechaza cualquier clave extra:
- `id`: 1–64 caracteres (`a-z`, `A-Z`, `0-9`, `-`, `_`), idéntico al nombre del directorio.
- `version`: versión semántica (ej. `"1.0.0"`).
- `api`: `1`.
- `entry`: `"main.lua"` (código fuente UTF-8 de hasta 64 KiB, nunca bytecode).
- `permissions`: subconjunto sin duplicados de `["sessions.read", "ui.notify"]`.

## 2. Validar, aprobar y activar

```bash
poimen plugin check aviso      # valida archivos y muestra permisos + huella SHA-256 (sin ejecutar nada)
poimen plugin enable aviso     # muestra permisos/huella, pide [y/N], aprueba, arranca y guarda enabled = true
poimen plugin list             # lista plugins, estado, permisos y último error (acepta --json)
```

- Para scripts no interactivos, aprueba una versión exacta pasando su huella: `poimen plugin enable aviso --yes <FINGERPRINT>`.
- En la TUI, abre **`:plugins`**: usa `j`/`k` para moverte, `e` o `Enter` para revisar y aprobar (`y`/`n`), `r` para recargar, `d` para desactivar y `Esc` para cerrar.

## 3. Ver el aviso en acción

1. Abre `poimen tui` y crea una shell nueva.
2. Sal de ella escribiendo `exit`.
3. En unos 2 segundos aparecerá `[aviso s2] Terminó la sesión …` en la barra de estado inferior.

- Solo se anuncian salidas naturales (`Exited`), no sesiones paradas desde Poimen (`Terminated`) ni caídas (`Failed`).
- La TUI muestra los avisos que llegan mientras está abierta (el daemon guarda en memoria los últimos 64).

## 4. Actualizar, recargar, desactivar y modo seguro

- **Aprobación vinculada al contenido:** la huella SHA-256 cubre exactamente los bytes de `plugin.toml` y `main.lua`. Si editas cualquier archivo, el plugin sigue ejecutando la versión ya aprobada y aparece como `running-old`. Ejecuta `poimen plugin enable aviso` de nuevo para revisar y aprobar la nueva versión (o `poimen plugin reload aviso` si ya estaba aprobada).
- **Aislamiento de fallos:** cada plugin tiene su propio proceso `poimen plugin-host` con entorno vacío, **8 MiB de heap Lua**, **500 ms** máximos de arranque y **50 ms** máximos por llamada. Si falla, entra en bucle o supera la memoria, solo se detiene ese plugin (estado `stopped`) y no se reinicia solo hasta `poimen plugin reload` o reinicio del daemon.
- **Modo seguro:** si `init.lua` o un plugin causan problemas al arrancar:
  ```bash
  poimen --safe-mode daemon
  poimen plugin disable aviso
  ```
- **Desinstalar:**
  ```bash
  poimen plugin disable aviso
  rm -r ~/.config/poimen/plugins/aviso
  ```
  `disable` detiene el proceso, retira la aprobación, limpia sus avisos y escribe `enabled = false` en `config.toml` (esta tabla solo se admite en `config.toml` de usuario; si vuelves a una versión anterior de Poimen sin soporte de plugins, elimina `[plugins.*]` antes).

## Referencia de la API Lua v1

- **Funciones disponibles:** `assert`, `error`, `ipairs`, `next`, `pairs`, `select`, `tonumber`, `tostring`, `type`, `math`, `string`, `table`, `utf8`, `poimen.on(event, fn)`, `poimen.notify(text)`.
- **No disponibles:** `io`, `os`, `debug`, `package`, `require`, `load`, `pcall`, corrutinas ni metatablas.
- **Evento `session.exited` (requiere `sessions.read`):** el manejador recibe `{ uid, phase = "Exited", key }` (entrega *at-most-once*, cola de hasta 64 eventos por plugin).
- **`poimen.notify(text)` (requiere `ui.notify`):** solo una vez por evento, recortado a primera línea sin caracteres de control y máximo 256 caracteres.

---

**Siguientes pasos** · [Configuración (TOML y Lua)](https://github.com/poimEngine/poimen/wiki/Configuracion) · [Especificación técnica de plugins](https://github.com/poimEngine/poimen/blob/main/docs/configuration/plugins.md) · [Preguntas frecuentes](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes)
