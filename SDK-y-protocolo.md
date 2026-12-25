# SDK público, API de archivos y protocolo

Poimen está diseñado como un motor reutilizable para scripts, interfaces gráficas (`poimen-app`), integraciones de terceros y gobernadores de memoria externos (`poimen-lowmem`).

## 1. Contrato JSON de la CLI (para scripts en cualquier lenguaje)

Los subcomandos programables (`workspace`, `tab`, `pane`, `agent`, `vendor`, `role`, `skill`, `catalog`, `spawn`, `pattern`, `work`, `thread`, `control`, `policy`, `validate`, `machine`, y `--json` en `pr`, `mesh fleet`, `plugin list`) siguen un contrato estricto:

| Código de salida | Significado | Salida |
| :---: | --- | --- |
| **`0`** | Operación aceptada (incluida una espera/vista previa `waiting` con recibo) | JSON válido en `stdout` |
| **`1`** | Error en tiempo de ejecución | JSON `{"ok":false,"error":{"code":"...","message":"..."}}` en `stderr` |
| **`2`** | Error de uso (flags inválidos, tecla desconocida, argumentos faltantes) | JSON `usage_error` o mensaje de uso en `stderr` |

- Las operaciones mutables con riesgo de red o corte aceptan **`--request-id <UUIDv7>`** para reintentos idempotentes.
- Las ediciones de catálogo y creación de PR en modo no interactivo devuelven una vista previa y un recibo para confirmar con **`--accept <RECIBO>`**.

## 2. Protocolos locales v1 y v2

La comunicación con `daemon.sock` y `holder.sock` usa tramas JSON UTF-8 con prefijo de longitud big-endian de 4 bytes (**máx. 64 KiB por trama**) tras autenticación Unix (`SO_PEERCRED`/`getpeereid`) y credencial privada de 32 bytes:

- **Protocolo v1 (`crates/protocol/src/message.rs`):** sesiones (`create`, `list`, `inspect`, `attach`, `detach`, `stop`, `resolve_pane`, `policy_probe`), concesiones de acceso al holder, topología, etiquetas, buzón/esperas, coordinación (`agent_coordination_v1`, `agent_evidence_v1`), gestión de malla y plugins.
- **Protocolo v2 (`crates/protocol/src/v2/`):** negociado en una conexión dedicada con `versions: [2, 1]` y plazos acotados (máx. 60 s por operación, 15 s por `wait_ms`). Cubre **52 capacidades**:
  - **List + Watch de recursos versionados:** `list_resources` (páginas de hasta 100 elementos, instantánea coherente de 30 s), `get_resource`, `watch` (cursores firmados con HMAC-SHA256, latido cada 15 s, hasta 64 watches simultáneos), `cancel_watch`, `apply`, `cancel`, `resolve_pane`.
  - **Patrones y trabajo gestionado:** `pattern_start/submit/output/consult/resume`, `work_ask/question/answer`.
  - **Git y Pull Requests:** `git_open/status/diff/stage/unstage/commit/commit_status/commit_cancel`, `pull_prepare/propose/links/publish/publish_status/publish_cancel`.
  - **Archivos del proyecto:** `files_open/list/find/read/save`.
  - **Conversaciones ACP:** familia `thread_*` (19 operaciones).

Puedes inspeccionar las capacidades negociadas en tu instancia con:

```bash
poimen control capabilities
poimen control list w1
```

## 3. SDK público en Rust (`poimen-sdk`)

El crate `crates/sdk` (`poimen-sdk`) no depende de GUI, PTY ni módulos privados. Expone dos superficies públicas:

### A. Clientes y ayudas tipadas
| Módulo / tipo | Qué ofrece |
| --- | --- |
| **`PoimenClient`** (`client`) | Cliente autenticado v1 con paginación automática (`collect_pages`), `resolve_pane`, topología, sesiones, buzón y esperas. |
| **`ControlClient`** (`control`) | Cliente v2 con negociación automática, propagación de plazos, validación de respuestas y fallback v1 para `resolve_pane`. |
| **`poimen_sdk::files`** | `open`, `list`, `find`, `read` y `save` sobre directorios del proyecto (ver sección siguiente). |
| **`poimen_sdk::git`** | `open`, `status`, `diff`, `change` (stage/unstage), `commit_env` y `commit` asíncrono. |
| **`poimen_sdk::pulls`** | `pull_env`, `prepare`, `propose`, `links`, `publish` y `publication`. |
| **`poimen_sdk::work`** | Modelo de lectura compartido entre CLI y TUI para ejecuciones gestionadas (`Snapshot`, `Run`, `Step`, `question`). |
| **`poimen_sdk::watch`** | Máquina de estados cliente para `List + Watch` (`View::pull`, reemplazo atómico de vista, cursores y revocación). |
| **`poimen_sdk::output`** | `OutputReader` directo contra `holder.sock` usando `WAIT_REVISION` para esperar patrones sin polling activo. |

### B. Extensibilidad de recursos (`ResourceGovernor`)
- **`poimen_sdk::policy::ResourceGovernor`:** trait público que permite inyectar una política personalizada de admisión, validación adaptativa y recuperación de memoria al componer un binario único (`poimen_cli::main_with_governor`).
- Incluye la implementación por defecto `CommunityGovernor` y el trait `HistoryStore` para almacenamiento temporal de scrollback en disco.
- Por contrato, `ReclaimAction` excluye explícitamente congelar procesos (`SIGSTOP`), ya que no devuelve RAM al sistema operativo.

## 4. API de archivos del proyecto (`poimen_sdk::files`)

El daemon ofrece acceso controlado a los archivos de un proyecto a través del protocolo v2 y `poimen_sdk::files` *(actualmente disponible vía SDK y protocolo v2; todavía no tiene subcomando CLI ni explorador de archivos en la TUI)*:

- **`open`:** registra un directorio raíz canónico (un agente gestionado solo puede abrir su propio worktree). Cada subdirectorio se abre sin seguir enlaces simbólicos (`O_NOFOLLOW`) y **nunca se sirve `.git`**.
- **`list`:** hasta 10.000 entradas paginadas (200 por página), marcando qué archivos están ignorados por Git.
- **`find`:** búsqueda por nombre (`git ls-files` dentro de repos, o recorrido acotado fuera de repos; excluye archivos ignorados por Git).
- **`read`:** lectura paginada de hasta **4 MiB** con detección de binarios y huella `version` (SHA-256). **Los paneles de agentes no pueden leer archivos ignorados por Git** (como `.env`) mediante esta API.
- **`save` (solo operador):** reemplaza un archivo existente (hasta 4 MiB) exigiendo la huella `version` obtenida con `read` (responde `conflict` si cambió). Escribe a un temporal privado en la misma carpeta preservando permisos/dueño y renombra atómicamente (rechaza archivos de solo lectura, enlaces simbólicos o múltiples hardlinks; si el daemon cae durante el guardado puede quedar un `.poimen-save-*.tmp` borrable).

---

**Siguientes pasos** · [Arquitectura y seguridad](https://github.com/poimEngine/poimen/wiki/Arquitectura-y-seguridad) · [Referencia completa de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos) · [Documentación del protocolo en el repositorio](https://github.com/poimEngine/poimen/blob/main/docs/protocol/schema/README.md)
