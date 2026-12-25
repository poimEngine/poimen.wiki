# Instalar Poimen

Esta guía cubre Linux x86-64 con glibc y macOS arm64. En macOS, las herramientas de compilación se instalan con `xcode-select --install`. No hay instalador ni versión firmada, y no se ha probado en Mac con Intel. Necesitas Git, un compilador C, las herramientas habituales de compilación y Rustup. Puedes usar Poimen con una shell sin instalar un proveedor de IA.

## Compilar

```bash
git clone https://github.com/poimEngine/poimen.git
cd poimen
cargo +1.96.1 build --release --locked --bin poimen
```

Si Rustup indica que falta la versión de Rust, instálala con `rustup toolchain install 1.96.1 --profile minimal` y repite la compilación.

## Abrir la interfaz

```bash
./target/release/poimen tui
```

Para salir sin detener la shell, pulsa `Ctrl-b` y después `d`.

## Usarlo desde cualquier carpeta

Desde la raíz del repositorio, copia el ejecutable a tu carpeta de programas. Si ya tienes una instalación, conserva su binario antes de reemplazarlo.

```bash
mkdir -p "$HOME/.local/bin"
install -m 755 target/release/poimen "$HOME/.local/bin/poimen"
export PATH="$HOME/.local/bin:$PATH"
command -v poimen
poimen --help
```

Si esa carpeta aún no forma parte de tu `PATH`, añade la línea `export` al archivo de inicio de tu shell. El mismo ejecutable ofrece la interfaz, la CLI y los procesos locales que mantienen las sesiones.

## Actualizar una instalación anterior

Guarda el trabajo y termina las sesiones que utilicen una versión anterior a la autenticación local. Detén el daemon anterior y conserva su directorio de ejecución hasta que la nueva versión haya trasladado el buzón y los identificadores. Consulta [dónde guarda Poimen los datos](https://github.com/poimEngine/poimen/wiki/Archivos).

**Siguiente paso** · [Tu primera sesión](https://github.com/poimEngine/poimen/wiki/Primera-sesion)
