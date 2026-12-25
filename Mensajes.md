# Mensajes y esperas

Poimen incluye un **bus durable de mensajes y esperas (`waits`)** almacenado en SQLite (`state.db`, WAL) para que los agentes —o simples shells— de un mismo espacio de trabajo se coordinen de forma fiable, sin depender de leer texto de la pantalla y sin perder mensajes si el daemon se reinicia.

- En esta página verás los comandos base (`poimen agent send`, `inbox`, `ack`, `register-wait`, `resolve-wait`, `cancel-wait`).
- Si necesitas entregas indexadas por clave, validación criptográfica por SHA-256, delegación de hijos o integración por **MCP**, consulta [Coordinación por CLI y MCP](https://github.com/poimEngine/poimen/wiki/Coordinacion).

## 1. Preparar dos participantes (sin necesitar IA)

Puedes probar el buzón usando dos shells normales registradas como agentes en el mismo espacio (sustituye `w1` por el ID de `poimen workspace list`):

```bash
poimen agent start --name guia --workspace w1 -- /bin/sh
poimen agent start --name revision --workspace w1 -- /bin/sh
poimen agent list --workspace w1
```

Abre ambas sesiones en la TUI o con `poimen attach`. Ejecuta los comandos de cada sección **dentro de su panel**, porque Poimen autentica la identidad del emisor a partir de la sesión del panel.

## 2. Enviar encargos y registrar esperas (panel `guia`)

```bash
poimen agent whoami
poimen agent register-wait --await revision --reason "Confirmar la carpeta de trabajo"
poimen agent send --to revision --kind brief "Indica tu carpeta de trabajo"
```

- **Tipos de mensaje (`--kind`):** `brief` (encargo), `update` (avance), `deliverable` (entrega), `question` (pregunta). El tipo `system` está reservado al daemon.
- **Difusión (broadcast):** si omites `--to`, el mensaje se entrega a todo el espacio de trabajo.
- **Destinatarios:** puedes indicar el nombre del agente (`revision` o `@revision`) o un `PaneId` (`w1:p2`). En `--await` puedes listar varios separados por comas (`coder-1,tester-1`).
- **Detección de ciclos:** Poimen rechaza automáticamente cualquier espera que genere un ciclo de dependencias pendientes dentro del espacio.
- **Tamaño máximo:** **8.192 bytes UTF-8** por mensaje. Para informes largos, guarda el archivo en una ruta compartida y envía un resumen con la ruta.

## 3. Leer el buzón, acusar recibo y responder (panel `revision`)

```bash
poimen agent inbox --current --unread --limit 20
```

`--limit 20` reúne automáticamente las páginas necesarias en orden de llegada y aplica el filtro `--unread` antes de contar.

Una vez procesado el mensaje (sustituye `m1` por su ID real), acusa recibo y envía tu resultado:

```bash
poimen agent ack m1 --current
poimen agent send --to guia --kind deliverable "Trabajo en $(pwd)"
```

## 4. Cerrar o cancelar una espera (panel `guia`)

Lee la respuesta, acusa recibo y resuelve la espera (sustituye `m2` y `wait1` por los IDs reales):

```bash
poimen agent inbox --current --unread
poimen agent ack m2 --current
poimen agent resolve-wait wait1 --summary "Carpeta confirmada"
poimen agent waits --workspace w1
```

Si ya no necesitas una espera pendiente, cancélala con:

```bash
poimen agent cancel-wait wait1 --reason "Ya no hace falta"
```

> **Buzón frente a escritura directa:** enviar un mensaje al buzón no interrumpe el terminal del destinatario; el destinatario debe consultarlo (`inbox`). Si necesitas inyectar texto directamente en un proceso interactivo, usa `poimen agent prompt`.

## Retención y persistencia

- El buzón conserva los **2.000 mensajes más recientes por espacio de trabajo** entre todos sus agentes (con compactación automática del diario en SQLite). Al superar ese número se descartan los más antiguos aunque sigan sin leer.
- Los mensajes retenidos **sobreviven a reinicios del daemon y del equipo**, aunque los procesos interactivos hayan terminado.
- Guarda las decisiones importantes en archivos del proyecto o en evidencias verificadas antes de que roten fuera del buzón.

---

**Siguientes pasos** · [Coordinación por CLI y MCP](https://github.com/poimEngine/poimen/wiki/Coordinacion) · [Agentes en terminal](https://github.com/poimEngine/poimen/wiki/Agentes) · [Preguntas frecuentes](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes)
