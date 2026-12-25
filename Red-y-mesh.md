# Red entre equipos (`poimen mesh`)

Poimen incluye una **red P2P cifrada de extremo a extremo** (experimental) para enlazar tus propios ordenadores sin necesidad de configurar IPs públicas, DNS ni VPN externas. Permite:

- Ver el estado en vivo de tu flota (`poimen mesh fleet` y modal `:hosts` / `M` en la TUI): ruta (`direct` o `relay`), latencia, sesiones abiertas y memoria libre.
- Conceder observación de recursos (`mesh grant`), observación o escritura de **terminales remotas** (`mesh terminal`, `:remote` y barra lateral de la TUI), y **túneles SSH por identidad de máquina** (`mesh ssh`).
- Revocar permisos en caliente: las terminales y túneles abiertos se cortan en fracciones de segundo.

```mermaid
flowchart LR
    subgraph A["Equipo A (Autoridad)"]
        DA["poimen daemon"] <--> NA["poimen-net<br/>Iroh QUIC + TLS 1.3"]
    end
    subgraph B["Equipo B (Miembro)"]
        DB["poimen daemon"] <--> NB["poimen-net<br/>Iroh QUIC + TLS 1.3"]
    end
    NA <-->|"Directo (LAN / NAT hole punching)"| NB
    NA -. "Si hay NAT estricto" .-> R["Tu propio iroh-relay<br/>(solo reenvía tráfico cifrado)"]
    R -.-> NB
```

## Principios de diseño y privacidad

- **Apagada por defecto:** sin `[mesh] enabled = true` no se arranca `poimen-net`, no se crea clave y el coste de memoria en `poimen` es **cero**.
- **Binario separado (`poimen-net`):** el binario `poimen` no enlaza código de red. El daemon arranca `poimen-net` como proceso hijo solo si activas la malla, y lo reinicia automáticamente (con backoff de 2 s a 60 s) si falla.
- **Sin DHT, sin descubrimiento público y sin relay público integrado:** las direcciones solo viajan en invitaciones y entre miembros ya autorizados.
- **Cifrado y lista cerrada:** todo va sobre **QUIC + TLS 1.3** entre claves públicas Ed25519 (`mesh.key`, modo `0600`). Cualquier equipo fuera de la lista es rechazado justo tras el saludo (con protección anti-flood mediante QUIC `Retry` sin estado y límites por origen y globales).
- **Ser miembro ≠ tener permiso:** entrar en la red solo permite conectar. Cada capacidad (**recursos**, **terminales** y **SSH**) requiere una concesión explícita del operador local.

---

## Guía paso a paso: conectar equipo A y equipo B

En este ejemplo **A** será la autoridad de la red (donde viven las terminales) y **B** el equipo que se conecta.

