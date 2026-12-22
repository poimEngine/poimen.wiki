# Configurar Poimen con TOML y Lua

Puedes usar Poimen con los valores de fábrica. Si quieres personalizarlo, localiza primero los archivos y consulta los valores que está aplicando.

```bash
poimen config path
poimen config show
```

## Cambiar el aspecto y el historial

Si aún no tienes un archivo de usuario, `poimen config init` genera un `config.toml` de ejemplo. En un archivo existente, edita cada tabla en su sitio para evitar duplicados. Este ejemplo desactiva el ratón, redondea los bordes y conserva hasta 5.000 líneas de desplazamiento por terminal.

```toml
schema_version = 1

[tui]
mouse = false
border_style = "rounded"

[terminal]
scrollback_lines = 5000

[theme]
preset = "dark"
```

Para una terminal con fondo claro usa `preset = "light"`. Si tienes muchas terminales abiertas, reducir `scrollback_lines` limita la cantidad de texto que conserva cada una.

## Cambiar un atajo con Lua

`poimen config init --lua` genera la plantilla de usuario. Este fragmento de `init.lua` cambia el color del modo de escritura y asigna `Ctrl-b %` a la división vertical.

```lua
poimen.setup({
  theme = { accent_pty = "#2e8b57" },
  keymap = { split_vertical = "%" },
})
```

Lua se ejecuta en un entorno limitado de configuración. Puedes calcular valores y devolver una tabla. No hay acceso a `os`, `io` ni `require`. Si solo necesitas valores fijos, basta con TOML.

## Añadir un perfil de shell sin perder el predeterminado

Para conservar una shell normal y añadir una de inicio de sesión, define primero `plain` en tu `config.toml` de usuario. Si ya tienes la tabla `[session]`, añade la opción dentro de la tabla existente.

```toml
[session]
default_shell_profile = "plain"

[shell_profiles.plain]
program = "/bin/sh"
```

Añade el perfil `login` en tu `init.lua` de usuario, antes de cualquier `return` final.

```lua
poimen.setup({
  shell_profiles = {
    login = { program = "/bin/sh", args = { "-l" } },
  },
})
```

Ejecuta `poimen config check`. Poimen conserva `plain` como perfil predeterminado y añade `login`. Si usas el mismo nombre en ambos archivos, Lua reemplaza ese perfil completo. Incluye los argumentos que quieras conservar.

Para elegir `login` solo en un proyecto, usa `default_shell_profile = "login"` dentro de `[session]` en su `.poimen/config.toml`. El proyecto solo puede seleccionar perfiles que hayas definido en tus archivos de usuario.

## Limitar compilaciones y pruebas

Para compartir los límites de [`poimen validate`](https://github.com/poimEngine/poimen/wiki/Tareas) entre proyectos, añade esta sección al `config.toml` de usuario. El ejemplo permite dos órdenes a la vez y solicita dos trabajadores por orden.

```toml
[validation]
mode = "explicit"
workers = 2
max_concurrent = 2
```

Los dos números son obligatorios en modo explícito y aceptan valores de 1 a 65535. Para el modo predeterminado usa `mode = "strict"` y quita las dos líneas numéricas. Se ejecuta una orden con un trabajador. Con `mode = "adaptive"` también debes quitar ambas líneas. La edición comunitaria usa el perfil estricto. LowMem [elige el paralelismo según la memoria](https://github.com/poimEngine/poimen/wiki/Tareas#ajustar-el-paralelismo-a-la-memoria-disponible) al iniciar cada orden.

En Lua puedes usar `poimen.setup({validation = {mode = "strict"}})`. Si cambias de modo, revisa ambos archivos para evitar mezclar las opciones explícitas con las adaptativas. Estos ajustes son personales y se leen en cada ejecución. `poimen config explain validation` muestra los valores efectivos. El límite de sesiones interactivas se ajusta por separado con `session.max_concurrent`.

## Aplicar el cambio

1. Ejecuta `poimen config check` desde el directorio del proyecto.
2. En la TUI pulsa `Ctrl-b r` o elige `:reload`. Si falla la recarga, se conservan los últimos ajustes válidos.
3. Comprueba el efecto con `poimen config show`. Para deshacerlo, restaura el valor y repite la recarga.

## Qué archivo tiene prioridad

Poimen carga los valores integrados, el `config.toml` de usuario, el `init.lua` de usuario y por último las opciones admitidas de `.poimen/config.toml` del proyecto. Si Lua establece el mismo atajo que TOML, se aplica Lua. El proyecto puede restringir permisos. Si necesitas habilitar el lanzamiento de otros roles, conceder prioridad `lead` o ampliar los permisos de un rol, edita tus ajustes personales. Los proveedores, las máquinas y la ejecución de Lua se configuran a nivel de usuario.

## Resolver un conflicto entre el proyecto y tus roles

Ejecuta `poimen config check` desde el proyecto. El error identifica el archivo y la clave que hay que revisar en `.poimen/config.toml`.

| Si aparece esta clave | Cómo continuar |
| --- | --- |
| `roles.coder.worktree` | Quita `worktree = false` para mantener la copia de Git del rol. Para una sola ejecución en el directorio original puedes usar `poimen spawn coder --no-worktree`. |
| `roles.reviewer.must_differ_from` | Conserva el rol de referencia que ya tenías configurado o crea otro rol con un nombre distinto. |
| `roles.<nombre>.prompt` | Guarda las instrucciones personales de un rol existente en tu configuración de usuario. Para compartir instrucciones propias del proyecto, define un rol nuevo. |
| `patterns.<nombre>` | Da al patrón del proyecto un nombre distinto de los integrados y de tus patrones personales. Actualiza el nombre en los scripts que lo lanzan. |

Puedes añadir roles, patrones y skills al proyecto. Una importación de roles con `--project` conserva el archivo anterior si alguna definición incumple estas reglas. Si has usado versiones anteriores, revisa si el archivo del proyecto contiene instrucciones personales antes de compartirlo. Editar las skills de un rol actualiza solo su lista y conserva los demás campos existentes.

[Consultar todas las claves y sus rangos](https://github.com/poimEngine/poimen/blob/main/docs/configuration/schema.md) · [Archivos y directorios](https://github.com/poimEngine/poimen/wiki/Archivos) · [Atajos de teclado](https://github.com/poimEngine/poimen/wiki/Atajos)
