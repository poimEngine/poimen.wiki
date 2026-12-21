# Equipos y recursos

Cada equipo ejecuta sus propias sesiones. Poimen puede abrir la TUI de otra máquina mediante SSH si la ruta privada ya existe y puedes iniciar sesión en el destino.

## Registrar un equipo

Comprueba primero que el equipo remoto tenga `poimen` disponible en su `PATH`, que SSH esté configurado y que reconozcas la huella del servidor. Sustituye la dirección, la interfaz y el usuario por los tuyos. Añade el bloque al `config.toml` de **usuario**.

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

Poimen valida que la dirección corresponda a un rango privado admitido. Abre `:hosts` en la TUI, selecciona el equipo y confirma la conexión. El programa invoca SSH para abrir `poimen tui` en el otro extremo. Cuando estés en la TUI remota, sus órdenes actúan sobre la máquina remota.

| Señal | Interpretación |
| --- | --- |
| `[online]` en el equipo remoto | El puerto TCP configurado respondió a la comprobación. Aún se requiere autenticación SSH. |
| `[offline]` | La conexión de prueba no se completó dentro del plazo. Revisa ruta, puerto y servicio. |
| `wireguard_iface` | Identifica la interfaz configurada. Añadir la clave no crea el túnel. |

Esta versión no configura WireGuard, suma la RAM de los equipos ni elige automáticamente dónde ejecutar tareas. Un fallo de conexión no demuestra que haya terminado el proceso remoto. Vuelve a conectarte y consulta la sesión antes de repetir una orden.

## Ver consumo y estado

Abre `:tasks` en la TUI para ver el identificador de sesión, PID, agente o rol, ubicación, RAM, estado y bloqueo de entrada. Usa la acción de enfoque para revisar una sesión. La acción de parada afecta al proceso, así que guarda los cambios antes de usarla.

En Linux la atribución de procesos depende de las capacidades disponibles, incluidos cgroup v2 y `/proc`. Una lectura de memoria ausente debe interpretarse como dato desconocido. La vista de tareas muestra telemetría y controles, sin garantizar que se pueda reservar memoria o trasladar un proceso a otro equipo.

[Ver la implementación de presencia](https://github.com/poimEngine/poimen/blob/main/crates/config/src/machines_patterns.rs) · [Diagnóstico](https://github.com/poimEngine/poimen/wiki/Diagnostico)
