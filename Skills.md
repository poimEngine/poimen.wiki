# Crear y asignar skills

Una skill es una guía escrita en un archivo `SKILL.md`. Sirve para dar a los agentes instrucciones reutilizables, como las convenciones del proyecto o la forma de entregar un informe.

## Encontrar las instrucciones activas

```bash
poimen skill list
poimen skill show poimen-comms
poimen skill explain poimen-comms
```

`poimen-comms` explica cómo consultar la identidad del agente, localizar compañeros y usar el buzón. Para las guías de un rol, primero se consulta el proyecto, después la configuración personal y por último las guías integradas. Las guías globales quedan protegidas frente a sustituciones del proyecto. `winning_tier` indica cuál se eligió.

## Entender por qué un agente recibió una skill

Consulta `delivery.skills` en la respuesta de `poimen spawn` o ejecuta `poimen agent whoami` desde el programa que abrió el rol. El campo `source` indica el origen de la definición. `reasons` explica cómo se eligió.

| Motivo | Cuándo se aplica |
| --- | --- |
| `global` | La guía está activa para todos los roles. |
| `role` | El rol incluye la guía en su lista de skills. |
| `agent` | La elegiste para este lanzamiento con `--skill`. |
| `language` | Poimen encontró un archivo del lenguaje, como `Cargo.toml` para Rust. |

Una guía puede tener varios motivos y aparece una sola vez. Las guías desactivadas quedan fuera. `sha256` identifica el contenido exacto del archivo de la sesión. Si cambias una definición, abre un agente nuevo para recibir la actualización.

## Ajustar una sola sesión

Usa `poimen spawn coder --skill debug --no-skill write-tests "Investigar la regresión"` o `:spawn coder --skill debug --no-skill write-tests Investigar la regresión`. Sitúa las opciones antes de la tarea. Las demás guías se heredan del entorno y del rol. Una skill desactivada por configuración sigue bloqueada. Para inspeccionar la entrega desde la terminal del agente, consulta `$POIMEN_SKILLS_DIR/delivery.json`.

## Copiar o importar una guía

En la TUI usa `:catalog copy skill debug diagnostico`. Si el destino es correcto pulsa `y`. Para asignarla, escribe `:role add-skill tester diagnostico`. Exporta una copia privada con `poimen catalog export skill diagnostico SKILL.md`.

En otra máquina usa `:catalog import skill diagnostico SKILL.md --project`. El nombre debe coincidir con `name` en el archivo. Lee el orden de precedencia, confirma con `y` o descarta con `Esc`. Comprueba qué definición ganó con `poimen catalog show skill diagnostico`. Para volver a la versión personal o integrada puedes retirar una sustitución local con `poimen skill reset diagnostico --project`.

## Escribir una guía de revisión

```bash
poimen skill create revision-local --user --description "Revisar cambios y anotar riesgos" --role reviewer
poimen skill explain revision-local
```

Abre el archivo indicado en `path` y completa las instrucciones. Puedes usar este texto como punto de partida.

> Lee los cambios del árbol de trabajo asignado. Señala primero los errores que impiden usar la aplicación. Para cada hallazgo indica el archivo, el comportamiento observado y cómo reproducirlo.

Guarda el archivo en UTF-8. El límite de 64 KiB incluye la cabecera y el texto. Usa archivos y carpetas reales, sin enlaces simbólicos.

## Reutilizarla

Asigna la guía a otro rol con `poimen skill attach revision-local --role tester`. Para incluir esta guía personal en todos tus roles, usa `poimen skill global revision-local`. Revisa la configuración con `poimen config check`.

Si la guía pertenece a un repositorio, créala con `--project` y asígnala a un rol concreto. El proyecto puede desactivar más guías y debe respetar tus exclusiones. Reserva `_global` y `skills.global` para la configuración personal. Si necesitas compartir una guía de proyecto con todos tus roles, revisa su contenido y guárdala en tu catálogo personal antes de activarla.

Al iniciar un nuevo agente por rol, Poimen reúne las guías en `POIMEN_SKILLS_DIR`. Dentro del panel puedes consultar su `INDEX.md`. Revisa siempre las instrucciones aportadas por un repositorio antes de permitir que un agente las siga.

[Gestionar roles](https://github.com/poimEngine/poimen/wiki/Roles) · [Buzón de agentes](https://github.com/poimEngine/poimen/wiki/Mensajes) · [Dónde se guardan las skills](https://github.com/poimEngine/poimen/wiki/Archivos)
