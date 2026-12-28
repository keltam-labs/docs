# Plazos de envío

El motor cuenta días calendario en hora de Lima. Deadline marca el primer instante en que ya no puede enviar.

## Qué calcula Intio

Para emitir, cuenta desde el día siguiente a la fecha del documento. Para una baja, cuenta desde el día siguiente a la emisión del documento que anulas.

| Registro | Días | Ejemplo con emisión el 5 de enero |
| --- | --- | --- |
| Factura o nota sobre factura | 3 desde la emisión del propio documento | Emitida el 5, se envía hasta el 8 inclusive |
| Baja de factura, boleta o sus notas | 7 desde la emisión del documento que se anula | Se envía hasta el 12 inclusive |
| Boleta o nota sobre boleta, guía, retención, percepción y su reversión | Sin plazo configurado | `Deadline` vale cero |
| Comprobante con serie de contingencia | Sin plazo configurado | `Deadline` vale cero |

En el primer caso, el límite es el 9 a las 00:00. Un plazo desconocido requiere control de tu aplicación. Confirma las reglas aplicables antes de emitir en producción.

## Antes del límite

El motor revisa periódicamente los registros en `queued`, `sending` o `uncertain`. Si faltan como máximo 24 horas, marca `AtRisk` y, con eventos activos, genera `deadline.at_risk`. Ajusta la anticipación con `Config.Risk`.

## Al vencer

- Una solicitud nueva fuera de plazo falla con `ErrPastDeadline`.
- Un registro en cola sin envíos dudosos pasa a `expired`. Si hubo un envío ambiguo, requiere revisión.
- El motor deja de reenviar. Si puede consultar el CDR o un ticket, tiene una ventana adicional de 24 horas para buscar el resultado. Si sigue sin confirmación, puede pasar a `review`.

Antes de volver a emitir, distingue un [vencimiento de un envío incierto](https://docs.keltam.com/intio/docs/referencia/estados/).
