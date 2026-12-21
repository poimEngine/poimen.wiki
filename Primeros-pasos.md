# Primeros pasos

El recorrido está probado en Linux x86-64. Necesitas Git, un entorno de compilación con compilador C y `rustup`. Trabaja con tu usuario habitual.

## Compilar desde el repositorio

```bash
git clone https://github.com/poimEngine/poimen.git
cd poimen
rustup toolchain install 1.96.1 --profile minimal
cargo +1.96.1 build --release --locked --bin poimen
export PATH="$PWD/target/release:$PATH"
poimen version
poimen --help
```

Si ya tienes el repositorio, empieza en su directorio raíz. El cambio de `PATH` afecta a esa shell y sus procesos hijos. Para reproducir exactamente la revisión de la guía puedes compilar el commit `953d5d6` en una copia separada. Conserva también `git rev-parse --short HEAD` al comunicar un error, porque el binario de esta revisión muestra `0.0.0`.

## Abrir dos paneles

1. Ejecuta `poimen tui`. Arranca el daemon si hace falta y abre una shell cuando no hay sesiones.
2. En la primera shell escribe `echo $$` y anota el PID.
3. Pulsa `Ctrl-b`, suelta las teclas y pulsa `v`. Se abre un segundo panel al lado del primero.
4. Usa `Ctrl-b o` para cambiar de panel y `Ctrl-b z` para ampliar el panel enfocado. Repite el zoom para recuperar el reparto.
5. Pulsa `Ctrl-b d`. En la terminal original ejecuta `poimen list` y vuelve a entrar con `poimen tui`.

Si los bordes no se ven bien, prueba `poimen tui --ascii`. Para ver los atajos desde la shell pulsa `Ctrl-b :`, escribe `help` y confirma con Enter.

## Separar una prueba del trabajo habitual

En una shell nueva puedes usar un directorio de ejecución temporal. Todos los comandos del ejercicio deben compartirlo.

```bash
export POIMEN_RUNTIME_DIR="$(mktemp -d)"
poimen tui
```

Al desconectarte, `poimen list` sigue consultando ese entorno. Anota la ruta para volver desde otra terminal. Antes de retirar el directorio, detén las sesiones que hayas creado y confirma que no lo esté usando el daemon. Cambiar de directorio de ejecución no cambia los ajustes de usuario.

[Siguiente · Teclado y paneles](https://github.com/poimEngine/poimen/wiki/Teclado-y-paneles)
