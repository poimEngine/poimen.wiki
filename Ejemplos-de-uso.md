# Ejemplos de uso paso a paso

Esta página reúne **cinco escenarios completos de principio a fin** para ver cómo se combinan las piezas de Poimen en el trabajo real: red entre equipos, desarrollo con agentes + Git + PR, conversaciones ACP con permisos, flujos DAG verificables y automatización por script JSON.

---

## Escenario 1: Conectar tu portátil con un servidor en red (`poimen mesh`)

**Objetivo:** tienes un servidor de oficina (**Equipo A**) corriendo servicios o agentes, y quieres supervisar su flota, abrir sus terminales desde tu portátil (**Equipo B**) y entrar por SSH sin configurar WireGuard ni exponer puertos públicos.

### 1. Activar la red y emparejar con código de 6 dígitos

En **ambos equipos** (con `poimen` y `poimen-net` instalados en el mismo directorio):

```bash
poimen mesh enable
# Si hay NAT o cortafuegos entre ellos, añade tu relay propio:
# poimen mesh enable --relay https://relay.ejemplo.com
```

Reinicia el daemon en ambos equipos. En **Equipo A** (será la autoridad):

```bash
poimen mesh create oficina
poimen mesh pair
# Imprime: poimen-invite-1:... (un solo uso, válida 15 minutos)
```

En **Equipo B**, pega la invitación:

```bash
poimen mesh join poimen-invite-1:...
# Muestra un código de 6 dígitos (p. ej. 068-772) y espera aprobación
```

De vuelta en **Equipo A**, comprueba que el código coincide con el de B, aprueba y concede permisos solo para el workspace `w1`:

```bash
poimen mesh pending
poimen mesh approve 068-772

# Permisos granulares por tipo:
poimen mesh grant <id-de-B> w1
poimen mesh terminals <id-de-B> w1 write     # usa `observe` si solo quieres lectura
poimen mesh ssh <id-de-B> on                 # requiere [mesh] ssh_port = 22 en Equipo A
```

### 2. Comprobar flota, permisos y diagnóstico desde la CLI

![Salida real de poimen mesh: emparejamiento, grants, fleet, sessions y doctor](images/cli-mesh-workflow.png)

### 3. Abrir la red y una terminal remota desde la TUI del portátil

En el portátil (**Equipo B**), abre `poimen tui` y pulsa **`M`** en `NAV` (o `:hosts`). Verás tus equipos estáticos arriba y la flota en vivo bajo **`NETWORK (poimen mesh)`**:

![Modal Hosts mostrando la flota de poimen mesh online y directa](images/tui-hosts-mesh.png)

Ahora abre la terminal `s1` del servidor directamente en un modal (desde la barra lateral bajo `@<id>` o con `:remote <prefijo-id> s1 write`):

![Terminal remota de Equipo A abierta dentro de la TUI de Equipo B sobre Iroh](images/tui-remote-terminal.png)

- Pulsa **`Ctrl-\`** para salir del modal dejando el proceso vivo en el servidor.
- Para acceso SSH completo al sistema operativo del servidor: `poimen mesh ssh <id-de-A> usuario`.
- Si quieres cortar el acceso inmediatamente desde A: `poimen mesh terminals <id-de-B> w1 off` o `poimen mesh revoke <id-de-B>`.

---

## Escenario 2: Cambio completo con agentes en worktrees, Git y Pull Request

**Objetivo:** implementar una validación en `src/pagos.rs` con un agente `coder` en su propia rama/worktree, revisarlo con `reviewer` en modo `[RO]`, confirmar el commit desde la TUI y publicar el PR en GitHub.

### 1. Lanzar los agentes en el mismo espacio

Con `poimen tui` abierto en tu repositorio, lanza desde una terminal externa (cambia `--vendor simulator` por tu proveedor real cuando quieras usar un modelo):

```bash
poimen spawn coder --vendor simulator --name desarrollo "Validar importes negativos en procesar_pago"
poimen spawn reviewer --vendor simulator --name revision --no-worktree "Revisar cambios en src/pagos.rs"
poimen spawn tester --vendor simulator --name pruebas --no-worktree "Añadir tests unitarios de pagos"
```

En la TUI puedes dividir paneles (`Ctrl-b v`), vigilar a los agentes en el panel **Agents** y saltar con `Ctrl-b !` al que necesite atención:

![Poimen TUI con paneles divididos, árbol de espacios y panel Agents](images/tui-principal.png)

### 2. Revisar cambios y hacer commit desde `:diff`

Pulsa `Ctrl-\` y luego **`G`** (o `:diff`) para inspeccionar todos los worktrees agrupados, hacer stage (`s`), unstage (`u`) y commit (`c` → `:commit feat(pagos): validar importes negativos`):

![Vista Git Changes (:diff) con cambios staged, unstaged y diff unificado](images/tui-diff.png)

### 3. Que el agente proponga el PR y tú lo publiques con `poimen pr`

Dentro de su worktree, el agente deja preparado el borrador:

```bash
poimen pr propose \
  --title "feat(pagos): rechazar importes negativos y request_id vacíos" \
  --description-file - <<'EOF'
