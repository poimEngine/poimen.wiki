# Arquitectura y seguridad

Entender cómo separa Poimen sus procesos y permisos te ayuda a sacarle todo el partido y a saber exactamente qué garantías ofrece (y cuáles no).

## Modelo de procesos

Un mismo ejecutable (`poimen`) se lanza en varios modos internos, más un segundo binario opcional (`poimen-net`) para la red entre equipos:

```mermaid
flowchart LR
    subgraph Usuario["Tu cuenta del sistema operativo"]
        C["Clientes<br/>poimen tui / CLI / poimen mcp / SDK"]
        D["poimen daemon<br/>1 por usuario e instancia"]
        H1["poimen holder<br/>1 por terminal PTY o agente ACP"]
        H2["poimen holder<br/>1 por terminal PTY o agente ACP"]
        P["poimen plugin-host<br/>1 por plugin Lua aprobado"]
        N["poimen-net (opcional)<br/>1 si [mesh] enabled = true"]
        DB[("SQLite WAL<br/>state.db + topology.json")]
    end

    C -- "daemon.sock (0600)" --> D
    D <--> DB
    D -- "holder.sock (0600)" --> H1
    D -- "holder.sock (0600)" --> H2
    C -. "stream VT directo" .-> H1
    D -- "socketpair privado" --> P
    D -- "socketpair + terminals.sock" --> N
```

| Proceso | Qué hace | Qué pasa si muere o se reinicia |
| --- | --- | --- |
| **`poimen daemon`** | Coordina sesiones, topología, buzón, esperas, conversaciones ACP, flujos gestionados, Git, PRs, archivos, plugins y permisos. Único escritor de SQLite. | Los `holder` siguen vivos. Al volver a arrancar, el daemon verifica su identidad y los readopta. |
| **`poimen holder`** | Posee el PTY real, el proceso hijo y el emulador de terminal VT (`alacritty_terminal` + `vte`), o los pipes de un agente ACP. | Si muere el holder, esa sesión concreta pasa a `failed`; el resto del sistema sigue intacto. |
| **`poimen tui` / CLI / `poimen mcp`** | Clientes efímeros que se conectan al daemon (y al holder para streaming de pantalla). | Cerrarlos o desconectarlos deja las sesiones intactas. |
| **`poimen plugin-host`** | Ejecuta un plugin Lua aprobado en un proceso aislado con 8 MiB de heap Lua y límites estrictos de tiempo. | Si falla, excede memoria o tarda demasiado, se detiene solo ese plugin; el daemon y las sesiones no se ven afectados. |
| **`poimen-net`** | Ayudante asíncrono de red con Iroh (QUIC + TLS 1.3), membresía de red, señales de presencia, terminales remotas y túneles SSH. | Solo existe con `[mesh] enabled = true`. Si se cae, el daemon lo reinicia con backoff exponencial (2 s hasta 60 s) sin afectar al trabajo local. |

## Dos modelos para ejecutar agentes de IA

Poimen soporta dos formas complementarias de trabajar con agentes, según el protocolo que hable el proveedor:

| Aspecto | Conversaciones ACP (`:chat` / `poimen thread`) | Agentes en terminal (`:spawn` / `poimen spawn`) |
| --- | --- | --- |
| **Transporte** | Pipes estructurados JSON-RPC 2.0 (ACP v1), sin PTY | Terminal PTY real gestionada por `holder` |
| **Interfaz** | Vista de chat a pantalla completa (`:chat`) y CLI `poimen thread` | Panel interactivo en TUI y comandos `poimen agent` |
| **Permisos y preguntas** | Tarjetas explícitas de aprobación y formularios validados por esquema (`deny`/`ask`/`edit`/`full`) | Controles del propio proveedor + candado `[RO]` en el panel + worktree Git |
| **Cola y correcciones** | Cola de hasta 50 mensajes en espera y `steer` (`Ctrl-T`) en mitad de turno | Entrada directa o `poimen agent prompt` |
| **Orquestación multi-agente** | Orientado a diálogo directo operador ↔ agente | Roles, skills, buzón durable, esperas, delegación, MCP y flujos DAG |
| **Cuándo elegirlo** | Cuando el proveedor expone un adaptador ACP y quieres trazabilidad estructurada de herramientas y aprobaciones | Cuando usas CLIs interactivas (`claude`, `codex`, `agy`, `simulator`), worktrees paralelos o flujos multi-rol |

## Persistencia y estado

Poimen separa los archivos efímeros de ejecución de los datos duraderos:

