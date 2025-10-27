# Escenarios de compensación específicos
## Describir cómo se manejan los siguientes escenarios:

1. La evaluación académica resulta insuficiente.
2. No hay disponibilidad de becas.
3. El estudiante cancela su solicitud.

### Manejo de escenarios

Escenario A: La evaluación académica resulta insuficiente
- Flujo:
  - Paso: Orchestrator -> AcademicEvaluation: EvaluateEligibility
  - Resultado: NotEligibleEvt
- Acciones:
  - Orchestrator marca saga como FAILED_NO_ELIGIBILITY.
  - Ejecuta compensaciones sobre pasos completados antes de la evaluación:
    - Si StudentService ya reservó expediente -> StudentService.releaseReservation(studentId)
    - Si hubo reservas de beca (poco probable antes de evaluación) -> releaseScholarship(...)
  - Envía notificación al estudiante con razón de rechazo.
- Qué microservicios intervienen:
  - AcademicEvaluation (emite resultado).
  - Orchestrator (decide compensar).
  - StudentService (releaseReservation).
  - NotificationService.

Escenario B: No hay disponibilidad de becas
- Flujo:
  - Orchestrator -> Scholarships: RequestScholarshipCmd
  - Resultado: ScholarshipDeniedEvt
- Acciones alternativas posibles (política configurable):
  1. Continuar sin beca (si el estudiante desea pagar): Orchestrator procede al paso de reserva de cursos y facturación.
  2. Si la política exige beca para seguir: Orchestrator inicia compensaciones (release courses, release student).
- Ejemplo de compensación (si policy = require scholarship):
  - releaseCourses(enrollmentId)
  - releaseScholarship (si parcial)
  - releaseStudent(studentId)
  - notificar rechazo por falta de beca.
- Microservicios:
  - Scholarships, EnrollmentService, StudentService, FinanceService (si invoice fue creada).

Escenario C: El estudiante cancela su solicitud (en cualquier momento)
- Flujo:
  - Cliente -> Orchestrator: CancelEnrollmentCmd {sagaId}
- Acciones:
  - Orchestrator marca saga como CANCELLED and enters COMPENSATING.
  - Ejecuta compensaciones LIFO sobre pasos ya completados:
    - Si invoice creada -> cancelInvoice(invoiceId) (si pago capturado -> iniciar refund).
    - releaseCourses(enrollmentId)
    - releaseScholarship(scholarshipId)
    - releaseStudent(studentId)
    - revokeLibraryAccess(studentId), releaseHousing(...)
  - Notifica al estudiante confirmando cancelación y estado de reembolsos.
- Consideraciones:
  - Si el pago ya fue capturado y el gateway requiere tiempos para refund, Orchestrator registra la tarea de reembolso y puede delegar a un "RefundService" o a un proceso asíncrono separado; la saga puede pasar a un estado "COMPENSATION_PENDING" hasta que el refund complete.

#### Contratos de mensajes

```JSON

ReserveStudentCmd:
{
  "sagaId":"uuid-v4",
  "requestId":"uuid-v4",
  "student": { "name":"Ana", "dni":"...", "email":"..." }
}

Reply success:
{
  "sagaId":"uuid-v4",
  "requestId":"uuid-v4",
  "status":"SUCCESS",
  "studentId":"stud-123"
}

Compensate command:
{
  "sagaId":"uuid-v4",
  "requestId":"uuid-v4",
  "action":"COMPENSATE_RESERVE_STUDENT",
  "studentId":"stud-123"
}
```
#### Explicación de cómo interviene el orquestador o qué microservicios ejecutan las compensaciones.

- El Orchestrator es el responsable de iniciar las compensaciones cuando detecta que la saga debe revertirse (por error, rechazo o cancelación).
- Cada microservicio expone un endpoint de compensación para cada transacción local que pueda necesitar revertirse.
- El Orchestrator mantiene el estado de la saga y la lista de pasos completados, para saber qué compensaciones ejecutar en orden inverso.
- En caso de cancelación por parte del cliente, el Orchestrator recibe el comando CancelEnrollmentCmd y procede a ejecutar las compensaciones necesarias según los pasos ya completados.


## Diagrama

```mermaid

graph TB
  %% Escenario A: Evaluación insuficiente
  A_title["Escenario A: Evaluación insuficiente"]
  A1["Orquestador -> AcademicEval: EvaluateEligibility"]
  A2["AcademicEval -> Orquestador: NotEligibleEvt"]
  A3["Orquestador -> StudentService: ReleaseReservation"]
  A4["Orquestador -> NotificationService: Send(reason: Not eligible)"]

  A_title --> A1
  A1 --> A2
  A2 --> A3
  A3 --> A4

  %% Escenario B: No hay disponibilidad de becas
  B_title["Escenario B: No hay disponibilidad de becas"]
  B1["Orquestador -> Scholarships: RequestScholarship"]
  B2["Scholarships -> Orquestador: ScholarshipDeniedEvt"]
  B3["Decisión de política: permitir sin beca?"]
  B4["Si SÍ -> Orquestador procede a ReserveCourses y Facturación"]
  B5["Si NO -> Orquestador inicia COMPENSATIONS\nreleaseCourses, releaseReservation"]
  B6["Orquestador -> NotificationService: Send(reason: No scholarship)"]

  B_title --> B1
  B1 --> B2
  B2 --> B3
  B3 -->|Sí| B4
  B3 -->|No| B5
  B5 --> B6

  %% Escenario C: Estudiante cancela solicitud
  C_title["Escenario C: Estudiante cancela solicitud"]
  C1["Cliente -> Orquestador: CancelEnrollmentCmd"]
  C2["Orquestador: marcar CANCELLED -> entrar en COMPENSATING"]
  C3["Orquestador -> Finance: cancelInvoice / iniciar refund (si existe)"]
  C4["Orquestador -> EnrollmentService: releaseCourses"]
  C5["Orquestador -> Scholarships: releaseScholarship"]
  C6["Orquestador -> StudentService: releaseReservation"]
  C7["Orquestador -> NotificationService: Send(cancel confirmation + refund details)"]

  C_title --> C1
  C1 --> C2
  C2 --> C3
  C2 --> C4
  C2 --> C5
  C2 --> C6
  C3 --> C7
  C4 --> C7
  C5 --> C7
  C6 --> C7

```