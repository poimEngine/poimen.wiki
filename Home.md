# Wiki de Poimen

**Poimen** es un entorno de ejecución persistente en Rust para shells y agentes de código, diseñado para trabajar primero en local y escalar cuando lo necesitas a múltiples agentes y múltiples máquinas.

A diferencia de un multiplexor de terminal clásico, Poimen combina en una sola herramienta:

- **Terminales persistentes (`holder` + `daemon`):** tus shells, servidores y agentes siguen ejecutándose aunque cierres la interfaz (`Ctrl-b d`), pierdas la conexión o reinicies el daemon.
- **TUI interactiva guiada por teclado y ratón (`poimen tui`):** explorador de espacios/pestañas/paneles tipo Neo-tree, acordes `<Space>` estilo LazyVim, paleta `:`, vistas de Git, procesos/memoria, roles, skills, patrones, plugins, equipos remotos y chat con agentes.
- **Dos formas de trabajar con agentes de IA:**
  - **Conversaciones estructuradas por ACP (`:chat` y `poimen thread`):** chat persistente sin terminal, con cola de mensajes, correcciones en vivo (`steer`), tarjetas de permisos y preguntas con formulario.
  - **Agentes en terminal (`poimen spawn` y `:spawn`):** agentes en paneles PTY aislados, con worktrees de Git propios, roles, skills, buzón durable de mensajes, servidor MCP local y flujos DAG verificables.
- **Control Git y Pull Requests:** revisión de diffs, stage/unstage y commits asíncronos desde la TUI, además de borradores y publicación de Pull Requests en GitHub (`poimen pr`).
- **Red cifrada entre equipos (`poimen mesh`):** enlaza tus máquinas directamente o mediante tu propio relay (`poimen-net` con Iroh QUIC + TLS 1.3), comparte terminales en modo lectura o escritura y abre túneles SSH por identidad de máquina sin exponer puertos.
- **Personalización y extensibilidad:** configuración en TOML y Lua (`config.toml` + `init.lua`), plugins locales aislados en Lua, CLI JSON estricta para scripts y SDK público en Rust (`poimen-sdk`).

