# Paso 4 — Análisis de consistencia y fallos
##  Identificar errores o validaciones que pueden comprometer la consistencia del sistema distribuido.

Posibles fallos que comprometen consistencia:
- Falla de red entre Orchestrator y un servicio (timeout).
- Servicio que procesa el comando pero falla al enviar la respuesta (at-least-once vs at-most-once).
- Duplicidad de mensajes por reintentos -> creación de recursos duplicados.
- Pérdida de mensajes/eventos en bus no fiable.
- Operaciones irreversibles (pago ya conciliado por la pasarela).
- Orchestrator crash durante la saga (state perdido si no persiste).

Mecanismos propuestos para garantizar consistencia:
1. Persistencia durable del estado de saga (Postgres, DynamoDB).
   - Saga entity + SagaSteps con requestId/resultRef.
2. Idempotencia en todos los servicios:
   - Cada comando incluye requestId (UUID) y sagaId.
   - Servicios mantienen tabla "processed_requests(requestId -> result)" para evitar duplicados.
3. Reintentos con backoff exponencial y límites:
   - 3 intentos por defecto (500ms, 1500ms, 4500ms), parametrizable.
4. Timeouts y circuit-breakers:
   - Si un servicio está degradado, circuit-breaker evita saturarlo.
5. Colas durables y confirmación:
   - Usar un broker (RabbitMQ/Kafka) para comunicación asíncrona; persistir comandos y usar ack.
6. Compensaciones y reintentos para compensaciones:
   - Compensaciones también idempotentes y con propio manejo de reintentos.
7. Tracing y observabilidad:
   - OpenTelemetry traces con sagaId, métricas (Prometheus) y logs estructurados.
8. Diseño de pasos transaccionales pequeños:
   - Evitar operaciones de larga duración en un mismo paso; descomponer si es necesario.
9. Manejo de pagos:
   - Preferir autorizaciones (hold) sobre cobros inmediatos; captura final al confirmarse.
10. Validaciones previas:
   - El Orchestrator puede ejecutar validaciones iniciales (formato, mínimo de requisitos) para evitar comenzar sagas que fallarán por errores obvios.

## Diagrama

```mermaid

graph TD
  Problems["Posibles fallos"]
  P1["Falla de red / timeouts"]
  P2["Duplicidad por reintentos"]
  P3["Servicio caído / degradado"]
  P4["Mensajes perdidos en bus"]
  P5["Operaciones irreversibles<br/>(capture pago)"]
  P6["Orchestrator crash"]

  Mitigations["Propuestas de mecanismos"]
  M1["Persistencia durable de saga<br/>(DB)"]
  M2["Idempotencia con requestId<br/>processed_requests"]
  M3["Reintentos con backoff<br/>y circuit-breaker"]
  M4["Colas durables (Kafka/Rabbit)<br/>y ack"]
  M5["Separar authorize vs capture<br/>para pagos"]
  M6["Observabilidad: tracing + metrics"]
  M7["Compensaciones idempotentes<br/>y reintentos"]

  Problems --> P1
  Problems --> P2
  Problems --> P3
  Problems --> P4
  Problems --> P5
  Problems --> P6

  Mitigations --> M1
  Mitigations --> M2
  Mitigations --> M3
  Mitigations --> M4
  Mitigations --> M5
  Mitigations --> M6
  Mitigations --> M7

  P1 --> M1
  P1 --> M3
  P2 --> M2
  P3 --> M3
  P4 --> M4
  P5 --> M5
  P6 --> M1

```