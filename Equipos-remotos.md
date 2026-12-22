# Abrir Poimen en otra máquina

Cada ordenador funciona de manera independiente. Puedes trabajar en tu portátil sin conexión y, cuando tengas acceso a la red privada, abrir desde él la terminal de otra máquina. Los procesos y el buzón siguen en el equipo donde los iniciaste.

## Preparar el acceso

Instala Poimen en ambos equipos. Configura primero una red privada, por ejemplo con WireGuard. Comprueba que puedes iniciar sesión por SSH y verifica la huella del servidor. En el equipo remoto, comprueba que `poimen version` funciona.

## Guardar un destino

En el `config.toml` de **usuario del equipo de origen**, añade un bloque con un nombre que reconozcas. Sustituye la IP privada, el usuario, el puerto y la interfaz por los tuyos. Si el ejecutable está fuera del `PATH` remoto, añade `remote_poimen_bin = "/opt/bin/poimen"` con la ruta real.

```toml
[machines.taller]
address = "10.8.0.2"
user = "dev"
port = 22
role = "spoke"
wireguard_iface = "wg0"
```

```bash
poimen config check
poimen machine list
```

## Entrar y volver

Recarga la configuración con `Ctrl-b r`. Abre `:hosts`, selecciona `taller` y confirma la conexión. Poimen usa SSH para abrir la TUI remota. Allí puedes usar `:tasks` para consultar los procesos del equipo y `Ctrl-b d` para salir dejando las sesiones abiertas.

| Indicador | Qué comprobar |
| --- | --- |
| `[online]` | El puerto respondió. SSH todavía debe verificar tu acceso. |
| `[offline]` | Comprueba la ruta privada, el puerto y el servicio SSH. |

La clave `wireguard_iface` identifica la interfaz existente. El túnel se establece fuera de Poimen. Tú eliges en qué máquina iniciar el trabajo. La memoria disponible y la ejecución de tareas se gestionan por separado en cada equipo.

[Ver el consumo en un equipo](https://github.com/poimEngine/poimen/wiki/Tareas) · [Recuperar la conexión](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes)
