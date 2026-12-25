# Acceso por SSH y WireGuard

Poimen ofrece **dos formas** de trabajar con otras máquinas desde tu portátil o estación de trabajo:

1. **Red P2P integrada (`poimen mesh` + `poimen-net`):** enlaza máquinas sin configurar IPs ni VPN, muestra la flota en vivo, abre terminales remotas en `:remote` o la barra lateral y ofrece túneles SSH por identidad. Consulta la guía completa en **[Red entre equipos (`poimen mesh`)](https://github.com/poimEngine/poimen/wiki/Red-y-mesh)**.
2. **Equipos estáticos por SSH en red privada (`[machines.<nombre>]`):** la vía clásica que cubre esta página, ideal si ya tienes una red privada (como WireGuard o Tailscale/LAN) y quieres abrir la TUI completa del equipo remoto en una pestaña dedicada.

Cada máquina sigue siendo autónoma: sus sesiones, memoria y buzón viven en el equipo donde los iniciaste.

## 1. Preparar el acceso

1. Instala `poimen` en ambos equipos y comprueba `poimen --version` en el equipo remoto.
2. Configura tu red privada (por ejemplo WireGuard) fuera de Poimen.
3. Comprueba que puedes iniciar sesión por SSH (`ssh dev@10.8.0.2`) y verifica la huella del servidor.

## 2. Declarar el equipo en tu configuración de usuario

En `~/.config/poimen/config.toml` del equipo de origen (solo ámbito de usuario; `.poimen/config.toml` de un proyecto rechaza `[machines]`):

```toml
[machines.taller]
address = "10.8.0.2"           # solo IPs privadas (RFC1918, CGNAT 100.64/10, ULA fc00::/7 o loopback); rechaza IPs públicas
user = "dev"
port = 22
role = "spoke"                 # "hub" | "spoke"
wireguard_iface = "wg0"        # opcional: nombre de la interfaz existente (el túnel se gestiona fuera de Poimen)
remote_poimen_bin = "poimen"   # opcional: ruta si está fuera del PATH remoto, p. ej. "/opt/bin/poimen"
```

Reglas de validación de seguridad:
- `address` rechaza direcciones IP públicas.
- `user`, `wireguard_iface` y los segmentos de `remote_poimen_bin` solo admiten caracteres ASCII seguros (sin espacios, sin guion inicial y sin expresiones de shell). Poimen pasa el usuario con `-l` y separa opciones con `--` antes de la IP para evitar inyección de argumentos en `ssh`.

Valida y comprueba el estado de conexión:

```bash
poimen config check
poimen machine list
```

## 3. Abrir el equipo desde la TUI (`:hosts`)

1. Recarga la configuración en la TUI con `Ctrl-b r`.
2. Abre el modal **Hosts** pulsando **`M`** en `NAV`, **`Espacio m`** o **`:hosts`** (`:machines` / `:wg`).
3. Verás arriba tus equipos estáticos (`local` + `[machines.*]`) y debajo las secciones de tu red `poimen mesh` (`NETWORK` y `WAITING TO JOIN`).
4. Selecciona `taller` con `j`/`k` y pulsa **`Enter`** (o haz clic) para abrir `ssh -t ... poimen tui` en una pestaña dedicada.

![Modal :hosts con máquinas WireGuard estáticas y la sección NETWORK de poimen mesh](images/tui-hosts-mesh.png)

| Indicador | Significado |
| --- | --- |
| `[online]` | El puerto SSH respondió (SSH todavía autenticará tu clave/usuario). |
| `[offline]` | El puerto no respondió; revisa tu túnel VPN, la IP privada y el servicio `sshd`. |
| `[unknown]` | Sin medición disponible. |

Dentro de la TUI remota puedes usar `:tasks`, trabajar en sus paneles y pulsar `Ctrl-b d` para desconectarte dejando las sesiones remotas en marcha.

---

**Siguientes pasos** · [Red entre equipos (`poimen mesh`)](https://github.com/poimEngine/poimen/wiki/Red-y-mesh) · [Procesos, memoria y validación](https://github.com/poimEngine/poimen/wiki/Tareas) · [Configuración (TOML y Lua)](https://github.com/poimEngine/poimen/wiki/Configuracion)
