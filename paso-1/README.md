# Paso 1 — Identificación de microservicios y transacciones locales
## Definir los microservicios involucrados y las transacciones que ejecuta cada uno en el proceso de matrícula.

Microservicios considerados en el proceso de matrícula:
- API Gateway / Client
  - Rol: entrada de la petición, valida esquema superficial, enruta al Orchestrator.
- Orchestrator (Saga Coordinator)
  - Rol: coordinar la saga, persistir estado, emitir comandos y ejecutar compensaciones.
- Student Service (Gestión de Estudiantes / plataforma virtual)
  - Transacciones locales:
    - createReservation(studentData) -> guarda expediente provisional (STATE=RESERVED).
    - confirmStudent(studentId) -> marca estudiante como activo (STATE=ENROLLED).
    - releaseReservation(studentId) -> compensa liberando expediente.
- AcademicEvaluation Service (Evaluación Académica)
  - Transacciones locales:
    - evaluateEligibility(studentId, program) -> calcula nota/ requisitos (STATE=EVALUATED).
    - markInsufficient(studentId, reason) -> resultado negativo (STATE=NOT_ELIGIBLE).
    - compensate? (sólo notifica; rara vez requiere compensación).
- Enrollment Service (Servicio de inscripción / selección de materias)
  - Transacciones locales:
    - reserveCourses(studentId, term, courses) -> bloquea cupos (STATE=COURSE_RESERVED).
    - confirmEnrollment(enrollmentId) -> confirma matricula en asignaturas (STATE=ENROLLED_COURSES).
    - releaseCourses(enrollmentId) -> libera cupos (COMPENSATION).
- Finance Service (Servicio de finanzas / procesamiento de pagos)
  - Transacciones locales:
    - createInvoice(studentId, amount) -> genera factura/reserva de cobro (STATE=INVOICE_CREATED).
    - capturePayment(invoiceId) -> cobra (STATE=PAID).
    - cancelInvoice(invoiceId) -> anula factura / nota de crédito (COMPENSATION).
- Scholarships Service (Becas)
  - Transacciones locales:
    - requestScholarship(studentId, program) -> reserva/valida beca (STATE=SCHOLARSHIP_RESERVED).
    - confirmScholarship(scholarshipId) -> asigna beca (STATE=SCHOLARSHIP_ASSIGNED).
    - releaseScholarship(scholarshipId) -> libera beca (COMPENSATION).
- Housing Service (opcional)
  - Transacciones locales:
    - assignHousing(studentId) / releaseHousing(...) (COMPENSATION).
- Library Service (servicio de biblioteca - accesos a recursos)
  - Transacciones locales:
    - grantAccess(studentId) / revokeAccess(studentId) (COMPENSATION).
- Notification Service
  - Transacción local simple: sendNotification(payload). No crítica para consistencia (reintentos, at-least-once).

## Diagrama

```mermaid

flowchart LR
  subgraph API["API Gateway / Client"]
    API1["POST /start-enrollment (validaciones iniciales)"]
  end

  subgraph Orq["Orchestrator (Saga Coordinator)"]
    ORQ["persistir saga emitir comandos reintentos/compensaciones"]
  end

  subgraph Student["Student Service (Plataforma virtual)"]
    S1["createReservation(studentData) confirmStudent(studentId) releaseReservation(studentId)"]
  end

  subgraph Eval["Academic Evaluation Service"]
    E1["evaluateEligibility(studentId,program) emitir Eligible/NotEligible"]
  end

  subgraph Scholarships["Scholarships Service"]
    SC1["requestScholarship(studentId) confirmScholarship(id) releaseScholarship(id)"]
  end

  subgraph Enrollment["Enrollment Service (Inscripción / selección de materias)"]
    EN1["reserveCourses(studentId,courses) confirmEnrollment(enrollmentId) releaseCourses(enrollmentId)"]
  end

  subgraph Finance["Finance Service (Procesamiento de pagos)"]
    F1["createInvoice(studentId,amount) capturePayment(invoiceId) cancelInvoice(invoiceId)"]
  end

  subgraph Housing["Housing Service (opcional)"]
    H1["assignHousing(studentId) releaseHousing(id)"]
  end

  subgraph Library["Library Service"]
    L1["grantAccess(studentId) revokeAccess(studentId)"]
  end

  subgraph Notification["Notification Service"]
    N1["sendNotification(payload) (at-least-once)"]
  end

  %% conexiones (ilustrativas)
  API1 --> ORQ
  ORQ --> S1
  ORQ --> E1
  ORQ --> SC1
  ORQ --> EN1
  ORQ --> F1
  ORQ --> H1
  ORQ --> L1
  ORQ --> N1

```