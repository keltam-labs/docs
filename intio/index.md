# Si SUNAT se cae, la venta sigue.

Emite facturas, boletas y notas directamente ante SUNAT. Intio firma el XML con el certificado de cada empresa y lo guarda en cola. Tu aplicación puede cerrar la venta mientras el motor se ocupa del envío.

[Emitir mi primera factura](https://docs.keltam.com/intio/docs/quickstart/) · [Cómo funciona el motor](https://docs.keltam.com/intio/docs/conceptos/motor/)

## Del mostrador a SUNAT

Elige una falla del simulador y sigue la misma factura. Cada recorrido empieza cuando la aplicación pide emitirla.

### Sin fallas

1. Emitir `Submit`
2. En cola `queued`
3. Envío a SUNAT `sending`
4. Aceptado `accepted`

SUNAT entrega una constancia de aceptación. Guarda el CDR y revisa las observaciones.

Eventos `document.accepted`

### SUNAT caída

1. Emitir `Submit`
2. En cola `queued`
3. Envío a SUNAT `sending`
4. Sin confirmar `uncertain`
5. En cola `queued`
6. Envío a SUNAT `sending`
7. Aceptado `accepted`

El simulador responde HTTP 503. Al volver el servicio, la consulta no devuelve un CDR. Dentro del plazo, el motor reenvía el mismo ZIP y recibe la aceptación.

Eventos `document.uncertain → document.accepted`

### Corte después de enviar

1. Emitir `Submit`
2. En cola `queued`
3. Envío a SUNAT `sending`
4. Sin confirmar `uncertain`
5. Aceptado `accepted`

SUNAT registra la factura y se corta la conexión. El motor recupera el CDR en la consulta. No hace falta un segundo envío.

Eventos `document.uncertain → document.accepted`

### Rechazo

1. Emitir `Submit`
2. En cola `queued`
3. Envío a SUNAT `sending`
4. Rechazado `rejected`

La constancia indica un rechazo. Lee el código y el mensaje, corrige la factura y emite otra con un número y una clave nuevos.

Eventos `document.rejected`

### Credenciales

1. Emitir `Submit`
2. En cola `queued`
3. Envío a SUNAT `sending`
4. En cola `queued`
5. Envío a SUNAT `sending`
6. Aceptado `accepted`

SUNAT rechaza las credenciales. Solo se pausa esta empresa. En este caso corriges la clave SOL y llamas a Resume antes del siguiente envío.

Eventos `company.paused → document.accepted`

[Qué hace el motor si SUNAT no responde](https://docs.keltam.com/intio/docs/conceptos/recuperacion/)

## Una clave por venta

Guarda el identificador de la venta como clave. Si la aplicación pierde la respuesta de `Submit`, repite la llamada con los mismos datos. Recuperas la factura que ya firmaste.

```go
func emitir(ctx context.Context, motor *intio.Engine, factura *cpe.Invoice) (intio.Record, error) {
  return motor.Submit(ctx, "empresa-1", "venta-981", factura)
}
```

`Submit` devuelve el registro con el QR y el resumen de la firma. La aceptación llega después, cuando `Run` obtiene la constancia de recepción (CDR).

## Integra Intio en tu aplicación

Un motor atiende a varias empresas. Cada una usa sus propias credenciales. El simulador, la beta y producción trabajan con colas separadas, incluso en una misma base.

[Guardar la venta y la factura](https://docs.keltam.com/intio/docs/guias/postgres/)Usa una sola transacción de PostgreSQL.

[Conectar empresas](https://docs.keltam.com/intio/docs/guias/empresas/)Carga el certificado y la clave SOL de cada emisor.

[Preparar comprobantes](https://docs.keltam.com/intio/docs/guias/comprobantes/)Elige el tipo, calcula importes y agrega cuotas.

[Responder a los eventos](https://docs.keltam.com/intio/docs/referencia/estados/)Identifica qué puede esperar y qué necesita atención.

**Intio se ha probado con el simulador y con la beta de SUNAT. Aún no se ha usado en producción.** Revisa los [límites](https://docs.keltam.com/intio/docs/referencia/limites/) y la [licencia](https://docs.keltam.com/intio/docs/referencia/licencia/).
