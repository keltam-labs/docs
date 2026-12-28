# Dar de baja un comprobante

La baja tiene su propio registro. El comprobante sigue vigente hasta que SUNAT acepte la baja.

## Pide la baja

Comprueba que el original esté en `accepted`, sin `Voided` y sin otra baja pendiente. El motor admite la solicitud hasta el séptimo día calendario siguiente a la emisión del original. La reversión de una retención o percepción no tiene plazo configurado.

```go
func pedirBaja(ctx context.Context, motor *intio.Engine, original intio.Record) (intio.Record, error) {
  return motor.Void(ctx, original.CompanyID, "baja-"+original.ID,
    original.ID, "ERROR EN EL RUC")
}
```

Usa una clave propia de la solicitud y un motivo de hasta 100 caracteres. Repetir la misma clave con el mismo original y motivo devuelve la baja existente.

El motor prepara un archivo por baja. Para facturas y sus notas usa una comunicación de baja (RA). Para boletas y sus notas usa un resumen diario (RC). Para retenciones y percepciones usa una reversión (RR). Si otro sistema también numera bajas, coordina los rangos y ajusta `FirstVoid`.

## Sigue el ticket

1. El motor llama a `SendSummary`. Cuando recibe el ticket, la baja pasa a `waiting`.
2. A los 10 segundos puede hacer la primera consulta con `GetStatus`. Mientras SUNAT procesa el archivo, conserva el ticket.
3. Al aceptar la baja, el almacén marca `Voided` en el original en la misma transacción. El estado del original sigue siendo `accepted`.

Usa `motor.LastVoid(ctx, empresaID, original.ID)` para recuperar la solicitud más reciente. Su campo `Voids` apunta al original.

## Si se pierde la respuesta

Sin ticket, el motor reenvía el mismo ZIP dentro del plazo. Si el reenvío recibe un rechazo, pasa a `review` porque la primera solicitud pudo valer. [Comprueba el resultado antes de resolver](https://docs.keltam.com/intio/docs/referencia/estados/).

Si la baja termina en `rejected` o `expired`, el original sigue vigente. Revisa si corresponde corregirlo con una nota de crédito.
