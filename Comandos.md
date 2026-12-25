# Referencia completa de la CLI

`poimen --help` muestra el resumen de órdenes de tu versión. Cualquier comando ejecutado **dentro de un panel de Poimen** detecta automáticamente el daemon mediante `$POIMEN_SOCKET`.

## Opciones globales y códigos de salida

```bash
poimen [--runtime-dir <DIR>] [--safe-mode] <COMANDO> [OPCIONES]
```

- `--runtime-dir <DIR>`: selecciona otra instancia del daemon (anula `POIMEN_RUNTIME_DIR`).
- `--safe-mode`: omite `init.lua` y no arranca plugins en esta invocación.
- `--version` / `version`: muestra la versión de `poimen`.
- **Códigos de salida:** `0` éxito (o vista previa `waiting`), `1` error en tiempo de ejecución, `2` error de uso. Los comandos JSON escriben el resultado en `stdout` y los errores `{"ok":false,"error":{"code":...,"message":...}}` en `stderr`.

---

## 1. Interfaz, daemon y sesiones (salida de texto)

| Comando | Descripción |
| --- | --- |
| `poimen tui [--ascii]` | Abre la TUI interactiva (arranca el daemon si hace falta) |
| `poimen daemon` | Ejecuta el daemon local (arranca `poimen-net` si `[mesh] enabled = true`) |
| `poimen start [--request-id ID] [--cwd DIR] [--workspace W] [--tab T] [--] [CMD ARGS...]` | Inicia una sesión persistente (shell por defecto o comando) |
| `poimen list` | Lista todas las sesiones con estado, clientes conectados y PID |
| `poimen inspect <SESIÓN>` | Muestra estado, topología, PIDs, RAM (`cgroup_v2`/`rss`), limpieza e historial `.spill` |
| `poimen attach <SESIÓN>` | Conecta tu terminal en crudo a la sesión (`Ctrl-]` desconecta) |
| `poimen stop <SESIÓN>` | Detiene la sesión y limpia su árbol de procesos |

---

## 2. Topología y automatización de paneles (JSON)

| Comando | Descripción |
| --- | --- |
| `poimen workspace list` / `new` / `rename <W> [NOMBRE]` | Listar, crear o etiquetar espacios de trabajo |
| `poimen tab list [--workspace W]` / `new [--workspace W]` / `rename <T> [NOMBRE]` | Listar, crear o etiquetar pestañas |
| `poimen pane list [--workspace W]` / `rename <P> [NOMBRE]` | Listar o etiquetar paneles |
| `poimen pane resolve <PANE\|--current>` | Resuelve un panel a su sesión, estado y topología |
| `poimen pane split [--pane P\|--current] [--no-focus] [--cwd DIR] [-- CMD...]` | Crea un panel dividido en la misma pestaña |
| `poimen pane run <PANE\|--current> <COMANDO...>` | Envía `<COMANDO>\r` a una shell libre |
| `poimen pane read <PANE\|--current> [--mode visible\|recent\|unwrapped] [--lines N]` | Lee la pantalla VT o la salida reciente |
| `poimen pane wait-output <PANE\|--current> (--match TXT \| --regex PAT) [--timeout-ms N]` | Espera una coincidencia en pantalla o salida reciente (`0` = consulta inmediata) |
| `poimen pane send-keys <PANE\|--current> <TECLA...>` | Valida y envía teclas (`Enter`, `Tab`, `Esc`, `Space`, `BSpace`, `Up/Down/Left/Right`, `Home/End`, `PgUp/PgDn`, `C-x`, `M-x`, `literal:...`) |

### Ejemplo: ejecutar una orden y esperar señal
```bash
poimen pane run w1:p1 "printf 'PANEL_%s\n' OK"
poimen pane wait-output w1:p1 --match PANEL_OK --timeout-ms 3000
poimen pane read w1:p1 --mode recent --lines 6
```

---

## 3. Conversaciones ACP (`poimen thread`, JSON)

