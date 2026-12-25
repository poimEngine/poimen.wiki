# Coordinación por CLI y MCP

Para que un agente coordinador delegue subtareas, espere entregas por clave o verifique resultados con integridad SHA-256, Poimen expone un **contrato unificado de 14 operaciones** accesible por dos vías equivalentes:

1. **CLI:** `poimen agent coord <op> ...` (JSON `{ok, data}`).
2. **Servidor MCP local por stdio:** `poimen mcp` (usando `rmcp`), con las mismas 14 herramientas (`poimen_*`).

En ambas vías, **el agente nunca puede falsificar su identidad ni su espacio**: el daemon deduce quién llama directamente de la sesión Unix autenticada del panel.

## 1. Preparar un entorno de prueba (sin gastar cuota)

Con `poimen tui` (o el daemon) activo, abre dos paneles en el mismo espacio desde una terminal externa:

```bash
poimen spawn brain --vendor simulator --command /bin/sh --name guia --no-worktree
poimen agent start --name revision -- /bin/sh
```

`guia` tiene rol `brain` (`can_spawn = true`) con proveedor `simulator`, así que sus hijos usarán el simulador sin coste de API.

## 2. Entregar y esperar una respuesta por clave (`deliver` / `wait` / `read`)

En el panel **`guia`**:

```bash
poimen agent coord identity
poimen agent coord list
poimen agent coord send --target revision --kind brief --payload "Confirma la revisión con la clave rev-41"
```

En el panel **`revision`** (sustituye `m1` por el ID del mensaje):

```bash
poimen agent coord inbox --unread
poimen agent coord ack --message-id m1
poimen agent coord deliver --target guia --key rev-41 --payload "Revisión terminada"
```

De vuelta en **`guia`**:

```bash
poimen agent coord wait --target revision --key rev-41 --timeout-ms 2000
poimen agent coord read --target revision --key rev-41
poimen agent coord waits
```

- `wait` (0 a 3.000 ms) reconoce entregas que **ya hayan llegado antes** de registrar la espera.
- Si expira el tiempo, la espera sigue `pending`; vuelve a consultar con `read` o cancélala con `poimen agent coord cancel --wait-id <ID>`.
- Una entrega ordinaria no sustituye a una revisión: elige una clave nueva para cada tarea.

## 3. Verificar un resultado con evidencia (`expect` y `submit`)

Cuando necesitas garantizar **quién** produjo la respuesta, qué **revisión de entrada** declaró, el **formato exacto** y su **huella SHA-256**, usa `expect` y `submit`:

1. En **`guia`**, registra la expectativa:
   ```bash
   poimen agent coord expect \
     --target revision \
     --key informe-42 \
     --input-revision r42 \
     --format json
   ```
2. En **`revision`**, calcula el SHA-256 de los bytes UTF-8 exactos (sin salto de línea extra) y envía:
   ```bash
   contenido='{"pruebas":18,"fallos":0}'
   huella=$(printf '%s' "$contenido" | sha256sum | cut -d' ' -f1)
   poimen agent coord submit \
     --target guia \
     --key informe-42 \
     --input-revision r42 \
     --format json \
     --sha256 "$huella" \
     --payload "$contenido"
   ```
3. De vuelta en **`guia`**, lee la evidencia y acusa recibo (usando el `message_id` real):
   ```bash
   poimen agent coord read --target revision --key informe-42
   poimen agent coord ack --message-id m3
   ```

### Formatos verificados admitidos (hasta 8.192 bytes UTF-8)

| Formato | Regla de validación |
| --- | --- |
| `text` | Texto no vacío y sin bytes NUL |
| `json` | Objeto JSON válido (`{ ... }`) |
| `table/v1` | Objeto `{"reference":"base","unit":"ms","rows":[{"name":"inicio","value":12.5}]}` con valores numéricos finitos no negativos y sin campos extra |

- `read` devuelve `artifact_ref` (`poimen:message:<id>:sha256:<huella>`), `evidence.accepted_at_ms` y, tras `ack`, `evidence.acknowledged_at_ms`.
- Los registros de evidencia se conservan incluso cuando el buzón rota sus 2.000 mensajes.
- No se permite mezclar `deliver`/`wait` con `submit`/`expect` bajo la misma clave ni crear esperas cíclicas.

## 4. Delegar un hijo desde un coordinador (`delegate`)

Desde **`guia`**:

```bash
poimen agent coord capacity
poimen agent coord delegate --role tester --name pruebas --task "Revisar el alcance"
```

**Límites aplicados automáticamente por el daemon:**
- **Capacidad de familia:** máximo **4 sesiones activas** (incluida la raíz) y **profundidad máxima 3** (la raíz es profundidad 0). La admisión de memoria del host puede reducirlo.
- **Herencia restrictiva:** los permisos del hijo (`permission_ceiling`, `can_spawn`, modo lectura) son siempre la **intersección más restrictiva** entre el padre y el rol elegido.
- **Herencia de proveedor:** el hijo hereda el proveedor de la familia (actualmente la delegación por archivo está disponible para `simulator` y `claude`).

## 5. Conectar un cliente MCP (`poimen mcp`)

Cualquier agente que soporte servidores MCP por stdio puede ejecutar `poimen mcp` dentro de su panel. Ejemplo para clientes con `mcpServers`:

```json
{
  "mcpServers": {
    "poimen": { "command": "poimen", "args": ["mcp"] }
  }
}
```

- Inspecciona el esquema JSON completo de las 14 herramientas desde cualquier terminal con **`poimen mcp --schema`**.
- El puente MCP atiende hasta **8 llamadas simultáneas** (con plazo de 10 s por llamada) y requiere ejecutarse dentro de una sesión de agente registrada.

### Las 14 herramientas MCP y su equivalente en CLI

| Objetivo | Herramientas MCP | Comando CLI (`poimen agent coord ...`) |
| --- | --- | --- |
| Identidad, compañeros y plazas | `poimen_identity`, `poimen_list`, `poimen_capacity` | `identity`, `list`, `capacity` |
| Mensajería directa y buzón | `poimen_send`, `poimen_inbox`, `poimen_ack` | `send`, `inbox`, `ack` |
| Lanzar un hijo por rol | `poimen_delegate` | `delegate` |
| Entrega simple y lectura | `poimen_deliver`, `poimen_read` | `deliver`, `read` |
| Evidencia verificada (SHA-256) | `poimen_submit`, `poimen_expect` | `submit`, `expect` |
| Esperas y cancelación | `poimen_wait`, `poimen_waits`, `poimen_cancel` | `wait`, `waits`, `cancel` |

## Códigos de error habituales

| Error | Qué revisar |
| --- | --- |
| `permission_denied` | Identidad del panel, permiso `can_spawn` del rol o destinatario fuera del espacio |
| `resource_capacity` | Plazas de la familia (`capacity`) o presión de memoria en el equipo |
| `idempotency_conflict` | Clave ya entregada con otro contenido o nombre de hijo repetido |
| `invalid_evidence` | Bytes exactos, huella SHA-256, revisión declarada, formato o productor |
| `invalid_request` | Clave mal formada, `timeout_ms > 3000` o espera circular |
| `unsupported_version` | Daemon antiguo sin `agent_coordination_v1` / `agent_evidence_v1` o sesión abierta antes de actualizar |

---

**Siguientes pasos** · [Mensajes y esperas](https://github.com/poimEngine/poimen/wiki/Mensajes) · [Equipos y flujos](https://github.com/poimEngine/poimen/wiki/Patrones) · [Roles y permisos](https://github.com/poimEngine/poimen/wiki/Roles)
