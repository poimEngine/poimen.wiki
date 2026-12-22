# Tu primera sesión

Vas a dejar un proceso trabajando en un panel mientras usas otro. Abre una terminal en la carpeta de tu proyecto y ejecuta `poimen tui`. Poimen inicia el servicio local si hace falta.

## 1. Dejar una tarea en marcha

En la shell del primer panel escribe lo siguiente.

```sh
while true; do date; sleep 5; done
```

La hora aparece cada cinco segundos. Puedes sustituir este ejemplo por el servidor de desarrollo de tu proyecto.

## 2. Abrir una segunda shell

Pulsa `Ctrl-b`, suelta ambas teclas y pulsa `v`. En el nuevo panel ejecuta `pwd`. Ahora puedes usar esa shell mientras el reloj sigue en la primera. Pulsa `Ctrl-b o` para cambiar de panel y `Ctrl-b z` para ampliar el que tienes enfocado. Repite el zoom para recuperar la vista anterior.

## 3. Salir y volver

Pulsa `Ctrl-b d`. En la terminal desde la que abriste Poimen, ejecuta estas órdenes.

```bash
poimen list
poimen tui
```

Vuelve al panel del reloj y pulsa `Ctrl-c` para detener el bucle. La shell sigue disponible. Si estás en modo `NAV`, pulsa primero Enter sobre el panel.

**Ya puedes** · [organizar un proyecto](https://github.com/poimEngine/poimen/wiki/Espacios-y-paneles) · [abrir un agente](https://github.com/poimEngine/poimen/wiki/Agentes) · [conectarte por CLI](https://github.com/poimEngine/poimen/wiki/Sesiones)
