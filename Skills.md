# Crear y asignar skills

Una skill es una guía escrita en un archivo `SKILL.md`. Sirve para dar a los agentes instrucciones reutilizables, como las convenciones del proyecto o la forma de entregar un informe.

## Encontrar las instrucciones activas

```bash
poimen skill list
poimen skill show poimen-comms
poimen skill explain poimen-comms
```

`poimen-comms` explica cómo consultar la identidad del agente, localizar compañeros y usar el buzón. Si dos archivos tienen el mismo nombre, gana el del proyecto, después el del usuario y finalmente el integrado. `winning_tier` indica cuál se eligió.

## Escribir una guía de revisión

```bash
poimen skill create revision-local --description "Revisar cambios y anotar riesgos" --role reviewer
poimen skill explain revision-local
```

Abre el archivo indicado en `path` y completa las instrucciones. Puedes usar este texto como punto de partida.

> Lee los cambios del árbol de trabajo asignado. Señala primero los errores que impiden usar la aplicación. Para cada hallazgo indica el archivo, el comportamiento observado y cómo reproducirlo.

## Reutilizarla

Asigna la guía a otro rol con `poimen skill attach revision-local --role tester`. Usa `poimen skill global revision-local` solo si quieres incluirla en todos los roles. Revisa la configuración con `poimen config check`.

Al iniciar un nuevo agente por rol, Poimen reúne las guías en `POIMEN_SKILLS_DIR`. Dentro del panel puedes consultar su `INDEX.md`. Revisa siempre las instrucciones aportadas por un repositorio antes de permitir que un agente las siga.

[Gestionar roles](https://github.com/poimEngine/poimen/wiki/Roles) · [Buzón de agentes](https://github.com/poimEngine/poimen/wiki/Mensajes) · [Dónde se guardan las skills](https://github.com/poimEngine/poimen/wiki/Archivos)
