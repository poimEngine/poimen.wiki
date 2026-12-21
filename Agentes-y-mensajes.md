# Agentes y mensajes

Esta práctica usa dos procesos `sh` como participantes. Puedes comprobar cómo se comunica un equipo sin instalar un proveedor de IA ni realizar llamadas a un modelo.

## 1. Crear los participantes

Arranca una sesión como en [CLI y sesiones](https://github.com/poimEngine/poimen/wiki/CLI-y-sesiones). Desde una terminal externa comprueba el espacio de trabajo disponible. Aquí se usa `w1`.

```bash
poimen agent start --name guia --workspace w1 -- sh
poimen agent start --name pruebas --workspace w1 -- sh
poimen agent list --workspace w1
```

Anota los valores de `session` y `pane` que devuelve cada orden. Abre ambos paneles desde la TUI o usa `poimen attach` con el ID de cada sesión desde dos terminales. Las órdenes siguientes deben ejecutarse **dentro del panel indicado**. La shell debe encontrar `poimen` en el `PATH`.

## 2. Pedir una comprobación desde `guia`

```bash
poimen agent whoami
poimen agent register-wait --await pruebas --reason "Comprobar el directorio"
poimen agent send --to pruebas --kind brief "Confirma el directorio de trabajo"
```

`whoami` muestra la identidad, los compañeros, el buzón y las esperas. Guarda el campo `wait.id`, por ejemplo `wait1`. La orden de registro devuelve el control a la shell. Registrar una espera antes del envío permite identificar el trabajo pendiente desde el principio.

## 3. Contestar desde `pruebas`

```bash
poimen agent inbox --current --unread
pwd
```

Tras verificar la salida, sustituye `m1` por el identificador real del encargo.

```bash
poimen agent ack m1 --current
poimen agent send --to guia --kind deliverable "Directorio comprobado"
```

La práctica confirma el hecho de la comprobación. En un trabajo real incluye el resultado y la evidencia que el destinatario necesita. Nunca envíes credenciales.

## 4. Cerrar el ciclo desde `guia`

```bash
poimen agent inbox --current --unread
poimen agent ack m2 --current
poimen agent resolve-wait wait1 --summary "Directorio comprobado"
poimen agent waits --workspace w1
```

Usa el ID del mensaje de respuesta en vez de `m2` y el de tu espera en vez de `wait1`. Comprueba `"status": "resolved"`. El acuse marca un mensaje como procesado. Resolver una espera registra la conclusión del trabajo y exige comprobar primero la respuesta.

```mermaid
sequenceDiagram
    participant G as guia
    participant D as Daemon local
    participant P as pruebas
    G->>D: Registrar espera y enviar brief
    P->>D: Consultar el buzón
    D-->>P: Encargo con ID
    P->>D: Confirmar lectura y enviar resultado
    G->>D: Leer y confirmar la respuesta
    G->>D: Resolver la espera
    D-->>G: Estado resolved
```

Al terminar puedes escribir `exit` en cada shell de prueba. En un trabajo real, `agent send` deposita un mensaje en el buzón y `agent prompt` dirige texto al proceso interactivo. La lectura del buzón depende del participante. Omitir `--to` en `send` difunde el mensaje al espacio de trabajo.

[Preparar roles y skills](https://github.com/poimEngine/poimen/wiki/Roles-skills-y-patrones) · [Investigar una espera](https://github.com/poimEngine/poimen/wiki/Diagnostico)