**[Instalar Poimen](https://github.com/poimEngine/poimen/wiki/Instalar-Poimen) · [Tu primera sesión](https://github.com/poimEngine/poimen/wiki/Primera-sesion) · [Ejemplos de uso](https://github.com/poimEngine/poimen/wiki/Ejemplos-de-uso) · [Atajos de teclado](https://github.com/poimEngine/poimen/wiki/Atajos) · [Referencia de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos)**

![Poimen TUI con árbol de workspaces, paneles divididos y panel de agentes en vivo](images/tui-principal.png)

---

## Cómo encajan las piezas

```mermaid
flowchart TB
    subgraph Clientes["Clientes locales"]
        TUI["poimen tui<br/>Interfaz interactiva"]
        CLI["poimen ...<br/>CLI texto y JSON"]
        MCP["poimen mcp<br/>Servidor MCP stdio"]
        SDK["poimen-sdk<br/>Clientes Rust / poimen-app"]
    end

    TUI --> D
    CLI --> D
    MCP --> D
    SDK --> D

    subgraph Local["Equipo local (un daemon por usuario)"]
        D["poimen daemon<br/>Control, permisos, Git, PRs, Threads"]
        DB[("SQLite WAL + topology.json<br/>Estado, buzón, hilos, recursos")]
        H["poimen holder (uno por sesión)<br/>PTY + pantalla VT o pipes ACP"]
        PL["poimen plugin-host<br/>Plugins Lua aprobados"]
        D <--> DB
        D <--> H
        D <--> PL
    end

    D <--> NET["poimen-net (opcional)<br/>Malla Iroh QUIC + TLS 1.3"]
    NET <--> OTROS["Otros equipos de tu red<br/>o tu propio iroh-relay"]
```

- **`poimen` no incluye interfaz gráfica de escritorio** (esa vive aparte en `poimen-app`).
- **El código de red vive en un binario separado (`poimen-net`):** si no activas `[mesh]`, no consume memoria ni abre puertos.
- **Cada terminal vive en su propio `holder`:** cerrar la TUI o reiniciar el daemon no mata tus procesos ni borra sus pantallas.

---

## Qué puedes hacer con Poimen hoy

| Área | Qué ofrece | Dónde aprender más |
| --- | --- | --- |
| **Terminal persistente** | Espacios de trabajo, pestañas, splits verticales/horizontales, zoom, reconexión y nombres personalizados | [Espacios, pestañas y paneles](https://github.com/poimEngine/poimen/wiki/Espacios-y-paneles) · [Sesiones persistentes](https://github.com/poimEngine/poimen/wiki/Sesiones) |
| **Memoria y compilaciones** | Monitor de procesos/RAM (`:tasks`), admisión de sesiones por memoria, soporte LowMem y cola compartida `poimen validate` | [Procesos, memoria y validación](https://github.com/poimEngine/poimen/wiki/Tareas) |
| **Git y Pull Requests** | Vista de cambios agrupada por worktree (`:diff`), stage/unstage, commits asíncronos y publicación de PRs en GitHub (`poimen pr`) | [Cambios en Git](https://github.com/poimEngine/poimen/wiki/Git) · [Pull requests](https://github.com/poimEngine/poimen/wiki/Pull-requests) |
| **Chat estructurado (ACP)** | Hilos persistentes (`:chat` / `poimen thread`), modos de permiso (`deny`/`ask`/`edit`/`full`), cola, `steer` y tarjetas de aprobación | [Conversaciones ACP (hilos)](https://github.com/poimEngine/poimen/wiki/Conversaciones-y-hilos) |
| **Agentes en terminal** | Lanzamiento por rol con worktree aislado, simulador sin cuenta de IA, 8 roles y 17 skills integradas | [Proveedores y adaptadores](https://github.com/poimEngine/poimen/wiki/Proveedores) · [Agentes en terminal](https://github.com/poimEngine/poimen/wiki/Agentes) |
| **Equipos y flujos DAG** | 3 patrones clásicos, 10 plantillas de flujo con grafo y entradas/salidas tipadas, consola `:work` y preguntas al operador | [Equipos y flujos](https://github.com/poimEngine/poimen/wiki/Patrones) · [Consola de trabajo](https://github.com/poimEngine/poimen/wiki/Trabajo) |
| **Coordinación y MCP** | Buzón durable, esperas con detección de ciclos, entregas verificadas por SHA-256, delegación acotada y 14 herramientas MCP | [Mensajes y esperas](https://github.com/poimEngine/poimen/wiki/Mensajes) · [Coordinación por CLI y MCP](https://github.com/poimEngine/poimen/wiki/Coordinacion) |
| **Varios equipos** | Red P2P cifrada (`poimen mesh`), emparejamiento con código de 6 dígitos, terminales remotas (`:remote`), túnel SSH y relay propio | [Red entre equipos](https://github.com/poimEngine/poimen/wiki/Red-y-mesh) · [Acceso por SSH y WireGuard](https://github.com/poimEngine/poimen/wiki/Equipos-remotos) |
| **Personalización y SDK** | Configuración TOML + Lua en caliente (`Ctrl-b r`), plugins Lua aprobados, API de archivos y SDK público en Rust | [Configuración](https://github.com/poimEngine/poimen/wiki/Configuracion) · [Plugins](https://github.com/poimEngine/poimen/wiki/Plugins) · [SDK, archivos y protocolo](https://github.com/poimEngine/poimen/wiki/SDK-y-protocolo) |

---

## Rutas recomendadas según tu objetivo

### 1. Quiero usar Poimen como terminal persistente para mi proyecto
1. [Instalar Poimen](https://github.com/poimEngine/poimen/wiki/Instalar-Poimen)
2. [Tu primera sesión](https://github.com/poimEngine/poimen/wiki/Primera-sesion)
3. [Espacios, pestañas y paneles](https://github.com/poimEngine/poimen/wiki/Espacios-y-paneles)
4. [Cambios en Git](https://github.com/poimEngine/poimen/wiki/Git) y [Pull requests](https://github.com/poimEngine/poimen/wiki/Pull-requests)
5. [Configuración (TOML y Lua)](https://github.com/poimEngine/poimen/wiki/Configuracion)

### 2. Quiero trabajar con agentes de IA (uno o varios en paralelo)
1. [Proveedores y adaptadores](https://github.com/poimEngine/poimen/wiki/Proveedores) para elegir entre chat ACP y agentes en terminal.
2. Para chat estructurado: [Conversaciones ACP (hilos)](https://github.com/poimEngine/poimen/wiki/Conversaciones-y-hilos).
3. Para agentes en paneles con worktrees y roles: [Agentes en terminal](https://github.com/poimEngine/poimen/wiki/Agentes), [Roles y permisos](https://github.com/poimEngine/poimen/wiki/Roles) y [Skills e instrucciones](https://github.com/poimEngine/poimen/wiki/Skills).
4. Para orquestar equipos: [Equipos y flujos](https://github.com/poimEngine/poimen/wiki/Patrones), [Consola de trabajo](https://github.com/poimEngine/poimen/wiki/Trabajo) y [Coordinación por CLI y MCP](https://github.com/poimEngine/poimen/wiki/Coordinacion).

### 3. Quiero conectar varios ordenadores
1. [Red entre equipos (mesh)](https://github.com/poimEngine/poimen/wiki/Red-y-mesh) para enlazar máquinas con `poimen-net`, compartir terminales, abrir túneles SSH y montar tu propio relay.
2. [Acceso por SSH y WireGuard](https://github.com/poimEngine/poimen/wiki/Equipos-remotos) si prefieres configurar destinos SSH estáticos en una VPN existente.

### 4. Quiero automatizar con scripts o integrar otra herramienta
1. [Arquitectura y seguridad](https://github.com/poimEngine/poimen/wiki/Arquitectura-y-seguridad)
2. [Referencia completa de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos)
3. [SDK, archivos y protocolo](https://github.com/poimEngine/poimen/wiki/SDK-y-protocolo)
4. [Archivos y directorios](https://github.com/poimEngine/poimen/wiki/Archivos)
