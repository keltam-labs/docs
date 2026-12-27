# Pasar a producción

Intio se ha probado contra el simulador y la beta de SUNAT. Aún no se ha usado en producción.

## Antes del primer envío

- Confirma que la empresa emite en el sistema «Del Contribuyente», sin OSE, para este flujo directo.
- Verifica que el certificado esté vigente y registrado en SUNAT. Usa un usuario secundario SOL con permiso para enviar comprobantes.
- Continúa la numeración de cada serie. Coordina también los correlativos de baja si hay otro emisor.
- Comprueba que el almacén sea persistente y que los reintentos de la misma venta mantengan su clave.
- Ensaya un corte y un rechazo en el [simulador](https://docs.keltam.com/intio/docs/guias/ambientes/). Verifica la firma y los importes en beta.
- Asigna responsables para `document.review`, `void.review`, `deadline.at_risk` y `company.paused`. Revisa los [límites pendientes](https://docs.keltam.com/intio/docs/referencia/limites/).

## Activa una empresa

Configura `sunat.Production` solo en el servidor de producción. Ejecuta `motor.Check(ctx, empresaID)` y resuelve cualquier error antes de emitir. Con los servicios predeterminados hace una consulta real sin generar un comprobante.

Empieza con pocas ventas reales de una empresa. Comprueba en SUNAT el resultado de cada una y compáralo con `State`, `CDR` y `Observations`. Verifica que la aplicación actualice la venta una sola vez.

## Vigila la cola

Observa los tiempos de envío y `motor.Health()` en cada proceso. Conserva el ritmo inicial de tres segundos entre llamadas mientras mides la respuesta. Si sumas procesos, también aumenta el ritmo conjunto. Ante una demora, revisa los [plazos](https://docs.keltam.com/intio/docs/conceptos/plazos/) antes de cambiar la configuración.
