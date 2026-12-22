# Mensajes y esperas

Los participantes de un mismo espacio pueden enviarse encargos, confirmar que los han procesado y comunicar el resultado. Una **espera** mantiene visible una dependencia mientras el emisor continúa trabajando.

En esta página registrarás y cerrarás cada espera a mano. Para resolverla cuando llegue una respuesta concreta, incluso si ya llegó antes de iniciar la espera, consulta [Delegar con la CLI y MCP](https://github.com/poimEngine/poimen/wiki/Coordinacion).

Antes de registrar una espera, comprueba que la otra persona o agente pueda responder. Poimen rechaza dependencias circulares entre paneles del mismo espacio. Si también necesitas confirmar el productor, la revisión declarada, el formato y la huella, consulta [Verificar un resultado](https://github.com/poimEngine/poimen/wiki/Coordinacion#verificar-un-resultado).

## Preparar dos participantes

Si ya tienes agentes en el espacio, sustituye los nombres del ejemplo por los suyos. También puedes usar dos shells normales para conversar sin llamar a un modelo. Con el daemon activo, busca el ID del espacio con `poimen workspace list`. Aquí usaremos `w1`.

```bash
poimen agent start --name guia --workspace w1 -- sh
poimen agent start --name revision --workspace w1 -- sh
poimen agent list --workspace w1
```

Abre ambas sesiones en la TUI o con `poimen attach`. Ejecuta las órdenes siguientes **dentro del panel que lleva el nombre indicado**. La identidad proviene de esa sesión.

## Desde el panel de guia

```bash
poimen agent whoami
poimen agent register-wait --await revision --reason "Confirmar la carpeta de trabajo"
poimen agent send --to revision --kind brief "Indica tu carpeta de trabajo"
```

Guarda el ID de la espera. Si omites `--to`, el mensaje se difunde al espacio de trabajo.

Cada mensaje admite **8.192 bytes de texto UTF-8**. Para compartir un informe extenso, guárdalo en una ruta que el otro agente pueda leer y envíale un resumen con la ruta. Comprueba el tamaño en bytes con `wc -c < informe.md`.

## Desde el panel de revision

```bash
poimen agent inbox --current --unread
pwd
```

Lee el encargo. Sustituye `m1` por su ID y comunica el resultado. Antes de compartir la ruta, comprueba que no contenga información privada.

```bash
poimen agent ack m1 --current
poimen agent send --to guia --kind deliverable "Trabajo en $(pwd)"
```

## Leer un buzón grande

`poimen agent inbox --current --unread --limit 20` reúne hasta 20 mensajes pendientes en orden de llegada. Poimen obtiene las páginas necesarias automáticamente. El límite se aplica al total de mensajes que cumplen el filtro.

Confirma cada mensaje procesado con `poimen agent ack m1 --current`, sustituyendo `m1` por su ID. Ejecuta de nuevo la consulta para ver el siguiente grupo. Los mensajes que lleguen durante una lectura aparecerán en la consulta siguiente.

## De vuelta en guia

Lee la respuesta con `poimen agent inbox --current --unread`. Si resuelve el encargo, usa el ID de la respuesta en lugar de `m2` y el de tu espera en lugar de `wait1`.

```bash
poimen agent ack m2 --current
poimen agent resolve-wait wait1 --summary "Carpeta confirmada"
poimen agent waits --workspace w1
```

`ack` marca un mensaje como procesado. `resolve-wait` registra la conclusión del trabajo. Busca el estado `resolved`. Un mensaje enviado al buzón requiere que el destinatario lo consulte. Si necesitas escribir directamente en el proceso interactivo, la orden correspondiente es `poimen agent prompt`.

## Cuánto tiempo se guardan los mensajes

El buzón conserva los **2.000 mensajes más recientes de cada espacio** entre todos los agentes. Al superar ese límite se descartan los más antiguos, incluso si siguen sin leer. Confirma los que ya hayas procesado y guarda las decisiones importantes en el proyecto antes de que salgan del buzón. Reiniciar el daemon conserva los mensajes retenidos.

[Iniciar un agente](https://github.com/poimEngine/poimen/wiki/Agentes) · [Resolver problemas del buzón](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes)
