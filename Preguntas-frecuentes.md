# Preguntas frecuentes y resolución de problemas

## Uso general y sesiones

### ¿Puedo usar Poimen sin una cuenta de IA?
Sí. Puedes usar `poimen tui` para tus shells, splits, pestañas, vista de Git, Pull Requests (`poimen pr`), `poimen validate`, red entre máquinas (`poimen mesh`) y mensajería entre shells. Además, el proveedor `simulator` integrado te permite probar roles, skills, coordinación y flujos DAG sin cuenta externa ni conexión a internet.

### ¿Cómo salgo de la TUI sin cerrar mis procesos?
Pulsa **`Ctrl-b d`** (o `q` en modo `NAV`). En `poimen attach` o `poimen mesh terminal`, pulsa **`Ctrl-]`**. En el modal `:remote` de la TUI, pulsa **`Ctrl-\`**. Escribir `exit` dentro de una shell sí termina esa shell.

### ¿Por qué no puedo escribir en un panel?
Comprueba dos indicadores en la barra superior:
1. Si pone **`NAV`**, estás en navegación: selecciona el panel y pulsa `Enter` para volver a `PTY`.
2. Si pone **`[RO]`**, el panel tiene el candado de observación activado (por defecto en roles de solo lectura como `reviewer` o `auditor`): pulsa **`Ctrl-b l`** para pasar a `[RW]`.

### ¿Por qué `poimen list` no ve mis sesiones o tarda en responder?
- Comprueba que usas la misma cuenta del sistema y el mismo `--runtime-dir` / `XDG_RUNTIME_DIR`.
- Si arrancas `poimen daemon`, usa un `poimen list` exitoso para confirmar que terminó de inicializarse.
- Desde **dentro de un panel**, `poimen list` solo muestra las sesiones de ese espacio y puede esperar hasta 5 s durante el arranque o recuperación del proceso. Desde una terminal externa ves todos los espacios.

### ¿Qué hago si perdí la respuesta de `poimen start`?
Consulta `poimen list` y `poimen inspect`. Si usaste `--request-id`, repite exactamente el mismo comando con la misma clave para recuperar la sesión existente sin duplicarla. Si ves `starting` o `AmbiguousRecovery`, espera a que se confirme antes de abrir otra sesión.

### ¿Debo reiniciar mis sesiones tras actualizar Poimen?
Los `holder` existentes siguen vivos al reiniciar el daemon, pero conservan el binario anterior. Para aprovechar controles nuevos del `holder` o cambios de autenticación, guarda tu trabajo, cierra esas sesiones y ábrelas con la versión actualizada.

---

## Agentes, conversaciones ACP y flujos

### ¿Cuándo usar `:chat` (`poimen thread`) frente a `:spawn` (`poimen spawn`)?
- Usa **`:chat` / `poimen thread`** cuando tu proveedor hable **ACP** (`acp_mode` en `config.toml`) y quieras una interfaz de chat estructurada con cola de mensajes, correcciones en vivo (`Ctrl-T`), tarjetas de permiso explícitas y formularios.
- Usa **`:spawn` / `poimen spawn`** para CLIs interactivas de terminal (`claude`, `codex`, `agy`, `simulator`), worktrees Git aislados por agente, buzón/MCP y flujos multi-rol.

### ¿Por qué `poimen thread send` responde `mode_unavailable` o `mode_unclassified`?
- **`mode_unavailable`:** el modo de permiso efectivo (el más bajo entre `[threads].permission_ceiling`, el rol y el modo elegido) no está definido en `acp_modes` de ese proveedor. Poimen no elige otro modo por su cuenta.
- **`mode_unclassified`:** fijaste un techo de permisos, pero el `acp_mode` predeterminado del proveedor no figura dentro de su tabla `acp_modes`. Añádelo y ejecuta `poimen config check`.

### ¿Por qué un agente no recibe un mensaje del buzón?
1. Ejecuta `poimen agent whoami` dentro del panel destinatario y verifica su nombre y espacio.
2. Confirma con `poimen agent list` que ambos agentes están en el mismo espacio y que el nombre coincide exactamente (sin confundirlo con la etiqueta manual del panel).
3. Recuerda que los mensajes del buzón no se escriben en el PTY: el destinatario debe consultar `poimen agent inbox --current` (sin `--unread` para ver también los leídos).

### ¿Por qué mi flujo (`pattern start` / `work`) sigue en espera si veo la salida en pantalla?
En un flujo gestionado, el texto en pantalla no cuenta como entrega: el agente debe enviar su resultado exacto con `poimen pattern submit` y **terminar su proceso**. Además, un nodo dependiente espera a que completen todas sus entradas. Comprueba `poimen work show w1 "$RUN"` o `poimen pattern status w1 "$RUN"`.

### ¿Por qué `poimen pr create` o `poimen plugin enable` se rechazan desde la TUI?
Los paneles de la TUI (donde corren shells y agentes) no tienen privilegios de operador externo para acciones de alto impacto (`pr show/create/link`, `plugin enable/disable`, `mesh grant/terminals/ssh`, `thread`). Ejecuta `poimen pr` y `poimen plugin` en una terminal externa, o usa `:plugins` / `:hosts` / `:chat` directamente en la interfaz de la TUI.

---

## Red entre equipos (`poimen mesh`)

### `poimen mesh join` agota el tiempo o `mesh fleet` no muestra al otro equipo
1. Ejecuta **`poimen mesh doctor`** en ambos equipos: indica paso a paso si falta `poimen-net`, `[mesh] enabled = true`, el daemon o el relay.
2. Si los equipos están en redes distintas detrás de NAT, asegúrate de configurar un [relay propio](https://github.com/poimEngine/poimen/wiki/Red-y-mesh#montar-tu-propio-relay-iroh-relay) en ambos equipos (`poimen mesh enable --relay https://...`) y reiniciar el daemon.
3. Si usaste `poimen mesh pair`, recuerda aprobar la petición en la autoridad (`poimen mesh approve <CÓDIGO>` o en `:hosts`).

