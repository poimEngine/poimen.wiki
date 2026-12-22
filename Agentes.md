# Iniciar un agente

Un agente es un programa que trabaja en su propio panel. Poimen lo inicia, identifica la sesión y te permite volver a ella. Para usar un modelo, instala primero la CLI de su proveedor e inicia sesión en ella.

## Abrir dos agentes sin cuenta de IA

Abre `poimen tui` y, desde una segunda terminal de la misma cuenta, ejecuta estas órdenes en la carpeta del proyecto. Usa nombres libres.

```bash
poimen spawn tester --name pruebas --vendor simulator --no-worktree "Revisar el alcance"
poimen spawn coder --name desarrollo --vendor simulator --no-worktree "Preparar el cambio"
poimen agent list
```

El simulador viene en el binario de Poimen. En el panel de `desarrollo` verás su objetivo, el compañero `pruebas` y por qué recibió cada skill. Escribe `whoami` dentro de ese panel para actualizar la lista de compañeros y `exit` para salir. El simulador muestra la tarea sin ejecutarla.

## Elegir un proveedor y un rol

Desde la carpeta del proyecto consulta los proveedores detectados y las instrucciones del rol que quieras usar.

```bash
poimen vendor list
poimen role list
poimen role show reviewer
```

El campo `available` indica que el programa está disponible. `capabilities` muestra las funciones que Poimen ha conectado. Comprueba también que tu cuenta funciona en ese proveedor. El rol puede indicar alternativas, permisos y si utiliza un árbol de trabajo Git propio.

## Pedir una revisión

Con Poimen abierto, pulsa `Ctrl-b :` y escribe `spawn reviewer Revisa los cambios locales y resume los riesgos`. También puedes iniciar el agente desde una shell conectada al mismo daemon.

```bash
poimen spawn reviewer "Revisa los cambios locales y resume los riesgos"
```

Elige una de las dos formas para evitar lanzar el encargo dos veces. El proveedor puede consumir cuota. Revisa las instrucciones del proyecto y las acciones que autorices.

## Consultar las instrucciones

`poimen spawn` devuelve `delivery` con el rol, el adaptador y las skills. Un programa lanzado en ese panel puede ejecutar `poimen agent whoami` para ver su identidad, las instrucciones asignadas y los compañeros del espacio. El contenido privado está en `$POIMEN_SKILLS_DIR`. Evita poner secretos en los encargos.

El simulador y la CLI `claude` admiten la entrega de instrucciones por archivo. Para usar Claude necesitas una versión con `--append-system-prompt-file`. El programa recibe una guía y, al asignarle una tarea, la indicación de leer `TASK.json`. Comprueba en el panel cómo responde. Los demás programas tienen acceso a los archivos y pueden recibir la tarea por pegado. Una shell de reserva o un comando explícito se abre sin pegado automático.

Cuando Poimen pega una instrucción en una terminal, conserva el texto, los saltos de línea y las tabulaciones. Elimina los demás caracteres de control. Si copiaste texto con colores desde otra terminal, revisa la instrucción antes de enviarla.

## Coordinar a otros agentes

Desde el panel de un agente, `poimen agent coord identity` indica si puede solicitar hijos. Consulta [Delegar con la CLI y MCP](https://github.com/poimEngine/poimen/wiki/Coordinacion) para asignar una tarea y recibir una respuesta por clave. Con `poimen agent coord expect` puedes pedir una [entrega verificada](https://github.com/poimEngine/poimen/wiki/Coordinacion#verificar-un-resultado).

## Seguir el trabajo

Para un flujo gestionado, abre `:work` y selecciona la pregunta con `j` o `k`. Pulsa `a` para escribir la respuesta. Puedes [continuar por CLI o volver a entrar en la TUI](https://github.com/poimEngine/poimen/wiki/Trabajo) desde otra sesión del mismo equipo.

Puedes [poner una etiqueta al panel](https://github.com/poimEngine/poimen/wiki/Espacios-y-paneles) para reconocer la tarea. Agents y el explorador mostrarán esa etiqueta. Para enviar mensajes usa siempre el nombre que figura en `poimen agent list`.

El panel **Agents** agrupa las sesiones que necesitan atención. Pulsa `Ctrl-b !` para saltar a la siguiente o usa `poimen agent list` desde otra terminal. Si el agente pide autorización, revisa su panel antes de responder.

[Elegir un rol](https://github.com/poimEngine/poimen/wiki/Roles) · [Personalizar instrucciones](https://github.com/poimEngine/poimen/wiki/Skills) · [Pedir trabajo a otro agente](https://github.com/poimEngine/poimen/wiki/Mensajes)