- **Ejecución (`$XDG_RUNTIME_DIR/poimen/`):** sockets (`daemon.sock`, `terminals.sock`, `terminal-client.sock`), credenciales rotadas (`daemon.auth`, `holder.auth`), locks y carpetas `sessions/<id>/` con `meta.json` y `cleanup.json`.
- **Estado duradero (`~/.local/state/poimen/`):**
  - `state.db` en SQLite con `WAL`, `synchronous = FULL`, `foreign_keys = ON` y un único escritor protegido por `writer.lock`: guarda nombres, buzón (últimos 2.000 mensajes por espacio), agentes, esperas, evidencias, hilos ACP, recursos v2, registro de eventos, concesiones de red y aprobaciones de plugins.
  - `topology.json`: espacios, pestañas (incluidas las vacías) y contadores monotónicos.
  - `mesh.key` y `mesh-network.json`: identidad Ed25519 y lista firmada de miembros si activas la red.
  - `history/`: copias temporales `.spill` si usas LowMem.
- **Configuración (`~/.config/poimen/` y `.poimen/`):** archivos TOML, `init.lua`, skills, patrones y plugins locales.

Más detalle en [Archivos y directorios](https://github.com/poimEngine/poimen/wiki/Archivos).

## Modelo de seguridad y límites de confianza

Poimen aplica controles por capas y es explícito sobre qué protege y qué **no** sustituye:

### 1. Autenticación local de sockets
- Cada conexión a `daemon.sock` y `holder.sock` verifica el UID del sistema operativo (`SO_PEERCRED` en Linux, `getpeereid` en macOS) y exige la credencial aleatoria de 32 bytes publicada con modo `0600` (`daemon.auth` / `holder.auth`).
- Todas las carpetas de ejecución, estado, configuración de usuario y plugins deben ser directorios reales (se rechazan enlaces simbólicos), pertenecer a tu usuario y no permitir escritura a grupo ni a otros (`0700` / `0600` o sin bits `g+w`/`o+w`).

### 2. Operador frente a panel gestionado
El daemon identifica si una llamada procede de una terminal externa del operador o de un proceso dentro de un panel gestionado (siguiendo la sesión Unix y el árbol de procesos padre; cambiar variables `POIMEN_*` no engaña al daemon):

- **Solo el operador externo puede:** gestionar otros espacios de trabajo, crear o responder conversaciones ACP (`poimen thread`), hacer commits o publicar PRs (`poimen pr create`/`link`), aprobar/parar plugins (`poimen plugin`), conceder o revocar permisos de red (`poimen mesh grant`/`terminals`/`ssh`), guardar archivos vía API (`files_save`) o elevar reservas de memoria (`lead`).
- **Un panel de agente solo ve su espacio:** puede usar su buzón, esperas, entregas verificadas, MCP, `poimen pr propose` y `poimen work ask`. Al leer archivos mediante el SDK (`files_read`), un agente gestionado **no puede leer archivos ignorados por Git** (como `.env`).

### 3. Reglas de endurecimiento en `.poimen/config.toml`
Un repositorio puede incluir `.poimen/config.toml` para aportar roles, skills y patrones del proyecto, pero **nunca puede elevar privilegios**:
- Nunca ejecuta Lua (`init.lua` solo existe a nivel de usuario).
- No puede definir `[vendors]`, `[shell_profiles]`, `[machines]`, `[mesh]`, `[threads]`, `[plugins]`, `[validation]`, `[tui]`, `[theme]`, `[keymap]` ni `[skills].global`.
- Solo puede **restringir** límites (nunca subir `max_concurrent`, `scrollback_lines`, quitar `worktree` ni ampliar `permission_ceiling` o `can_spawn` de un rol existente). Los roles nuevos de proyecto tienen techo máximo `edit`.

### 4. Qué **no** es un aislamiento del sistema operativo
> [!IMPORTANT]
> **Límite real de confianza:** un proceso ejecutándose dentro de un panel bajo tu misma cuenta Unix conserva los permisos de archivos de tu usuario del sistema operativo. El candado `[RO]`, los modos de permiso ACP (`deny`/`ask`/`edit`), `permission_ceiling` y los controles del daemon gobiernan **las operaciones de Poimen y las herramientas del proveedor**, no crean un contenedor ni un sandbox del kernel. Si necesitas aislar código o agentes no confiables frente a tus archivos personales, ejecútalos bajo otra cuenta del sistema operativo, contenedor o máquina virtual.

### 5. Red entre equipos (principio de mínimo privilegio)
- **Apagada por defecto** (`[mesh] enabled = false`), sin DHT, sin descubrimiento público y sin relay público integrado.
- **Lista cerrada:** cualquier clave que no sea miembro o no tenga concesión se corta tras el saludo QUIC/TLS 1.3 (con limitación anti-flood por `Retry` sin estado y cubos de tokens por origen y globales).
- **Permisos separados por tipo:** pertenecer a la red solo permite conectar; observar recursos (`mesh grant`), ver/escribir terminales (`mesh terminals`) y abrir túneles SSH (`mesh ssh`) se conceden y revocan por separado, con corte inmediato (en décimas de segundo) al revocar.

---

**Siguientes pasos** · [Archivos y directorios](https://github.com/poimEngine/poimen/wiki/Archivos) · [Configuración (TOML y Lua)](https://github.com/poimEngine/poimen/wiki/Configuracion) · [Red entre equipos](https://github.com/poimEngine/poimen/wiki/Red-y-mesh)
