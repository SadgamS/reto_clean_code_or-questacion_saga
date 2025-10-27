# Paso 2 — Definición de eventos y secuencia SAGA

## Describir los eventos que disparan cada transacción dentro del flujo de orquestación.

Eventos / comandos principales y su secuencia (orquestación):

1. StartEnrollment (API -> Orchestrator)
   - Payload: {sagaId, student, program, courses, term}
2. Orchestrator -> StudentService: ReserveStudentCmd
   - Evento resultante: StudentReservedEvt {studentId}
3. Orchestrator -> AcademicEvaluation: EvaluateEligibilityCmd
   - Eventos: EligibleEvt / NotEligibleEvt
4. Si Eligible -> Orchestrator -> Scholarships: RequestScholarshipCmd
   - Eventos: ScholarshipGrantedEvt / ScholarshipDeniedEvt
5. Orchestrator -> EnrollmentService: ReserveCoursesCmd
   - Evento: CoursesReservedEvt {enrollmentId}
6. Orchestrator -> FinanceService: CreateInvoiceCmd
   - Evento: InvoiceCreatedEvt {invoiceId, amount}
7. Orchestrator -> FinanceService: CapturePaymentCmd (si procede)
   - Evento: PaymentCapturedEvt / PaymentFailedEvt
8. Orchestrator -> Other services (Housing, Library) as needed
9. Final: Orchestrator -> StudentService: ConfirmStudentCmd + EnrollmentService: ConfirmEnrollmentCmd
   - Evento final: EnrollmentCompletedEvt
10. NotificationService: Send completion/failure notice

Cómo se coordina el flujo desde el Orchestrator

- El Orchestrator mantiene una entidad Saga en persistencia con:
  - sagaId, estado global, pasos (stepIndex), data (studentId, admissionId, invoiceId...), retries, timestamps.
- Para cada paso:
  - Emite comando con metadata {sagaId, stepId, requestId}.
  - Espera respuesta (respuesta síncrona o evento asíncrono).
  - En success -> marca paso como COMPLETED y avanza.
  - En failure -> aplica reintentos con backoff; si tras reintentos falla -> entra en COMPENSATING.

## Diagrama de secuencia SAGA

```mermaid
sequenceDiagram
  participant Client
  participant Orchestrator
  participant Student as "Student Service"
  participant Eval as "Academic Eval"
  participant Scholarships as "Scholarships"
  participant Enrollment as "Enrollment Service"
  participant Finance as "Finance Service"
  participant Notification as "Notification Service"

  Client->>Orchestrator: POST /start-enrollment {student,program,courses,term}
  Orchestrator->>Student: ReserveStudentCmd {sagaId,requestId,student}
  Student-->>Orchestrator: SUCCESS {studentId}

  Orchestrator->>Eval: EvaluateEligibilityCmd {sagaId,studentId,program}
  alt Eligible
    Eval-->>Orchestrator: EligibleEvt
    Orchestrator->>Scholarships: RequestScholarshipCmd {sagaId,studentId}
    Scholarships-->>Orchestrator: ScholarshipGrantedEvt | ScholarshipDeniedEvt
    Orchestrator->>Enrollment: ReserveCoursesCmd {sagaId,studentId,courses}
    Enrollment-->>Orchestrator: CoursesReservedEvt {enrollmentId}
    Orchestrator->>Finance: CreateInvoiceCmd {sagaId,studentId,amount}
    Finance-->>Orchestrator: InvoiceCreatedEvt {invoiceId}
    Orchestrator->>Finance: CapturePaymentCmd {sagaId,invoiceId}
    alt Payment OK
      Finance-->>Orchestrator: PaymentCapturedEvt
      Orchestrator->>Enrollment: ConfirmEnrollmentCmd {sagaId,enrollmentId}
      Enrollment-->>Orchestrator: ACK
      Orchestrator->>Student: ConfirmStudentCmd {sagaId,studentId}
      Student-->>Orchestrator: ACK
      Orchestrator->>Notification: Send {status:COMPLETED}
      Notification-->>Orchestrator: ACK
      Orchestrator-->>Client: 200 OK {sagaId,status:COMPLETED}
    else Payment Failed
      Finance-->>Orchestrator: PaymentFailedEvt
      Orchestrator-->>Orchestrator: iniciar COMPENSATING
      Note right of Orchestrator: ejecutar compensaciones en orden inverso
    end
  else NotEligible
    Eval-->>Orchestrator: NotEligibleEvt
    Orchestrator-->>Orchestrator: COMPENSATING (release reservation)
    Orchestrator->>Student: ReleaseReservationCmd {sagaId,studentId}
    Orchestrator->>Notification: Send {status:REJECTED,reason:"Not eligible"}
    Orchestrator-->>Client: 409 {status:REJECTED}
  end

```
