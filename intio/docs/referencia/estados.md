# Estados y eventos

Lee Record.State para conocer la situación actual. Usa Event.Type para saber qué cambio te está notificando el motor.

## Estados de intio.Record

| Constante de `intio` | Valor | Significado |
| --- | --- | --- |
| `Queued` | `queued` | Firmado, en cola |
| `Sending` | `sending` | Un proceso lo está enviando |
| `Waiting` | `waiting` | Baja o guía con ticket pendiente; el motor vuelve a preguntar solo |
| `Uncertain` | `uncertain` | Pudo registrarse. El motor lo averigua |
| `Accepted` | `accepted` | Aceptado, incluso con observaciones |
| `Rejected` | `rejected` | Rechazado. No reutilices el número |
| `Expired` | `expired` | Venció sin llegar a SUNAT |
| `Review` | `review` | Requiere una decisión humana |

`State.Final()` devuelve `true` para los cuatro últimos. El motor deja de actuar por su cuenta. Una baja aceptada marca `Voided` en el original.

`Code` y `Message` describen la última respuesta o el motivo del estado. `CDR` conserva los bytes de la constancia cuando se recibió. `Observations` recoge las observaciones.

## Eventos de comprobantes y bajas

| Constante de `intio` | Valor | Acción |
| --- | --- | --- |
| `DocumentAccepted` | `document.accepted` | Actualiza la venta y revisa las observaciones |
| `DocumentRejected` | `document.rejected` | Corrige y emite con otro número |
| `DocumentUncertain` | `document.uncertain` | Espera la recuperación |
| `DocumentExpired` | `document.expired` | Revisa la fecha y emite con otro número |
| `DocumentReview` | `document.review` | Contrasta el resultado con SUNAT |
| `VoidAccepted` | `void.accepted` | Marca la anulación del original |
| `VoidRejected` | `void.rejected` | Revisa el motivo. El original sigue vigente |
| `VoidUncertain` | `void.uncertain` | Espera el resultado de la baja |
| `VoidExpired` | `void.expired` | El original sigue vigente. Evalúa una nota de crédito |
| `VoidReview` | `void.review` | Verifica si SUNAT aceptó la baja |
| `DeadlineAtRisk` | `deadline.at_risk` | Avisa al responsable del plazo |
| `CompanyPaused` | `company.paused` | Corrige las credenciales SOL y usa `Resume`. Sin intervención vuelve a probar en una hora |

Cada `intio.Event` incluye `ID`, `Type`, `Environment`, `CompanyID`, `RecordID`, `Voids`, `Number`, `Code`, `Message` y `At`. [Procesa los repetidos por ID](https://docs.keltam.com/intio/docs/conceptos/eventos/).

## Resolver una revisión

Verifica el resultado en SUNAT antes de llamar a `motor.Resolve(ctx, empresaID, registroID, decision, nota)`. Devuelve el registro y un error. La nota queda en `Message`.

- `intio.Retry` (`retry`) devuelve el mismo documento a la cola si aún hay plazo.
- `intio.MarkAccept` (`mark_accept`) registra una aceptación comprobada.
- `intio.MarkReject` (`mark_reject`) registra que el documento no vale.

Una decisión manual no descarga una constancia. Conserva la evidencia de la revisión.
