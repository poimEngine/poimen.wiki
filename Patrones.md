# Lanzar un equipo

Un patrón reúne varios roles y describe la tarea de cada uno. Úsalo cuando te interese separar la implementación, la revisión y las comprobaciones en paneles distintos.

## Elegir un patrón

```bash
poimen pattern list
poimen pattern show feature-flow
```

Los patrones integrados son `feature-flow`, `bugfix-fast` y `audit-hardening`. En la TUI abre `:patterns` para consultar los roles participantes.

## Lanzar el trabajo

Comprueba primero los proveedores de cada rol. Una sola orden puede abrir varias sesiones, crear árboles de trabajo y consumir cuota en más de un proveedor.

```bash
poimen pattern run bugfix-fast "Investiga por qué falla el lector de configuración"
poimen agent list
```

Poimen reúne a los participantes y anuncia el equipo en el buzón. Revisa las entregas y usa las esperas para coordinar los pasos que dependan de otro resultado. Que los paneles estén abiertos solo indica que el equipo ha arrancado.

## Si el equipo se queda a medias

Al fallar un paso, Poimen detiene el patrón y conserva los agentes iniciados. En la TUI, `stopped at coder (1 started)` indica que falló `coder` y que el primer agente sigue disponible. Comprueba los nombres con `poimen agent list` y revisa el motivo del error. Si ya hay trabajo en marcha, puedes iniciar por separado los roles que faltan con `poimen spawn`.

## Definir tu propio patrón

Añade este bloque al archivo `config.toml` de usuario. Usa un nombre que no exista en tu catálogo.

```toml
[patterns.revision-local]
description = "Revisar un cambio antes de publicarlo"
steps = [
  { role = "reviewer", task_hint = "Señalar errores de comportamiento" },
  { role = "tester", task_hint = "Reproducir los errores encontrados" },
]
```

Ejecuta `poimen config check` y consulta `poimen pattern show revision-local` antes de lanzarlo.

[Coordinar una entrega](https://github.com/poimEngine/poimen/wiki/Mensajes) · [Editar la configuración](https://github.com/poimEngine/poimen/wiki/Configuracion)
