# Plan de confiabilidad y evolución del MDM

Estado: borrador para revisión. Fecha: 2026-12-03.
Alcance: servidor (`MDMServer`), cliente Android (`mdm-client`) y panel (`mdm-admin-panel`).

Este plan parte de la lista de riesgos técnicos y la contrasta con el código actual. Algunos riesgos ya están mitigados o dejaron de aplicar tras la migración a WebRTC, y se separan de los que siguen abiertos.

## 1. Resumen

| # | Riesgo | Estado real | Prioridad | Esfuerzo |
|---|--------|-------------|-----------|----------|
| 1 | Dependencia de WebSockets | Parcial: falta detectar conexiones muertas | Alta | Bajo (1–2 días) |
| 2 | Keyframe starvation | Obsoleto con WebRTC | Ninguna | — |
| 3 | Acoplamiento y contratos | Abierto | Alta | Medio (4–6 días) |
| 4 | Escalabilidad | Abierto, pero depende de la escala esperada | Baja hasta medir | Alto (1–2 semanas) |
| 5 | Observabilidad | Parcial | Alta | Medio (3–4 días) |

Orden recomendado: **5 y 1 juntos, luego 3, y 4 solo si hace falta.** Observabilidad primero porque permite medir los demás cambios y detectar regresiones.

## 2. Riesgo 1 — Dependencia de WebSockets

### Qué ya existe
- El cliente reconecta con backoff exponencial (`ReconnectPolicy`, con pruebas JUnit) y no reintenta ante rechazo de autenticación ni cuando otra conexión lo reemplaza.
- El servidor envía `PING` cada 30 s (`WebSocketHub.PingLoopAsync`) y el cliente responde `PONG`. OkHttp además usa `pingInterval` de 25 s.
- Existe un servicio de polling HTTP (`MdmPollingService`) como canal alterno.

### Brecha
`PingLoopAsync` envía el `PING` pero **nadie comprueba que llegue el `PONG`**. `IsAlive` solo refleja el estado del socket. Si el dispositivo pierde la red sin cerrar el TCP, el servidor lo sigue contando como online hasta que falla un envío, y puede intentar empujar comandos a una conexión muerta.

### Cambios propuestos
1. Registrar `LastPongAt` en `WebSocketConnection` (el endpoint ya recibe `PONG` en `WebSocketEndpoints.cs`, solo se ignora).
2. En el ping loop, cerrar la conexión si pasan más de 2 intervalos (60 s) sin `PONG` ni otro mensaje. El cliente ya sabe reconectar.
3. Que `PushCommandAsync` devuelva fallo si la conexión lleva más de un intervalo sin señal, para que el comando quede en cola y salga por polling.
4. Definir en el cliente cuándo el polling HTTP es el canal activo mientras el WebSocket está caído, y documentarlo (hoy es "parcial").

### Pruebas
- Prueba de unidad del hub con un socket falso que nunca responde `PONG`: la conexión debe cerrarse en ≤ 60 s.
- Prueba manual: apagar el WiFi del dispositivo de pruebas y verificar que el panel lo marca offline y que un comando enviado después se entrega al volver.

### Riesgo del cambio
Cerrar conexiones por falta de `PONG` podría desconectar dispositivos con red muy lenta. Mitigación: umbral configurable (`Mdm:WsPongTimeoutSeconds`), empezando en 90 s.

## 3. Riesgo 2 — Keyframe starvation

Describía el streaming H264 por WebSocket. Con WebRTC, libwebrtc solicita keyframes (PLI/FIR) y envía SPS/PPS dentro del flujo, por lo que ya no hay que forzar IDR a mano. La mitigación "buffer en frontend" tampoco aplica.

Lo que sí queda como pantalla negra posible es un `rtc_offer` perdido. Ya existe el botón "Renegociar" y el temporizador de negociación en el panel. **No requiere trabajo**, salvo registrar en la observabilidad (riesgo 5) cuántas veces se renegocia para detectar si es frecuente.

## 4. Riesgo 3 — Acoplamiento y contratos implícitos

### Estado
No hay versión de protocolo en el registro, el poll, los mensajes WebSocket ni los comandos. `CommandType` es un string en servidor (`MdmConstants.CommandTypes`), cliente (`CommandType.kt`) y panel (`COMMAND_TYPES` en `CommandsPage.tsx`), definido tres veces a mano. Los parámetros de cada comando son JSON libre: el servidor solo valida que sea JSON válido y tamaño acotado, y cada handler Android lo interpreta por su cuenta.

