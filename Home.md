# Poimen · Guía de la terminal

Poimen te permite abrir varias terminales, dejar procesos en marcha y volver a ellos desde la interfaz de texto (TUI) o la línea de comandos (CLI). También puedes iniciar agentes con un rol, consultar su buzón y esperar un resultado sin mantener la interfaz abierta.

**Primera prueba.** Si ya compilaste Poimen, ejecuta `poimen tui`. Escribe `echo $$` para ver el PID de la shell. Pulsa `Ctrl-b` y después `d`. Vuelve a abrir `poimen tui` y repite `echo $$` en el mismo panel. Mientras la shell y el proceso que conserva la terminal sigan vivos, verás el mismo PID.

| Quiero… | Guía |
| --- | --- |
| Compilar Poimen y dejar una shell abierta | [Primeros pasos](https://github.com/poimEngine/poimen/wiki/Primeros-pasos) |
| Dividir la pantalla, alternar pestañas y desconectarme | [Teclado y paneles](https://github.com/poimEngine/poimen/wiki/Teclado-y-paneles) |
| Controlar sesiones y esperar salida desde un script | [CLI y sesiones](https://github.com/poimEngine/poimen/wiki/CLI-y-sesiones) |
| Crear un rol, preparar una skill o lanzar un equipo | [Roles, skills y patrones](https://github.com/poimEngine/poimen/wiki/Roles-skills-y-patrones) |
| Probar el buzón con dos shells, sin llamar a un modelo | [Agentes y mensajes](https://github.com/poimEngine/poimen/wiki/Agentes-y-mensajes) |
| Cambiar el tema, los límites y los atajos | [Configuración con TOML y Lua](https://github.com/poimEngine/poimen/wiki/Configuracion) |
| Consultar memoria y acceder a otra máquina | [Equipos y recursos](https://github.com/poimEngine/poimen/wiki/Equipos-y-recursos) |
| Recuperar una sesión o investigar un fallo | [Diagnóstico](https://github.com/poimEngine/poimen/wiki/Diagnostico) |
| Probar los PR en revisión y leer las mediciones | [Validar M0](https://github.com/poimEngine/poimen/wiki/Validar-M0) |

## Qué mantiene viva la sesión

```mermaid
flowchart LR
  T["TUI"] --> D["Daemon local"]
  C["CLI"] --> D
  D --> H["Holder de sesión"]
  H --> P["Shell o agente en PTY"]
  D --> B["SQLite · mensajes y esperas"]
```

El daemon coordina las sesiones. Cada sesión tiene un proceso propio, el *holder*, que mantiene el pseudoterminal (PTY) y el estado de pantalla. Desconectar un cliente conserva el trabajo. Terminar la shell, perder el holder o reiniciar el equipo tiene efectos diferentes.

**Alcance de esta guía.** Revisada el 21 de diciembre de 2026 sobre [`953d5d6`](https://github.com/poimEngine/poimen/tree/953d5d69a37ba40f1e9c9f3bf38b865739774f6e) en Linux x86-64. La versión comprobada usa TOML y configuración Lua de usuario. Para conexiones remotas abre SSH sobre una red privada existente. La [carga de plugins](https://github.com/poimEngine/poimen/milestone/16), la creación de túneles y el reparto automático entre equipos quedan fuera de esta versión.

[Ver el código](https://github.com/poimEngine/poimen) · [Manual del repositorio](https://github.com/poimEngine/poimen/blob/main/docs/manual/README.md) · [Informar de un problema](https://github.com/poimEngine/poimen/issues/new)
