# Paso 3 — Diseño de compensaciones
## Identificar qué operaciones deben revertirse y en qué punto ocurren las compensaciones.

Regla general:
- Cada transacción local debe tener una operación compensatoria que devuelva el sistema a un estado compatible.
- Compensaciones se ejecutan en orden inverso de los pasos completados (LIFO).

Lista de compensaciones principales:
- StudentService.releaseReservation(studentId) —> libera expediente provisional.
- EnrollmentService.releaseCourses(enrollmentId) —> libera cupos reservados.
- FinanceService.cancelInvoice(invoiceId) —> anula factura / emit nota de crédito; si el pago ya fue capturado, se solicita refund (ver consideraciones).
- ScholarshipsService.releaseScholarship(scholarshipId) —> libera beca.
- HousingService.releaseHousing(...) —> libera asignación.
- LibraryService.revokeAccess(studentId) —> revoca permisos.

```JS
function startSaga(request):
  saga = persistSaga(request)
  try:
    step1 = sendCmd(StudentService, ReserveStudentCmd)
    recordStep(saga, step1)
    step2 = sendCmd(AcademicEvaluation, EvaluateEligibilityCmd)
    if step2.result == NOT_ELIGIBLE:
      raise BusinessError("Not eligible")
    recordStep(saga, step2)
    step3 = sendCmd(Scholarships, RequestScholarshipCmd)
    recordStep(saga, step3)
    step4 = sendCmd(EnrollmentService, ReserveCoursesCmd)
    recordStep(saga, step4)
    step5 = sendCmd(FinanceService, CreateInvoiceCmd)
    recordStep(saga, step5)
    step6 = sendCmd(FinanceService, CapturePaymentCmd)
    recordStep(saga, step6)
    // confirmar pasos finales
    sendCmd(EnrollmentService, ConfirmEnrollmentCmd)
    sendCmd(StudentService, ConfirmStudentCmd)
    markSagaCompleted(saga)
  except any error as e:
    markSagaCompensating(saga)
    for completedStep in saga.completedSteps.reverse():
      compensate(completedStep) // llama al endpoint de compensación correspondiente
    markSagaFailed(saga, reason=e.message)
    notifyClient(saga)
```

### Notas sobre compensaciones irreversibles:
- Si un pago ya fue liquidado externamente e irreversible, diseñar pasos previos: reservar fondos (authorization) en lugar de capture; confirmar la operación sólo al final. Si aún así se captura y no puede revertirse inmediatamente, la compensación debe registrar el problema y crear un flujo humano/contable para reembolso y reconciliación.


## Diagrama

```mermaid

graph TD
  A["Reserve Student<br/>studentId"] --> B["Evaluate Eligibility"]
  B --> C["Request Scholarship"]
  C --> D["Reserve Courses<br/>enrollmentId"]
  D --> E["Create Invoice<br/>invoiceId"]
  E --> F["Capture Payment<br/>paymentId"]

  F -->|on error| COMP_NODE["Compensation (LIFO)"]

  subgraph COMPENS ["Compensations (LIFO)"]
    F1["Cancel / Refund Payment<br/>(cancelInvoice / refund)"]
    E1["Release Invoice Entry"]
    D1["Release Courses<br/>(releaseCourses(enrollmentId))"]
    C1["Release Scholarship<br/>(releaseScholarship(id))"]
    B1["Mark Not Eligible / No-op"]
    A1["Release Reservation<br/>(releaseReservation(studentId))"]
  end

  COMP_NODE --> A1

  classDef pseudo fill:#fff7d6,stroke:#e8c547;
  PSEUDO["pseudocódigo:<br/>try: ejecutar pasos 1..n<br/>except e:<br/>  for step in completedSteps.reverse():<br/>    call compensate(step)<br/>  marcar saga FAILED"]:::pseudo
```