### Riesgos concretos
- Agregar o renombrar un comando exige tocar tres repos a la vez.
- Un cliente viejo recibe un comando nuevo y falla sin que el servidor lo sepa.
- Un parámetro mal formado se descubre en el dispositivo, no al enviarlo.

### Cambios propuestos (en fases, cada una desplegable por separado)
**Fase A — Versión de protocolo (sin romper nada).**
- El cliente envía `protocolVersion` y `appVersion` en el registro y en el poll; el servidor lo guarda en el dispositivo y lo muestra en el panel.
- Si falta el campo se asume versión 1. Así los clientes actuales siguen funcionando.

**Fase B — Esquema de parámetros por comando.**
- Un archivo `command-schemas/` (JSON Schema) con un esquema por comando: `SET_VOLUME` → `{level: 0–100}`, `INSTALL_APP` → `{url, packageName}`, etc.
- El servidor valida `Parameters` contra el esquema en `SendCommandValidator`. El panel usa el mismo esquema para generar el formulario y los ejemplos, en lugar de `getParamExample` a mano.
- Fuente única de la lista de comandos: el servidor la expone en `GET /api/admin/commands/catalog` y el panel deja de duplicarla.

**Fase C — Compatibilidad.**
- El servidor consulta la versión del dispositivo y rechaza con un mensaje claro un comando que el cliente no soporta, en vez de encolarlo.
- Política documentada: un cambio de contrato solo es "breaking" si sube `protocolVersion`; se mantienen N−1 versiones.

*Estado (Sprint 3):* el servidor ya rechaza con 422 `COMMAND_NOT_SUPPORTED` un comando cuyo `since` sea mayor que el protocolo declarado por el dispositivo (`CommandService.SendAsync`). Si el servidor aún no ha visto al dispositivo desde su último arranque, el comando se acepta. Hoy todos los comandos son `since = 1`, así que la regla no rechaza nada hasta que se agregue un comando de protocolo 2.

**Política de compatibilidad**
- Agregar un comando o un parámetro opcional no cambia `protocolVersion`; el comando nuevo lleva `since` igual a la versión vigente al publicarlo.
- Cambiar o quitar un comando o parámetro existente, o volver obligatorio uno opcional, es breaking: sube `protocolVersion` y el servidor sigue aceptando N−1.
- El panel no decide compatibilidad: usa el catálogo y las respuestas del servidor.
- Paso de esquemas a rechazo: poner `Mdm:CommandSchema:Mode = Enforce` (variable de entorno `Mdm__CommandSchema__Mode`) solo tras una semana de logs sin la advertencia "fuera de esquema (modo Warn)".

### Pruebas
- Pruebas de contrato en el servidor: cada esquema valida ejemplos correctos e incorrectos.
- Prueba de compatibilidad: un cliente sin `protocolVersion` registra y recibe comandos de versión 1.

### Riesgo del cambio
Un esquema demasiado estricto bloquearía parámetros que hoy funcionan. Mitigación: empezar con los esquemas en modo "advertir" (log) y pasar a "rechazar" tras una semana sin falsos positivos.

## 5. Riesgo 4 — Escalabilidad

### Estado
Todo el estado de tiempo real vive en memoria de **una** instancia: `WebSocketHub._connections`, `StreamingConnectionManager`, `ViewerTicketService._tickets` y el rate limit (`ConcurrentDictionary`; el comentario del archivo ya menciona Redis, pero no está implementado). Con dos instancias detrás de un balanceador, un viewer y su dispositivo pueden caer en instancias distintas, los tickets no se reconocen entre sí y el rate limit se duplica.

### Decisión previa necesaria
**Medir antes de construir.** Una sola instancia .NET soporta miles de WebSockets ociosos. Hacen falta dos datos: cuántos dispositivos se esperan conectados a la vez y si se requiere alta disponibilidad (más de una instancia por tolerancia a fallos). Sin esos datos, esta fase es especulativa.

### Opciones si se necesita
| Opción | Cuándo | Costo |
|--------|--------|-------|
| Escalar verticalmente y una instancia | Hasta unos miles de dispositivos | Ninguno |
| Afinidad de sesión en el balanceador + tickets y rate limit en Redis | Varias instancias, tráfico moderado | Medio |
| Backplane Redis para el hub (publicar comandos por canal `device:{id}`) | Muchas instancias | Alto |