## Resumen
- Valida `importe_centimos > 0` y `request_id` no vacío en `procesar_pago`.
- Añade constantes de reintento en `src/reintentos.rs`.
EOF
```

Desde tu **terminal externa de operador**, revisas el borrador, vinculas el issue y publicas tras confirmar:

```bash
poimen pr show
poimen pr link https://github.com/tu-org/pagos/issues/42
poimen pr create
```

Poimen sube exactamente el commit revisado (sin `--force`), crea el PR mediante tu `gh` autenticado y nunca toca ni guarda tu token.

---

## Escenario 3: Conversación ACP controlada con permisos (`:chat` y `poimen thread`)

**Objetivo:** dialogar con un agente ACP manteniendo un techo de permisos (`edit`), revisando cada comando antes de ejecutarlo y pudiendo encolar mensajes o corregir el turno sobre la marcha.

### 1. Configurar el proveedor ACP y el techo en `~/.config/poimen/config.toml`

```toml
schema_version = 1

[threads]
quota_mib = 256
permission_ceiling = "edit"

[vendors.mi-claude]
command = "claude-agent-acp"
acp_mode = "default"
acp_modes = { deny = "plan", ask = "default", edit = "acceptEdits", full = "bypassPermissions" }
```

### 2. Abrir `:chat` en la TUI y aprobar herramientas explícitamente

Pulsa `Ctrl-\` y **`C`** (o `:chat w1`). Crea un hilo con `n` o ábrelo con `Enter`. Cuando el agente invoca una herramienta que requiere autorización, aparece el aviso `! The agent asks`:

![Conversación ACP en la vista :chat con llamada a herramienta y aviso de permiso](images/tui-chat.png)

Pulsa **`a`** para inspeccionar el comando exacto en la tarjeta de permiso y elegir `1`–`9` o `x` (rechazar):

![Tarjeta de permiso ACP mostrando el comando exacto y las opciones](images/tui-chat-permiso.png)

### 3. El mismo hilo desde la CLI (para scripts o terminales sin TUI)

```bash
T=$(poimen thread create w1 --cwd "$PWD" --title "Revisar módulo de pagos" | jq -r .thread.thread)
poimen thread send "$T" --vendor mi-claude -- "Revisa src/pagos.rs y ejecuta las pruebas"
poimen thread requests "$T"
poimen thread answer "$T" "$REQ_ID" --option allow_once
poimen thread follow "$T"
```

---

## Escenario 4: Flujo DAG verificable (`@tests-first` y consola `:work`)

**Objetivo:** ejecutar un flujo estructurado donde cada nodo entrega una evidencia verificada (`json`/`text`/`table/v1`) y puede hacer preguntas al operador.

```bash
# 1. Previsualizar el grafo sin abrir sesiones ni gastar cuota
poimen pattern plan @tests-first --revision main -- "Validar importes negativos en src/pagos.rs"

# 2. Lanzar el flujo durable en el espacio w1
RUN=$(poimen work submit @tests-first --workspace w1 --revision main -- \
  "Validar importes negativos en src/pagos.rs" | jq -r .uid)

# 3. Esperar preguntas o finalización (o seguirlo en la TUI con `:work w1`)
poimen work wait w1 "$RUN" --timeout-ms 30000
poimen work result w1 "$RUN" verify
```

En la TUI, **`:work w1`** muestra cada nodo, las preguntas pendientes (`a` para responder) y permite inspeccionar la evidencia verificada de cada paso pulsando `Enter`:

![Consola :work mostrando el flujo @tests-first con los nodos completados](images/tui-work.png)

---

## Escenario 5: Automatización fiable por script JSON y control de recursos

**Objetivo:** lanzar una sesión idempotente desde un script, ejecutar un comando sin carreras de lectura y limitar compilaciones simultáneas entre varios agentes.

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. Abrir o recuperar la misma sesión ante cortes de conexión
poimen start --request-id build-pagos-42 --cwd "$PWD" -- /bin/sh
PANE=$(poimen pane list --workspace w1 | jq -r '.panes[-1].pane')

# 2. Ejecutar una orden con señal inequívoca (dividiendo printf para evitar falsos positivos en el eco)
poimen pane run "$PANE" "cargo test --quiet && printf 'BUILD_%s\n' OK"
poimen pane wait-output "$PANE" --match BUILD_OK --timeout-ms 30000
poimen pane read "$PANE" --mode recent --lines 15

# 3. Compartir CPU/RAM entre varios agentes que compilan a la vez
poimen validate --input Cargo.toml --workers 2 --max-concurrent 2 -- cargo check
```

Para comprobar en cualquier momento qué sesiones consumen memoria y si algún proceso dejó hijos vivos, abre `:tasks` (`T` en `NAV`):

![Vista :tasks mostrando sesiones, PIDs, roles y consumo real de RAM](images/tui-tasks.png)

---

**Siguientes pasos** · [Red entre equipos (`poimen mesh`)](https://github.com/poimEngine/poimen/wiki/Red-y-mesh) · [Conversaciones ACP](https://github.com/poimEngine/poimen/wiki/Conversaciones-y-hilos) · [Pull requests](https://github.com/poimEngine/poimen/wiki/Pull-requests) · [Referencia completa de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos)
