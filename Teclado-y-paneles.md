# Teclado y paneles

Un espacio de trabajo agrupa pestañas. Cada pestaña conserva una distribución de paneles. Un panel muestra una sesión de shell o de agente. Puedes manejarlo todo con teclado.

## Saber quién recibe las teclas

| Indicador | Destino de las teclas | Cómo cambiar |
| --- | --- | --- |
| `PTY` | El programa del panel enfocado recibe la escritura, Esc y `Ctrl-c`. | `Ctrl-\` pasa a navegación. |
| `NAV` | La interfaz de Poimen recibe los atajos y permite explorar el árbol. | Selecciona un panel y pulsa Enter para volver al programa. |
| `PREFIX` | Poimen espera una orden después del prefijo. | Pulsa la tecla de la acción. Repite el prefijo para enviarlo al programa. |

El prefijo predeterminado es `Ctrl-b`. La secuencia `Ctrl-b v` son dos pulsaciones sucesivas. Si necesitas enviar `Ctrl-\` al programa, la orden `:send-sigquit` envía el carácter al PTY y puede terminar el proceso activo.

## Atajos predeterminados

| Pulsación | Acción |
| --- | --- |
| `Ctrl-b v` / `Ctrl-b s` | Dividir en columnas / filas. |
| `Ctrl-b o` / `Ctrl-b z` | Cambiar al siguiente panel / alternar zoom. |
| `Ctrl-b W` / `Ctrl-b t` | Nuevo espacio / nueva pestaña. |
| `Ctrl-b [` / `Ctrl-b ]` | Pestaña anterior / siguiente. |
| `Ctrl-b 1` a `Ctrl-b 9` | Elegir pestaña por posición. |
| `Ctrl-b e` / `Ctrl-b b` | Enfocar el explorador / alternar su visibilidad. |
| `Ctrl-b n` / `Ctrl-b !` | Nueva sesión / siguiente agente que requiere atención. |
| `Ctrl-b :` / `Ctrl-b r` | Abrir la paleta / recargar la configuración. |
| `Ctrl-b d` | Desconectar la TUI y dejar vivas las sesiones. |
| `Ctrl-b x` | Solicitar la parada de la sesión activa. Guarda el trabajo antes. |

En `NAV`, usa `j` y `k` para recorrer, `h` y `l` para plegar y desplegar, y `/` para filtrar. Con el ratón habilitado puedes seleccionar paneles y pestañas. El botón de cierre detiene el trabajo de la pestaña o panel correspondiente.

## Paleta de órdenes

Desde `NAV` pulsa `:`. Desde `PTY` usa `Ctrl-b :`. Escribe la orden sin repetir los dos puntos.

| Orden | Uso |
| --- | --- |
| `:help`, `:ws new`, `:tabnew` | Consultar la ayuda o abrir un espacio o pestaña. |
| `:vs`, `:sp`, `:zoom` | Cambiar la distribución. |
| `:role list`, `:skill list`, `:patterns` | Consultar catálogos y patrones. |
| `:hosts`, `:tasks` | Ver máquinas configuradas y procesos de la sesión. |
| `:diff` | Revisar cambios de Git agrupados por árbol de trabajo. |
| `:ro`, `:intervene` | Alternar el bloqueo local de entrada o intervenir. Un panel en lectura no aísla los archivos del proceso. |
| `:reload`, `:q`, `:stop` | Recargar, desconectar la interfaz o detener la sesión actual. |

[Personalizar atajos](https://github.com/poimEngine/poimen/wiki/Configuracion) · [Controlar la misma sesión por CLI](https://github.com/poimEngine/poimen/wiki/CLI-y-sesiones)