La señalización WebRTC es punto a punto una vez negociada, así que el streaming en sí no pasa por el servidor; el cuello de botella real son las conexiones de control y el servidor TURN.

### Propuesta
Posponer hasta tener la métrica de conexiones simultáneas (riesgo 5). Entonces decidir con datos. Mientras tanto, sacar de memoria solo lo barato: `ViewerTicketService` y el rate limit detrás de interfaces para poder cambiarlos sin reescribir.

## 6. Riesgo 5 — Observabilidad

### Qué ya existe
Serilog con consola y archivo, `UseSerilogRequestLogging` y `/health`.

### Brechas
- `WebSocketEndpoints.cs` no tiene llamadas de log; el flujo de conexión, comandos y señalización es opaco.
- No hay identificador de correlación que una el comando enviado desde el panel, su entrega por WebSocket y el resultado del dispositivo.
- No hay métricas: no se sabe cuántos dispositivos están conectados en el tiempo, cuántas reconexiones hay ni la latencia de entrega.

### Cambios propuestos
1. **Logs estructurados por flujo.** Propiedades fijas en `LogContext`: `DeviceId`, `CommandId`, `CorrelationId`, `ViewerId`. Eventos: conexión/desconexión (con motivo y código), comando encolado/enviado/ejecutado/fallido, mensajes `rtc_*`, cierre por `PONG`.
2. **Correlación.** El `CommandId` viaja panel → servidor → dispositivo → resultado; se registra en cada salto. Para viewers, un `SessionId` por sesión de visualización.
3. **Métricas** con `System.Diagnostics.Metrics` (sin dependencias nuevas): conexiones activas, conexiones abiertas/cerradas por motivo, comandos por estado, latencia encolado→resultado, mensajes `rtc_*`, renegociaciones.
4. **Exportación.** Exponer en `/metrics` (Prometheus) solo si se va a usar Prometheus/Grafana; si no, volcar a los logs cada minuto. Decidir con el equipo de infraestructura.
5. **Panel.** Mostrar en Monitoreo el tiempo conectado, reconexiones recientes y latencia, en lugar de solo online/offline.
6. **Tracing distribuido (OpenTelemetry):** solo cuando existan varias instancias o servicios; hoy un `CorrelationId` en logs cubre el 90 % de la necesidad con mucho menos costo.

### Riesgo del cambio
Registrar demasiado puede exponer datos sensibles (parámetros de `SET_WIFI_CONFIG` incluyen contraseñas). Regla: nunca registrar `Parameters` completos; solo el tipo de comando, el tamaño y el resultado.

## 7. Secuencia propuesta

1. **Sprint 1 (≈1 semana): observabilidad + PONG.** Logs estructurados, `CorrelationId`, métricas básicas, `LastPongAt` y cierre por inactividad. Entrega visible: panel de conexiones y reconexiones.
2. **Sprint 2 (≈1 semana): contratos fase A y B.** `protocolVersion`, catálogo de comandos desde el servidor y esquemas en modo advertir.
3. **Sprint 3 (≈3 días): contratos fase C y endurecimiento.** Esquemas en modo rechazar, política de compatibilidad.
4. **Después de medir:** decidir la escalabilidad con la métrica de conexiones reales.

## 8. Decisiones que necesito del equipo
1. ¿Cuántos dispositivos simultáneos se esperan a 6 y 12 meses, y se requiere más de una instancia del servidor?
2. ¿Existe infraestructura de métricas (Prometheus, Grafana, Application Insights) o conviene empezar solo con logs?
3. ¿Hay clientes Android desplegados con versiones viejas que deban seguir funcionando durante la migración de contratos?
4. ¿Los logs pueden contener `DeviceId` completos o deben enmascararse?

## 9. Deuda relacionada detectada (fuera de estos cinco riesgos)
- `appsettings.Development.json` está versionado en `MDMServer` con cadena de conexión y `AdminApiKey`; conviene rotar esos valores y dejar de versionarlo.
- `bin/`, `obj/` (servidor) y `app/build`, `.gradle` (cliente) están versionados.
- El proxy de Vite apunta al puerto 61210 y el servidor de desarrollo usa el 5000; `VITE_SERVER_URL` no se usa en `api.ts`.
- Monitoreo llama dos endpoints de telemetría con `fetch` directo en lugar de `api.ts`.
