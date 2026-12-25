# Instalar Poimen

Esta guía cubre **Linux x86-64 (glibc)** y **macOS arm64**. Todavía no hay instalador ni binarios firmados, y macOS en Intel no se ha probado. Puedes usar Poimen inmediatamente con tus shells locales y con el simulador de agentes integrado sin necesidad de ninguna cuenta de IA.

## Requisitos previos

- **Git**
- **Rustup** con la toolchain fijada por el repositorio (`1.96.1`)
- **Compilador C y herramientas de compilación** (en macOS: `xcode-select --install`; en Linux: `build-essential` / `gcc` / `cc`)
- **Opcional, según lo que vayas a usar:**
  - CLI de GitHub (`gh`) autenticada con `gh auth login` si vas a usar [`poimen pr`](https://github.com/poimEngine/poimen/wiki/Pull-requests).
  - CLIs de proveedores de IA (`claude`, `codex`, `agy` o un adaptador ACP) si vas a trabajar con modelos reales.
  - `jq` para filtrar la salida JSON en scripts.

## Compilar desde el código fuente

Poimen produce **dos binarios**:

| Binario | Qué contiene | Cuándo hace falta |
| --- | --- | --- |
| `poimen` | TUI, CLI, daemon local, holder de terminales, servidor MCP y host de plugins | **Siempre** |
| `poimen-net` | Ayudante de red P2P (`iroh` QUIC + TLS 1.3) | Solo si vas a usar la [red entre equipos (`poimen mesh`)](https://github.com/poimEngine/poimen/wiki/Red-y-mesh) |

Separar `poimen-net` evita cargar el código de red en cada sesión local: si no enciendes la malla, el coste de memoria de red es cero.

```bash
git clone https://github.com/poimEngine/poimen.git
cd poimen

# Solo uso local (terminal, agentes, Git, PRs, plugins):
cargo +1.96.1 build --release --locked --bin poimen

# O incluyendo también el ayudante de red entre máquinas:
cargo +1.96.1 build --release --locked --bin poimen --bin poimen-net
```

Si `rustup` indica que falta la versión de Rust, instálala y repite el comando:

```bash
rustup toolchain install 1.96.1 --profile minimal
```

> La primera compilación en `--release` tarda unos minutos porque aplica LTO completo (`lto = "fat"`, `codegen-units = 1`) para reducir la memoria residente que mapea cada sesión `holder`. Para desarrollo rápido puedes compilar sin `--release`.

## Instalar en tu `PATH`

Coloca `poimen` (y `poimen-net` si lo compilaste) en el mismo directorio de tu `PATH`. El daemon busca `poimen-net` primero junto al binario `poimen` y después en el `PATH`.

```bash
mkdir -p "$HOME/.local/bin"
install -m 755 target/release/poimen "$HOME/.local/bin/poimen"
# Si compilaste poimen-net:
install -m 755 target/release/poimen-net "$HOME/.local/bin/poimen-net"
```

Si `~/.local/bin` aún no está en tu `PATH`, añade esta línea al archivo de inicio de tu shell (`~/.bashrc`, `~/.zshrc`, etc.):

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Comprueba la instalación:

```bash
command -v poimen
poimen --version
poimen --help
```

## Probar una instancia aislada sin tocar tu entorno habitual

Si quieres evaluar Poimen sin escribir en `~/.config/poimen` ni `~/.local/state/poimen`, usa directorios temporales privados:

```bash
prueba=$(mktemp -d)
chmod 700 "$prueba"
export XDG_RUNTIME_DIR="$prueba/run"
export XDG_STATE_HOME="$prueba/state"
export XDG_CONFIG_HOME="$prueba/config"
unset POIMEN_RUNTIME_DIR POIMEN_SOCKET
poimen tui
```

## Actualizar una instalación anterior

1. Guarda tu trabajo y termina las sesiones abiertas si vienes de una versión anterior a la autenticación local de sockets o a cambios incompatibles en el `holder`.
2. Detén el daemon anterior, pero **conserva su directorio de estado y ejecución** hasta confirmar que la nueva versión migró correctamente `state.db` y `topology.json`.
3. Reemplaza `poimen` (y `poimen-net` si lo usas) al mismo tiempo para mantener la misma versión en cliente, daemon y holders nuevos.
4. Comprueba el estado con `poimen list` y `poimen config check`.

> Si algún cambio en `init.lua` o en un plugin impide arrancar el daemon tras actualizar, inícialo en modo seguro con `poimen --safe-mode daemon` y desactiva el plugin problemático.

**Siguiente paso** · [Tu primera sesión](https://github.com/poimEngine/poimen/wiki/Primera-sesion) · [Archivos y directorios](https://github.com/poimEngine/poimen/wiki/Archivos)
