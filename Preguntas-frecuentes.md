# Preguntas frecuentes

## ¿Puedo usar Poimen sin una cuenta de IA?

Sí. Abre `poimen tui` y usa las shells, los paneles y la vista de Git. También puedes [enviar mensajes entre dos shells](https://github.com/poimEngine/poimen/wiki/Mensajes). Para iniciar un agente con un modelo necesitas configurar el programa de su proveedor.

## ¿Por qué mi flujo sigue esperando si ya veo el resultado en la terminal?

El agente debe entregar el resultado con `poimen pattern submit` y terminar su proceso. El revisor del [flujo de ejemplo](https://github.com/poimEngine/poimen/wiki/Patrones) espera tanto el código como las pruebas. Comprueba `poimen pattern status w1 "$RUN"` desde una terminal externa usando tu espacio y el `uid` del recibo.

## ¿Cómo salgo sin cerrar mi trabajo?

En la interfaz pulsa `Ctrl-b d`. En una conexión con `poimen attach` pulsa `Ctrl-]`. Vuelve con `poimen tui` o con `poimen attach` seguido del ID de sesión. El comando `exit` puede terminar la shell.

## ¿Por qué la CLI no encuentra mis sesiones?

Comprueba que usas la misma cuenta y el mismo [directorio de ejecución](https://github.com/poimEngine/poimen/wiki/Archivos). Si falta el servicio, abre `poimen tui`. En otra terminal consulta `poimen list` y `poimen inspect s1` con tu ID real. Tras una caída del servicio, la recuperación depende de que sigan vivos el proceso de la sesión y su terminal.

## ¿Cómo sé si terminó de arrancar el daemon?

El mensaje `poimen daemon starting` indica que empezó el arranque. En otra terminal del mismo usuario y con la misma ruta, ejecuta `poimen list`. Una respuesta correcta confirma que el servicio está disponible, incluso si todavía no hay sesiones.

Si el arranque termina con un error, revisa la ruta y los permisos indicados antes de reintentar. Conserva los archivos de estado y los bloqueos. Si aparece `startup cleanup incomplete`, comprueba los procesos de la sesión antes de repetir el trabajo.

## ¿Qué hago si perdí la respuesta de `start`?

Busca la sesión con `poimen list`. Si usaste `--request-id`, repite el comando original con la misma clave. Si se perdió el holder y aparece `failed`, comprueba los resultados que dejó el programa antes de ejecutarlo otra vez. Consulta [cómo recuperar una sesión](https://github.com/poimEngine/poimen/wiki/Sesiones).

## ¿Por qué un comando tarda en responder al recuperar una sesión?

Si Poimen está identificando el proceso del panel, una consulta desde dentro puede esperar hasta cinco segundos. Desde una terminal externa, usa `poimen list` y `poimen inspect s1` con el ID de tu sesión. Si ves `starting`, espera a que pase a `running` antes de repetir la consulta. Evita abrir otra copia del mismo trabajo.

## ¿Debo volver a abrir las sesiones después de actualizar?

Cada terminal conserva el proceso que la inició, incluso al reiniciar el daemon. Para que las sesiones ya abiertas utilicen los controles de la versión nueva, guarda el trabajo, termina esas sesiones y vuelve a abrirlas con el ejecutable actualizado.

## ¿Por qué no puedo escribir en un panel?

Mira el indicador de modo. En `NAV` selecciona el panel y pulsa Enter. Si ves `[RO]`, el panel tiene bloqueada la entrada. Usa `Ctrl-b l` cuando quieras intervenir. Si aparece `PTY`, las teclas van al programa. Pulsa `Ctrl-\` para volver a la navegación.

## ¿Qué significa `revocation pending`?

Si integras un cliente del protocolo local, ese aviso indica que Poimen todavía no ha confirmado la retirada de un permiso. Conserva el ID de sesión y el `grant_id`. El daemon vuelve a intentarlo mientras la sesión sigue activa.

Desde el cliente propietario puedes repetir `revoke_access` con ambos identificadores. Espera `access_revoked` o comprueba que `list_access` indique `revoked: true`. Un alta pendiente puede faltar en la lista. Evita repetir `grant_access` porque crearías otro permiso.

## ¿Por qué mi cambio de configuración no aparece?

Desde la carpeta del proyecto ejecuta `poimen config path`, `poimen config check` y `poimen config show`. Una clave en `init.lua` puede sustituir el valor de `config.toml`. Corrige el archivo y recarga con `Ctrl-b r`. Consulta [el orden en que se cargan los ajustes](https://github.com/poimEngine/poimen/wiki/Configuracion).

## ¿Por qué un agente no recibe un mensaje?

Ejecuta `poimen agent whoami` dentro del panel destinatario. Comprueba con `poimen agent list` que ambos participantes están en el mismo espacio y que el nombre coincide. Usa `poimen agent inbox --current` para ver también los mensajes ya leídos. Revisa las esperas por separado con `poimen agent waits --workspace w1`, sustituyendo `w1` por tu espacio.

## ¿Qué hago si pierdo la conexión remota?

Comprueba la red privada y SSH. Si la huella del servidor ha cambiado, verifica su identidad antes de entrar. Al reconectar, consulta las sesiones en el equipo remoto antes de repetir una orden. El trabajo puede haber continuado mientras estabas desconectado.

## ¿Qué hago si aparece `history_error`?

1. Mantén abierta la sesión y guarda el trabajo del programa. Anota el error de `poimen inspect s1` usando el ID de tu sesión.
2. Comprueba el espacio disponible y los permisos del [directorio de historial](https://github.com/poimEngine/poimen/wiki/Archivos). Si falló el guardado, Poimen conserva las líneas originales en memoria. Una operación pendiente puede aplazar nuevas aperturas.
3. Si al cambiar el ancho siguen apareciendo las columnas anteriores, conserva el directorio y el archivo originales. Poimen comprueba el contenido y la identidad del archivo. Sustituirlo por otro del mismo nombre impide la verificación.
4. Una vez resuelto el problema, vuelve al panel o ejecuta `poimen attach s1`. Comprueba con `poimen inspect s1` que `history_saved_lines` y `history_disk_bytes` vuelvan a cero. Si la copia está dañada, puedes seguir trabajando con la pantalla actual. Evita borrar la copia o enviar su contenido en un informe público.

## ¿Cómo comunico un problema?

Anota la versión con `poimen version`, el sistema operativo, lo que intentabas hacer, los pasos para reproducirlo y lo que apareció en pantalla. Elimina las rutas privadas, los mensajes, las credenciales y los datos del proyecto antes de [enviar un informe](https://github.com/poimEngine/poimen/issues/new).
