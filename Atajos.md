# Atajos de teclado

Para usar `Ctrl-b v`, pulsa Ctrl y b a la vez, suéltalos y pulsa v. Una letra mayúscula como `W` requiere Mayús. Estos son los valores predeterminados.

## Escribir y navegar

| Indicador | Qué recibe las teclas | Cómo cambiar |
| --- | --- | --- |
| `PTY` | El programa del panel | `Ctrl-\` pasa a navegación. |
| `NAV` | La interfaz de Poimen | Enter sobre un panel vuelve al programa. |
| `PREFIX` | Poimen espera una acción | Pulsa la tecla de la acción o repite el prefijo para enviarlo al programa. |

## Moverse por el proyecto

| Teclas | Acción |
| --- | --- |
| `Ctrl-b v` / `Ctrl-b s` | Dividir en columnas / filas. |
| `Ctrl-b o` / `Ctrl-b z` | Pasar al siguiente panel / alternar el zoom. |
| `Ctrl-b W` / `Ctrl-b t` | Crear un espacio / una pestaña. |
| `Ctrl-b [` / `Ctrl-b ]` | Pestaña anterior / siguiente. |
| `Ctrl-b 1` a `Ctrl-b 9` | Elegir pestaña por posición. |
| `Ctrl-b e` / `Ctrl-b b` | Enfocar el explorador / mostrarlo u ocultarlo. |
| `Ctrl-b n` / `Ctrl-b !` | Nueva sesión / siguiente agente que necesita atención. |
| `Ctrl-b l` | Alternar el bloqueo de entrada al panel. |
| `Ctrl-b :` / `Ctrl-b r` | Abrir la paleta / recargar la configuración. |
| `Ctrl-b d` | Desconectar la interfaz y dejar los procesos vivos. |
| `Ctrl-b x` | Solicitar la parada de la sesión activa. Guarda tu trabajo antes. |

En el explorador usa `j` y `k` para recorrer, `h` y `l` para plegar y desplegar, y `/` para filtrar. Si usaste `poimen attach`, la combinación para desconectarte es `Ctrl-]`.

## Trabajar con el explorador y las listas

- En `NAV`, `F2` o `Espacio r r` abre el nombre de la fila seleccionada. Usa `Ctrl-u` para vaciarlo, Enter para guardar o Esc para cancelar.
- En una pestaña vacía, Enter o un clic abre la primera terminal. En un panel ya abierto, Enter pasa el teclado a ese panel.
- Usa las flechas, `j` y `k` o la rueda para recorrer una lista larga. El indicador `17/24` significa que estás en la fila 17 de 24.
- Mientras una vista está abierta sobre la terminal, los botones del fondo quedan inactivos. Usa Esc o `q` para cerrarla. La rueda sobre Agents desplaza su lista sin cambiar de sesión.

## Abrir una vista

En `NAV` pulsa la letra de la tabla o `:` para abrir la paleta. En `PTY` usa `Ctrl-b :`. Escribe la orden sin repetir los dos puntos y pulsa Enter.

| En NAV | Orden | Vista |
| --- | --- | --- |
| `T` | `:tasks` | [Procesos y memoria](https://github.com/poimEngine/poimen/wiki/Tareas) |
| `G` | `:diff` | [Revisar cambios en Git](https://github.com/poimEngine/poimen/wiki/Git) |
| `R` | `:role list` | [Roles y permisos](https://github.com/poimEngine/poimen/wiki/Roles) |
| `S` | `:skill list` | [Crear y asignar skills](https://github.com/poimEngine/poimen/wiki/Skills) |
| `P` | `:patterns` | [Lanzar un equipo](https://github.com/poimEngine/poimen/wiki/Patrones) |
| | `:work` | [Ver resultados y responder a un agente](https://github.com/poimEngine/poimen/wiki/Trabajo) |
| `M` | `:hosts` | [Acceso por SSH](https://github.com/poimEngine/poimen/wiki/Equipos-remotos) |

Para consultar la ayuda usa `:help`. [Cambiar el prefijo y los atajos](https://github.com/poimEngine/poimen/wiki/Configuracion)
