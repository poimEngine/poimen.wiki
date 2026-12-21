# Configuración con TOML y Lua

Poimen lee `config.toml` y admite `init.lua` de usuario para ajustes dinámicos. Puedes cambiar temas y atajos sin recompilar. La versión documentada no carga plugins de terceros ni interpreta YAML.

El [hito M8](https://github.com/poimEngine/poimen/milestone/16) recoge el trabajo previsto para los plugins locales. Mientras esté en desarrollo, utiliza `init.lua` para los ajustes de esta guía.

## Localizar los archivos y comprobar la configuración

```bash
poimen config path
poimen config show
poimen config check
```

Si aún no existen los archivos, genera las plantillas que quieras usar. Para empezar basta con la primera.

```bash
poimen config init
poimen config init --lua
```

Revisa lo que ya tienes antes de editar. El directorio habitual es `~/.config/poimen/`. Si has definido una ruta absoluta en `XDG_CONFIG_HOME`, consulta `poimen config path` para obtener la ubicación efectiva.

## Cómo se combinan los ajustes

| Orden | Fuente | Alcance |
| --- | --- | --- |
| 1 | Valores integrados | Base disponible incluso sin archivos. |
| 2 | `config.toml` de usuario | Tema, atajos, perfiles, roles, máquinas y límites. |
| 3 | `init.lua` de usuario | Sobrescribe valores del TOML del usuario. Admite `poimen.setup` o devolver una tabla. |
| 4 | `.poimen/config.toml` del proyecto | Solo las claves admitidas. Puede reducir límites. El tema, las máquinas y la ejecución de Lua quedan en el ámbito del usuario. |

## Ejemplo mínimo de TOML

Para un archivo nuevo, prueba este contenido. Si ya tienes una plantilla, modifica sus tablas correspondientes en lugar de duplicarlas.

```toml
schema_version = 1

[tui]
sidebar_open = true
mouse = false
border_style = "rounded"

[terminal]
scrollback_lines = 5000
confirm_multiline_paste = true

[theme]
preset = "dark"
```

## Ejemplo de Lua

En `init.lua` puedes elegir un color y cambiar el atajo de la división vertical a `Ctrl-b %`. La configuración de Lua tiene efecto cuando se carga o recarga el archivo.

```lua
poimen.setup({
  theme = { accent_pty = "#2e8b57" },
  keymap = { split_vertical = "%", split_horizontal = "s" },
})
```

Si generaste la plantilla Lua, revisa las claves que ya aparecen en ella. Una clave en esa plantilla puede ocultar un cambio que acabas de hacer en TOML. Trata `init.lua` como código de confianza y revisa su contenido antes de usarlo.

## Aplicar y volver atrás

1. Ejecuta `poimen config check` desde el directorio del proyecto. Corrige cualquier error de clave, sintaxis o permisos.
2. En la TUI pulsa `Ctrl-b r` o ejecuta `:reload`. Si cambiaste el prefijo, utiliza el que esté activo.
3. Comprueba la interfaz y consulta `poimen config show`. En una recarga fallida, la interfaz conserva la configuración válida anterior.
4. Si necesitas revertir, restaura las claves que cambiaste y vuelve a recargar.

[Esquema de configuración](https://github.com/poimEngine/poimen/blob/main/docs/configuration/schema.md) · [Añadir roles y patrones](https://github.com/poimEngine/poimen/wiki/Roles-skills-y-patrones) · [Diagnóstico](https://github.com/poimEngine/poimen/wiki/Diagnostico)
