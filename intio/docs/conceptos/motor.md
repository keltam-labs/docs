# El motor y los estados

La aplicación decide qué emitir. El motor conserva el documento firmado y sigue el envío hasta obtener un resultado o pedir ayuda.

## Al cerrar la venta

Asigna el tipo, la serie y el número. Llama a `motor.Submit(ctx, empresaID, clave, documento)` con una clave estable, por ejemplo el identificador de la venta.

Intio pide los datos de la empresa, valida los importes y firma el XML UBL 2.1. Guarda el XML y el ZIP en el `Store`. El nuevo `intio.Record` queda en `queued`, con `ID`, `QR` y `Digest` disponibles. Aún falta la respuesta de SUNAT.

## Si la aplicación repite la operación

- Misma empresa, ambiente, clave y contenido. Recibes el registro existente con su estado actual.
- Misma clave y contenido distinto. Recibes `intio.ErrKeyReused`. Comprueba si cambió la fecha o alguna línea.
- Otra clave para el mismo ambiente, RUC, tipo, serie y número. Recibes `intio.ErrNumberTaken`, incluso si el documento venció.

Conserva los datos originales de la venta al reintentar. Si vuelves a calcular la fecha después de medianoche, ya habrás cambiado el documento.

## En segundo plano

Ejecuta `motor.Run(ctx)` mientras esté activo el servicio. Si usas una tarea programada, `motor.Step(ctx)` hace una pasada y devuelve un contador y un error.

El motor reserva el registro, lo marca como `sending` y envía el ZIP. Una constancia de recepción (CDR) puede indicar aceptación o rechazo. Una baja puede quedar en `waiting` con un ticket. Si se pierde la respuesta, el motor [investiga el envío](https://docs.keltam.com/intio/docs/conceptos/recuperacion/).

## Consultar una venta

Usa `motor.Get(ctx, empresaID, registro.ID)` o `motor.Find(ctx, empresaID, registro.Number)`. El segundo recibe un `cpe.ID` con tipo, serie y número. Ambos leen el almacén local.

Consulta los [estados y eventos](https://docs.keltam.com/intio/docs/referencia/estados/) para decidir qué mostrar y cuándo intervenir.
