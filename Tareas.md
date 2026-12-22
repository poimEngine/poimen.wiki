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

El primer número es la memoria estimada del trabajo y el segundo es el presupuesto, ambos en MiB. `compiled` identifica la política del cliente y `active` la del daemon.

`probe.decision` informa de una simulación sobre una máquina vacía. `allow` indica que la política admitiría el trabajo, `queue` que lo aplazaría y `deny` que lo rechazaría. Esta consulta deja intactas las sesiones y la memoria disponible.

## ¿Cómo sé si estoy usando Lowmem?

Con el daemon abierto, ejecuta `poimen policy` y compara los campos `compiled` y `active`.

| `compiled` | `active` | Qué estás usando |
| --- | --- | --- |
| `community` | `community` | El cliente y el daemon utilizan la política comunitaria. |
| `poimen-lowmem` | `poimen-lowmem` | El ejecutable incluye Lowmem y el daemon lo tiene activo. |
| `poimen-lowmem` | `community` | El cliente está conectado a un daemon con otra política. Comprueba `command -v poimen` y el [directorio de ejecución](https://github.com/poimEngine/poimen/wiki/Archivos). |

La distribución con Lowmem utiliza el mismo comando `poimen`. Lowmem va dentro del ejecutable. Puedes usarlo sin instalar otro programa ni arrancar un servicio adicional. Una decisión en `probe` solo describe la consulta simulada. Por sí sola no reserva memoria para futuras sesiones.

[Inspeccionar una sesión](https://github.com/poimEngine/poimen/wiki/Sesiones) · [Consultar otra máquina](https://github.com/poimEngine/poimen/wiki/Equipos-remotos)
