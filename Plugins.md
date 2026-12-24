# Recibir avisos con un plugin

Un plugin es un pequeño programa en Lua que reacciona a lo que pasa en Poimen. En esta versión puede hacer una cosa: mostrar un aviso cuando termina una sesión. Este ejemplo se ha **verificado en Linux x86-64**. En macOS todavía no hay soporte comprobado.

Usa un terminal **fuera de Poimen** para los comandos de esta página. Desde un panel no se puede aprobar ni parar un plugin, y así un agente tampoco puede hacerlo.

## Instalar el ejemplo

`poimen config path` muestra dónde está tu `config.toml`. Los plugins van al lado, en la carpeta `plugins`. Con la ruta predeterminada:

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

Poimen rechaza enlaces simbólicos y archivos que otros usuarios puedan modificar.

## Revisar y activar

```bash
poimen plugin check aviso
poimen plugin enable aviso
poimen plugin list
```

`check` valida los archivos sin ejecutarlos. `enable` necesita el daemon en marcha, muestra los permisos y la huella, y pregunta antes de activar. También puedes hacerlo en la TUI con `:plugins`.

## Ver el aviso

1. Abre `poimen tui` y crea una shell.
2. Sal de ella con `exit`.
3. En unos dos segundos aparece `[aviso s2] Terminó la sesión …` en la línea de estado. `s2` es la sesión que terminó.

Solo verás los avisos que lleguen con la TUI abierta. Si detienes la sesión desde Poimen no hay aviso, porque el programa no terminó por sí mismo.

## Cambiar el plugin

La aprobación vale para esos archivos exactos. Si editas `main.lua`, el plugin sigue con la versión anterior y `poimen plugin list` muestra `running-old`. Ejecuta otra vez `poimen plugin enable aviso` para revisar y activar la nueva.

## Si algo falla

Un error, un bucle o un exceso de memoria detienen solo ese plugin. Tus sesiones y los demás plugins siguen. `poimen plugin list` muestra la causa. El plugin no vuelve hasta que ejecutes `poimen plugin reload aviso` o se reinicie el daemon.

Si el daemon no arranca bien por un plugin o por `init.lua`, inícialo en modo seguro y desactiva el plugin desde otra terminal:

```bash
poimen --safe-mode daemon
poimen plugin disable aviso
```

Tus sesiones se conservan.

## Quitar el plugin

```bash
poimen plugin disable aviso
rm -r ~/.config/poimen/plugins/aviso
```

`disable` detiene el proceso, retira la aprobación, borra sus avisos y deja `enabled = false` en tu `config.toml`. Si vas a volver a una versión de Poimen sin plugins, borra también `[plugins.aviso]`: las versiones antiguas rechazan esa tabla.

[Formato, límites y mediciones](https://github.com/poimEngine/poimen/blob/main/docs/configuration/plugins.md) · [TOML y Lua](https://github.com/poimEngine/poimen/wiki/Configuracion) · [Preguntas frecuentes](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes)
