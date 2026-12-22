# Iniciar un agente

Un agente es un programa que trabaja en su propio panel. Poimen lo inicia, identifica la sesión y te permite volver a ella. Para usar un modelo, instala primero la CLI de su proveedor e inicia sesión en ella.

## Elegir un proveedor y un rol

Desde la carpeta del proyecto consulta los proveedores detectados y las instrucciones del rol que quieras usar.

```bash
poimen vendor list
poimen role list
poimen role show reviewer
```

El campo `available` indica que Poimen encuentra el programa. Comprueba también que tu cuenta funciona en ese proveedor. El rol puede indicar alternativas, permisos y si utiliza un árbol de trabajo Git propio.

## Pedir una revisión

Con Poimen abierto, pulsa `Ctrl-b :` y escribe `spawn reviewer Revisa los cambios locales y resume los riesgos`. También puedes iniciar el agente desde una shell conectada al mismo daemon.

```bash
poimen spawn reviewer "Revisa los cambios locales y resume los riesgos"
```

Elige una de las dos formas para evitar lanzar el encargo dos veces. El proveedor puede consumir cuota. Revisa las instrucciones del proyecto y las acciones que autorices.

## Seguir el trabajo

Puedes [poner una etiqueta al panel](https://github.com/poimEngine/poimen/wiki/Espacios-y-paneles) para reconocer la tarea. Agents y el explorador mostrarán esa etiqueta. Para enviar mensajes usa siempre el nombre que figura en `poimen agent list`.

El panel **Agents** agrupa las sesiones que necesitan atención. Pulsa `Ctrl-b !` para saltar a la siguiente o usa `poimen agent list` desde otra terminal. Si el agente pide autorización, revisa su panel antes de responder.

[Elegir un rol](https://github.com/poimEngine/poimen/wiki/Roles) · [Personalizar instrucciones](https://github.com/poimEngine/poimen/wiki/Skills) · [Pedir trabajo a otro agente](https://github.com/poimEngine/poimen/wiki/Mensajes)
