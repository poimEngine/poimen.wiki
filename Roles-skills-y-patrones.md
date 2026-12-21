# Roles, skills y patrones

Un **proveedor** es el programa externo que ejecuta al agente. Un **rol** elige proveedor, modelo, instrucciones y límites. Una **skill** es una guía en un archivo `SKILL.md`. Un **patrón** reúne varios roles para una tarea.

## Explorar sin lanzar procesos externos

```bash
poimen vendor list
poimen role list
poimen role show coder
poimen skill list
poimen skill explain poimen-comms
poimen pattern list
poimen pattern show feature-flow
```

La revisión de referencia trae ocho roles, diecisiete skills y tres patrones. Comprueba `available` en el inventario de proveedores y revisa la autenticación del programa elegido antes de un lanzamiento.

| Función | Roles integrados |
| --- | --- |
| Coordinar y diseñar | `brain`, `architect` |
| Investigar y documentar | `researcher`, `docs` |
| Implementar y probar | `coder`, `tester` |
| Revisar y auditar | `reviewer`, `auditor` |

## Crear una configuración propia

Estas órdenes escriben en la configuración de tu usuario. Elige un nombre libre. El ejemplo utiliza el proveedor `codex` y adjunta una skill integrada y otra local.

```bash
poimen role create verificador --vendor codex --permission-ceiling ask --skill write-tests
poimen skill create chequeo-local --description "Revisa las pruebas antes de entregar" --role verificador
poimen skill explain chequeo-local
poimen role show verificador
poimen config check
```

Abre el archivo que indica `path` y completa las instrucciones de la skill. El campo `winning_tier` identifica la definición efectiva. Para un mismo nombre, el proyecto tiene prioridad sobre el usuario y el usuario sobre las definiciones integradas. Revisa las instrucciones de proyecto antes de entregarlas a un agente.

En la TUI usa `:role list`, `:skill list` y `:patterns`. Para inspeccionar qué datos recibe un proceso iniciado por rol, consulta su directorio `POIMEN_SKILLS_DIR` y el índice `INDEX.md`. La skill `poimen-comms` explica el protocolo de colaboración.

## Lanzar un agente o un patrón

Hazlo en un proyecto de prueba y revisa el proveedor, sus alternativas y la política de trabajo del rol. El programa externo puede consumir cuota, realizar cambios o crear un árbol de trabajo Git.

```bash
poimen spawn verificador "Revisa los casos límite de las pruebas"
```

Para trabajar con varios roles, inspecciona el patrón antes de ejecutarlo.

```bash
poimen pattern show bugfix-fast
poimen pattern run bugfix-fast "Investiga por qué falla el parser"
```

Los patrones integrados son `feature-flow`, `bugfix-fast` y `audit-hardening`. El lanzamiento reúne agentes y difunde quién participa. Comprueba el progreso y los resultados en el [buzón](https://github.com/poimEngine/poimen/wiki/Agentes-y-mensajes). La creación del equipo por sí sola no certifica que se hayan ejecutado todos los pasos en orden.

## Definir otro patrón

Añade esta tabla en tu `config.toml` de usuario si el nombre está libre.

```toml
[patterns.revision-local]
description = "Revisar permisos y comprobar las pruebas"
steps = [
  { role = "auditor", task_hint = "Revisar los permisos efectivos" },
  { role = "tester", task_hint = "Reproducir el fallo y documentarlo" },
]
```

Ejecuta `poimen config check` y `poimen pattern show revision-local`. Definir o consultar el patrón conserva los procesos actuales.

[Configurar la terminal](https://github.com/poimEngine/poimen/wiki/Configuracion)
