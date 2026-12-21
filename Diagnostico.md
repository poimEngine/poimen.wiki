# Diagnóstico

Antes de repetir un comando, identifica el proceso en ejecución y el directorio que usa el cliente.

```bash
poimen version
poimen config path
poimen config check
poimen list
```

## La sesión no aparece

1. Comprueba si `POIMEN_RUNTIME_DIR` o la opción `--runtime-dir` apuntan a otra instancia. En Linux el valor habitual es `$XDG_RUNTIME_DIR/poimen`.
2. Ejecuta `poimen tui` para iniciar el daemon si falta. Si usas solo la CLI, ejecuta `poimen daemon` en una terminal separada.
3. Consulta `poimen list` y `poimen inspect s1` con el ID real. Compara `child_pid` con el proceso que esperabas recuperar.

Tras una caída del daemon, los holders supervivientes pueden volver a asociarse. Si se perdió el holder o se reinició el sistema, no se puede prometer la continuidad del PTY. No borres el directorio de ejecución para solucionar un problema de conexión. Puede contener sockets activos, metadatos y el buzón local.

## El teclado no responde como esperaba

Comprueba si estás en `PTY`, `NAV` o ante un bloqueo `RO`. Usa `Ctrl-\` para salir del programa hacia la navegación. Pulsa Enter sobre un panel para volver. Si has cambiado los atajos, consulta `poimen config show`. En una terminal conectada mediante `attach`, usa `Ctrl-]` para desconectarte.

## Un ajuste no tiene efecto

Revisa la ruta con `poimen config path`. Un mismo valor puede aparecer en TOML y Lua. Corrige primero los errores de `poimen config check` y luego ejecuta `:reload`. El directorio y los archivos de Poimen deben pertenecer al usuario. Mantén el directorio privado y evita archivos que puedan modificar otros usuarios.

## Un agente no recibe un mensaje

Ejecuta `poimen agent whoami` dentro de su panel. Comprueba que comparte espacio con el emisor y que el destinatario coincide con el nombre o ID seleccionado. Consulta `poimen agent inbox --current --unread` y `poimen agent waits --workspace w1`. Si ya confirmaste la lectura, consulta el buzón sin `--unread`.

## La conexión remota falla

`poimen machine list` muestra una prueba de puerto. Revisa por separado la red privada, la huella y la autenticación SSH, y la presencia del ejecutable remoto. Si ha cambiado la huella, verifica la identidad antes de continuar.

## Preparar un informe

Para aislar un fallo de permisos, comprobar la recuperación tras una caída y medir la latencia en las ramas de prueba, sigue la guía [Validar M0](https://github.com/poimEngine/poimen/wiki/Validar-M0).

Incluye el sistema operativo, la revisión de Git, el tamaño de terminal, el modo ASCII si lo usaste y los pasos mínimos para reproducir el problema. Oculta secretos, rutas personales y contenido de sesiones. Evita adjuntar el buzón, configuraciones completas o credenciales.

[Crear una issue](https://github.com/poimEngine/poimen/issues/new) · [Volver al inicio](https://github.com/poimEngine/poimen/wiki/Home)