Guía detallada en [Conversaciones ACP (hilos)](https://github.com/poimEngine/poimen/wiki/Conversaciones-y-hilos).

| Comando | Descripción |
| --- | --- |
| `poimen thread create <W> [--cwd DIR] [--title TXT] [--request-id UUID]` | Crea un hilo nuevo en el espacio |
| `poimen thread list [W] [--before THREAD]` / `show <T>` / `rename <T> <TÍTULO>` | Listar, inspeccionar o renombrar hilos |
| `poimen thread send <T> [--vendor V] [--request-id UUID] [-- TEXTO...]` | Envía un mensaje (o lee stdin sin `--`); fija el proveedor en el 1.er mensaje |
| `poimen thread read <T> [--after N] [--wait-ms N]` | Lee una página de eventos (long-poll hasta 15.000 ms) |
| `poimen thread follow <T> [--after N]` | Sigue eventos NDJSON hasta que el agente quede `idle` (reconecta si reinicia el daemon) |
| `poimen thread steer <T> [--turn UID] [--request-id UUID] [-- TEXTO...]` | Envía una corrección en vivo al turno activo (si el agente lo soporta) |
| `poimen thread stop <T> [--turn UID]` | Pide cancelar el turno activo y pausa la cola |
| `poimen thread queue list <T>` / `edit <T> <MSG> --version N [-- TXT]` / `remove <T> <MSG>` / `clear <T> --version N` / `resume <T> --version N` | Gestiona mensajes en cola (hasta 50 por hilo) |
| `poimen thread requests [T] [--all] [--after N] [--wait-ms N]` | Lista permisos y preguntas con formulario |
| `poimen thread answer <T> <REQ> (--option ID \| --form JSON\|- \| --reject) [--request-id UUID]` | Responde un permiso o formulario |
| `poimen thread close <T>` / `delete <T> --yes` | Cierra el proceso del agente / borra el hilo definitivamente |

---

## 4. Agentes en terminal, roles, skills, proveedores y catálogo (JSON)

| Comando | Descripción |
| --- | --- |
| `poimen vendor list` | Lista proveedores integrados y personalizados con disponibilidad y capacidades |
| `poimen spawn <ROL> [--skill S\|--no-skill S]... [--name N] [--vendor V] [--model M] [--workspace W] [--cwd DIR] [--no-worktree] [--command CMD] [--shell-fallback] [--no-prompt-paste] [TAREA...]` | Lanza un agente por rol en pestaña dedicada (y worktree si aplica) |
| `poimen agent start --name N [--workspace W] [--tab T] [--provider P] [--cwd DIR] [-- CMD...]` | Registra un proceso/shell como agente del espacio |
| `poimen agent list [--workspace W]` / `whoami [--current\|--agent N]` | Lista agentes o consulta identidad, `delivery`, compañeros y buzón |
| `poimen agent prompt <AGENTE> <TXT> [--wait] [--until PAT] [--timeout-ms N] [--stall-ms N]` | Pega prompt atómico (rechaza si espera aprobación) y opcionalmente espera |
| `poimen agent wait <AGENTE> [--until PAT] [--timeout-ms N]` / `read <AGENTE> [--mode ...] [--lines N]` | Espera salida o lee la terminal del agente |
| `poimen agent send [--to AGENTE] [--kind brief\|update\|deliverable\|question] <TXT>` | Envía mensaje al buzón (directo o broadcast al espacio) |
| `poimen agent inbox [--current\|--agent N] [--unread] [--limit N]` / `ack <MSG_ID> [--current]` | Consulta buzón paginado y acusa recibo |
| `poimen agent register-wait --await A[,B] --reason TXT` / `waits` / `resolve-wait <ID> --summary TXT` / `cancel-wait <ID> --reason TXT` | Gestiona esperas explícitas con detección de ciclos |
| `poimen agent coord <OP> [...]` | 14 operaciones autenticadas (`identity`, `list`, `capacity`, `send`, `inbox`, `ack`, `delegate`, `deliver`, `wait`, `submit`, `expect`, `read`, `waits`, `cancel`) |
| `poimen role list` / `show <R>` / `create <R> [...]` / `add-skill` / `remove-skill` / `delete` / `export` / `import` | Gestiona roles de usuario o proyecto |
| `poimen skill list` / `show <S>` / `create <S> [...]` / `attach <S> --role R` / `global <S> [--off]` / `disable <S> [--off]` / `reset <S>` / `explain <S>` | Gestiona el catálogo de skills de 3 niveles |
| `poimen catalog list [role\|skill\|pattern]` / `show` / `export` / `import` / `copy` / `assign` `[--user\|--project] [--preview\|--accept RECIBO]` | Edita e intercambia definiciones con vista previa y recibo SHA-256 |

---

## 5. Patrones, flujos gestionados y consola de trabajo (JSON)

| Comando | Descripción |
| --- | --- |
| `poimen pattern list` / `show <NOMBRE>` / `run <NOMBRE> [TAREA...]` | Consulta y lanza patrones clásicos multi-rol |
| `poimen pattern plan <DOC\|@NOMBRE> --revision REV -- <OBJETIVO>` | Valida y compila un flujo DAG v1 sin arrancar sesiones |
| `poimen pattern start <DOC\|@NOMBRE> --workspace W --revision REV [--request-id UUID] -- <OBJETIVO>` | Inicia un flujo gestionado durable en el daemon |
| `poimen pattern status <W> <RUN>` / `output <W> <RUN> <NODO>` / `resume <W> <RUN>` / `cancel <W> <RUN>` | Consulta estado/resultado, reanuda o cancela un flujo |
| `poimen pattern submit` / `poimen pattern consult <REF> [--request-id UUID]` | *(Desde panel del agente)* entrega resultado por stdin o registra consulta |
| `poimen work submit` / `list <W>` / `show <W> <RUN>` / `wait <W> <RUN> [--timeout-ms N]` / `result <W> <RUN> <NODO>` / `resume` / `cancel` | Consola de operador para flujos gestionados |
| `poimen work ask [--request-id UUID] -- <PREGUNTA>` / `question <W> <Q> [--wait-ms N]` / `answer <W> <Q> -- <RESPUESTA>` | Preguntas entre agente de flujo y operador |

---

## 6. Pull requests (`poimen pr`)

Guía detallada en [Pull requests](https://github.com/poimEngine/poimen/wiki/Pull-requests).

| Comando | Descripción |
| --- | --- |
| `poimen pr show [--remote R] [--base B] [--workspace W] [--json]` | Muestra el borrador de PR sin subir nada (solo operador) |
| `poimen pr create [--title T] [--description-file F\|-] [--draft] [--remote R] [--base B] [--accept RECIBO]` | Confirma, sube la rama y crea/actualiza el PR en GitHub (solo operador) |
| `poimen pr propose --title T [--description-file F\|-]` | Permite a un agente proponer título y descripción para su rama |
| `poimen pr link [URL \| --remove URL] [--json]` | Lista, añade o quita issues/PRs vinculados a la rama (solo operador) |

---

## 7. Red entre equipos (`poimen mesh`) y máquinas WireGuard

Guía detallada en [Red entre equipos](https://github.com/poimEngine/poimen/wiki/Red-y-mesh) y [Acceso por SSH y WireGuard](https://github.com/poimEngine/poimen/wiki/Equipos-remotos).

| Comando | Descripción |
| --- | --- |
| `poimen mesh id` / `enable [--relay URL]...` / `disable` / `doctor` / `relay --host H [--contact E]` | Identidad, activación, diagnóstico y generación de `relay.toml` |
| `poimen mesh create <RED>` / `invite <ID>` / `pair` / `join <INVITACIÓN> [--wait S]` / `pending` / `approve <CÓDIGO\|ID>` / `deny <CÓDIGO\|ID>` / `remove <ID>` / `members` | Gestión de red y emparejamiento |
| `poimen mesh fleet [--json]` | Estado, ruta (`direct`/`relay`), latencia, sesiones y RAM libre de la flota |
| `poimen mesh grant <PEER> <W> [--kind K]...` / `terminals <PEER> <W> observe\|write\|off` / `ssh <PEER> on\|off` / `grants [PEER]` / `revoke <PEER> [W]` | Concesión y revocación de permisos (solo operador) |
| `poimen mesh sessions <PEER>` / `terminal <PEER> <SESIÓN> [--write]` | Listar y abrir terminales remotas (`Ctrl-]` sale) |
| `poimen mesh ssh <PEER> [USUARIO] [ARGS_SSH...]` | Abrir sesión SSH a través del túnel Iroh |
| `poimen machine list` | Listar equipos SSH estáticos configurados en `[machines.*]` (JSON) |

---

## 8. Control v2, validación, política, MCP, plugins y configuración

| Comando | Descripción |
| --- | --- |
| `poimen control capabilities` / `list <W>` / `get <W> <UID>` / `watch <W> <CURSOR>` | Inspección directa del protocolo de recursos v2 (List + Watch) |
| `poimen validate --input FILE... [--timeout-ms N] [--exclusive] [--strict\|--adaptive\|--workers N --max-concurrent N] -- <CMD...>` | Ejecuta una validación finita bajo cola compartida de recursos (JSON) |
| `poimen policy [ESTIMATE_MIB BUDGET_MIB]` | Consulta el gobernador compilado/activo (`community` o `poimen-lowmem`) y simula admisión (JSON) |
| `poimen mcp [--schema]` | Sirve el servidor MCP stdio (14 herramientas) o imprime su esquema JSON |
| `poimen plugin list [--json]` / `check <ID>` / `enable <ID> [--yes HUELLA]` / `reload <ID>` / `disable <ID>` | Gestiona plugins locales en Lua (solo operador) |
| `poimen config path` / `init [--force] [--lua]` / `check` / `show` / `explain <CLAVE>` | Inspecciona, inicializa y valida `config.toml` e `init.lua` |

---

**Siguientes pasos** · [Atajos de teclado y TUI](https://github.com/poimEngine/poimen/wiki/Atajos) · [SDK, archivos y protocolo](https://github.com/poimEngine/poimen/wiki/SDK-y-protocolo) · [Archivos y directorios](https://github.com/poimEngine/poimen/wiki/Archivos)
