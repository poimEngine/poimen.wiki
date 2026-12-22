# Mensajes y esperas

Los participantes de un mismo espacio pueden enviarse encargos, confirmar que los han procesado y comunicar el resultado. Una **espera** mantiene visible una dependencia mientras el emisor continúa trabajando.

## Preparar dos participantes

Si ya tienes agentes en el espacio, sustituye los nombres del ejemplo por los suyos. También puedes usar dos shells normales para conversar sin llamar a un modelo. Con el daemon activo, busca el ID del espacio con `poimen workspace list`. Aquí usaremos `w1`.

```bash
poimen agent start --name guia --workspace w1 -- sh
poimen agent start --name revision --workspace w1 -- sh
poimen agent list --workspace w1
```

Abre ambas sesiones en la TUI o con `poimen attach`. Ejecuta las órdenes siguientes **dentro del panel que lleva el nombre indicado**. La identidad proviene de esa sesión.

## Desde el panel de guia

```bash
poimen agent whoami
poimen agent register-wait --await revision --reason "Confirmar la carpeta de trabajo"
poimen agent send --to revision --kind brief "Indica tu carpeta de trabajo"
```

Guarda el ID de la espera. Si omites `--to`, el mensaje se difunde al espacio de trabajo.

## Desde el panel de revision

```bash
poimen agent inbox --current --unread
pwd
```

Lee el encargo. Sustituye `m1` por su ID y comunica el resultado. Antes de compartir la ruta, comprueba que no contenga información privada.

```bash
poimen agent ack m1 --current
poimen agent send --to guia --kind deliverable "Trabajo en $(pwd)"
```

## De vuelta en guia

Lee la respuesta con `poimen agent inbox --current --unread`. Si resuelve el encargo, usa el ID de la respuesta en lugar de `m2` y el de tu espera en lugar de `wait1`.

```bash
poimen agent ack m2 --current
poimen agent resolve-wait wait1 --summary "Carpeta confirmada"
poimen agent waits --workspace w1
```

`ack` marca un mensaje como procesado. `resolve-wait` registra la conclusión del trabajo. Busca el estado `resolved`. Un mensaje enviado al buzón requiere que el destinatario lo consulte. Si necesitas escribir directamente en el proceso interactivo, la orden correspondiente es `poimen agent prompt`.

[Iniciar un agente](https://github.com/poimEngine/poimen/wiki/Agentes) · [Resolver problemas del buzón](https://github.com/poimEngine/poimen/wiki/Preguntas-frecuentes)