### `poimen mesh terminal` dice que no tengo acceso o `only lets you watch`
Pertenecer a la red no da acceso automático a terminales ni a SSH. En el equipo remoto, el operador debe conceder permiso para ese workspace:
```bash
poimen mesh terminals <tu-id> w1 observe   # o `write` para escribir
poimen mesh ssh <tu-id> on                 # para túnel SSH (requiere [mesh] ssh_port)
```
Por seguridad, una sesión inexistente y una sin permiso devuelven el mismo error.

---

## Configuración, plugins y recuperación

### ¿Por qué mi cambio en `config.toml` no se aplica?
Ejecuta `poimen config path`, `poimen config check` y `poimen config explain <clave>`. Una clave en `~/.config/poimen/init.lua` tiene prioridad sobre `config.toml`, y algunos ajustes (como `[threads].quota_mib` o `[mesh]`) requieren reiniciar el daemon en lugar de `Ctrl-b r`.

### El daemon no arranca tras activar un plugin o editar `init.lua`
Arranca en modo seguro (conservando tus sesiones activas) y desactiva el plugin problemático desde otra terminal:
```bash
poimen --safe-mode daemon
poimen plugin disable <id>
```

### ¿Qué hago si aparece `history_error` en `poimen inspect`?
1. Mantén abierta la sesión y guarda el trabajo del programa. Anota el detalle de `poimen inspect s1`.
2. Revisa espacio en disco y permisos del directorio `~/.local/state/poimen/history` (`0700`) y del archivo `s1.spill` (`0600`, propiedad de tu usuario, sin enlaces adicionales). No reemplaces el archivo manualmente: Poimen verifica su identidad y contenido.
3. Una vez corregido, vuelve al panel o ejecuta `poimen attach s1` y confirma que `history_saved_lines` y `history_disk_bytes` vuelven a `0`.

### ¿Qué significa `revocation pending` en el protocolo local?
Indica que el daemon registró la retirada de un permiso de acceso al `holder` y aún espera confirmación. Conserva el ID de sesión y el `grant_id`; el daemon reintenta automáticamente mientras la sesión siga viva. No repitas `grant_access`.

## Cómo informar de un problema

Incluye `poimen --version`, sistema operativo/arquitectura, pasos exactos para reproducirlo y la salida observada. **Elimina antes** rutas privadas, mensajes, credenciales (`*.auth`, `mesh.key`) y datos del proyecto antes de abrir un issue en [poimEngine/poimen/issues](https://github.com/poimEngine/poimen/issues/new).