### 0. Comprobar requisitos
En **ambos equipos** necesitas `poimen` y `poimen-net` en la misma carpeta (o `poimen-net` en el `PATH`). Compílalo con:
```bash
cargo +1.96.1 build --release --locked --bin poimen --bin poimen-net
```
Si ambos equipos están en la misma red local (o se alcanzan directamente), no hace falta relay. Si hay NAT estricto o cortafuegos, monta primero tu [relay propio](#montar-tu-propio-relay-iroh-relay).

### 1. Encender la red en A y en B

```bash
poimen mesh enable
# O si usas tu propio relay:
poimen mesh enable --relay https://relay.ejemplo.com
```

Reinicia el daemon en ambos equipos para que lea `[mesh] enabled = true` (tus terminales siguen vivas en sus `holder`). Comprueba el identificador (clave pública de 64 caracteres hexadecimales) de cada equipo:

```bash
poimen mesh id
poimen mesh doctor
```

### 2. Crear la red en A

```bash
poimen mesh create casa
poimen mesh members
```

**A** pasa a ser la **autoridad**: es el único equipo que puede invitar o dar de baja miembros, firmando la lista de membresía con una época (`epoch`) estrictamente creciente.

### 3. Añadir a B (dos opciones)

#### Opción A: emparejar sin conocer el ID de B (`pair` + código de 6 dígitos)
```bash
# 1. En A (genera una invitación de un solo uso válida 15 minutos):
poimen mesh pair

# 2. En B (pega la línea poimen-invite-1:... entregada por un canal tuyo):
poimen mesh join poimen-invite-1:...
# B muestra un código de 6 dígitos (ej. 482-913) y espera aprobación.

# 3. En A (comprueba que el código coincide con el que ves en B):
poimen mesh pending
poimen mesh approve 482-913    # o `poimen mesh deny 482-913` si no coincide
```
*(También puedes aprobar o denegar desde el modal `:hosts` / `M` en la TUI: pulsa `a` y luego `y` para aprobar, o `d` para denegar.)*

#### Opción B: invitación directa cuando ya conoces el ID de B
```bash
# En A:
poimen mesh invite <id-de-B>
# En B:
poimen mesh join poimen-invite-1:... --wait 30
```
Entra sin aprobación adicional porque la invitación está vinculada criptográficamente a esa clave concreta.

### 4. Comprobar la flota (`mesh fleet` y `mesh doctor`)

```bash
poimen mesh fleet
poimen mesh fleet --json
```

Cada miembro envía cada 15 segundos una señal con su número de sesiones y memoria libre/total (nunca contenido de terminales ni archivos). Estados de presencia: `online` (< 75 s), `unknown` (75–300 s), `offline` (≥ 300 s). Si algo falla, ejecuta **`poimen mesh doctor`**: revisa paso a paso binario, configuración, relays, daemon, red y cada par indicando el comando exacto para corregirlo.

![Salida real de poimen mesh: create, pair, pending, approve, grants, fleet, sessions y doctor](images/cli-mesh-workflow.png)

---

## Conceder permisos y usar terminales remotas

Solo el operador externo puede conceder o revocar permisos (los paneles de agentes tienen estos comandos bloqueados).

### 1. Recursos (lectura de List + Watch)
```bash
# En A: permite a B observar recursos del workspace w1 (por defecto todo salvo Session)
poimen mesh grant <id-de-B> w1
poimen mesh grant <id-de-B> w1 --kind Task --kind Run --kind Session
```

### 2. Terminales remotas (observar o escribir)
```bash
# En A: concede acceso a terminales de w1 (observe | write | off)
poimen mesh terminals <id-de-B> w1 observe
poimen mesh terminals <id-de-B> w1 write

# En B: lista qué terminales puede abrir en A y conéctate
poimen mesh sessions <id-de-A>
poimen mesh terminal <id-de-A> s1            # solo observar (Ctrl-] para salir)
poimen mesh terminal <id-de-A> s1 --write    # observar y escribir (Ctrl-] para salir)
```

- Un par puede tener hasta **4 terminales abiertas simultáneamente** en el mismo host.
- En modo `observe`, el cliente nunca puede escribir ni redimensionar la terminal remota.
- **En la TUI de B:**
  - En la barra lateral **Workspaces** aparece una sección `@ID (n)` por cada equipo `online` con sus terminales compartidas (`[RO]` o `[RW]`, refrescada cada 5 s). Pulsa `Enter` (o haz clic) para abrirla en el modal remoto (`Ctrl-\` sale sin cerrar la terminal remota).
  - También puedes abrirla directamente desde la paleta con **`:remote <prefijo-de-id> <sesión> [write]`**.
  - En el modal `:hosts` (`M`), pulsa **`m`** para mostrar u ocultar los equipos remotos en la barra lateral.

![Modal :hosts mostrando la flota de poimen mesh online y directa](images/tui-hosts-mesh.png)

![Terminal remota de Equipo A abierta dentro de la TUI de Equipo B con :remote](images/tui-remote-terminal.png)

### 3. Túnel SSH sobre Iroh (`poimen mesh ssh`)

Permite acceder al `sshd` local de A usando tu cliente `ssh`, tus claves y tu `known_hosts`, **sin conocer ni exponer la IP de A**. Es un túnel estricto hacia `127.0.0.1:<ssh_port>`, nunca un proxy arbitrario.

1. En **A**, configura el puerto del `sshd` local en `~/.config/poimen/config.toml` y reinicia el daemon:
   ```toml
   [mesh]
   enabled = true
   ssh_port = 22
   ```
2. En **A**, autoriza el túnel para B:
   ```bash
   poimen mesh ssh <id-de-B> on
   ```
3. Desde **B**, conéctate usando la identidad de A (hasta 2 túneles simultáneos por par):
   ```bash
   poimen mesh ssh <id-de-A> usuario
   poimen mesh ssh <id-de-A> usuario hostname
   ```
   Poimen invoca tu `ssh` del sistema con `ProxyCommand` (`poimen mesh ssh-proxy`) y `HostKeyAlias=poimen-<12-hex>`, de modo que la huella del servidor queda fijada a la identidad criptográfica de la máquina, no a una dirección IP cambiante.

### 4. Consultar concesiones, revocar y dar de baja

```bash
poimen mesh grants                 # ver concesiones de recursos, terminales y SSH
poimen mesh revoke <id-de-B> w1    # revocar permisos de un workspace
poimen mesh revoke <id-de-B>       # revocar todo (recursos, terminales y SSH)
poimen mesh remove <id-de-B>       # solo autoridad: baja definitiva (necesitaría una nueva clave para volver)
poimen mesh disable                # apagar la red en este equipo
```

Al revocar un permiso (`terminals ... off`, `ssh ... off` o `revoke`), el daemon corta las sesiones o túneles abiertos de ese equipo en menos de un segundo.

---

## Montar tu propio relay (`iroh-relay`)

Cuando dos equipos están tras NAT o cortafuegos y no pueden establecer conexión directa, un **relay** les ayuda a encontrarse y reenvía paquetes ya cifrados de extremo a extremo. El relay ve IPs, IDs y volumen de tráfico, **nunca el contenido**.

> El relay público de n0 es solo para pruebas y el daemon avisa al arrancar si lo utilizas. Para uso real monta tu propio relay en cualquier VPS pequeño con IP pública y dominio.

1. Genera la configuración con la lista blanca (`allowlist`) de tus equipos:
   ```bash
   poimen mesh relay --host relay.ejemplo.com --contact tu-correo@ejemplo.com > relay.toml
   ```
2. En el VPS, instala y arranca `iroh-relay` (abre **TCP 80**, **TCP 443** y **UDP 7842** en el cortafuegos):
   ```bash
   cargo install iroh-relay --version =1.7.0 --features server
   iroh-relay --config-path relay.toml
   ```
   Asegúrate de mantener `[access] allowlist` con los IDs (`poimen mesh id`) de tus equipos para que terceros no usen tu ancho de banda.
3. Configura el relay en cada equipo y reinicia el daemon:
   ```bash
   poimen mesh enable --relay https://relay.ejemplo.com
   ```

Cada miembro anuncia sus relays y direcciones a los demás cada minuto (hasta 4 relays y 8 direcciones), así que al cambiar de relay sus pares lo encuentran automáticamente.

---

**Siguientes pasos** · [Acceso por SSH y WireGuard](https://github.com/poimEngine/poimen/wiki/Equipos-remotos) · [Arquitectura y seguridad](https://github.com/poimEngine/poimen/wiki/Arquitectura-y-seguridad) · [Referencia completa de la CLI](https://github.com/poimEngine/poimen/wiki/Comandos)
