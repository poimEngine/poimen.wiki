# Procesos y memoria

Si el equipo va lento, abre la vista **Tasks**. Pulsa `Ctrl-b :`, escribe `tasks` y confirma con Enter. Desde `NAV` también puedes pulsar `T`.

## Encontrar el proceso

Localiza la sesión por su ID, el rol del agente o la pestaña. La lista muestra el PID, la RAM atribuida, el estado y el bloqueo de entrada. En Linux la información depende de `/proc` y de las capacidades de cgroup disponibles. Una cifra ausente significa que la medición no está disponible.

- Usa las flechas y Enter para enfocar una sesión.
- Pulsa `r` para actualizar la lista.
- Guarda el trabajo antes de usar `Stop` o `x`. Estas acciones terminan la sesión seleccionada.

## Consultar la política de memoria

Desde otra terminal conectada al mismo daemon puedes consultar qué política usa y cómo evaluaría una tarea.

```bash
poimen policy 64 1024
```

El primer número es la memoria estimada del trabajo y el segundo es el presupuesto, ambos en MiB. `compiled` identifica la política del cliente y `active` la del daemon. La compilación comunitaria muestra `community`.

`probe.decision` informa de una simulación sobre una máquina vacía. `allow` indica que la política admitiría el trabajo, `queue` que lo aplazaría y `deny` que lo rechazaría. Esta consulta deja intactas las sesiones y la memoria disponible.

[Inspeccionar una sesión](https://github.com/poimEngine/poimen/wiki/Sesiones) · [Consultar otra máquina](https://github.com/poimEngine/poimen/wiki/Equipos-remotos)
