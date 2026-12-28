# Límites

Intio se ha probado con el simulador y la beta de SUNAT. Falta validar el funcionamiento en producción.

## Cobertura

Emite facturas, boletas y notas de crédito y débito en soles, dólares, euros o libras. También emite comprobantes de retención y de percepción, guías de remisión de remitente y de transportista, y procesa bajas y reversiones.

Quedan fuera la liquidación de compra, el transbordo programado en las guías y el PSE.

## Responsabilidad de tu aplicación

Asigna los números de los comprobantes, protege las credenciales y genera la representación impresa. Intio entrega los datos del QR y el resumen de la firma. No genera el PDF. El motor sí asigna los correlativos de las bajas.

La clave de `Submit` y `Void` admite hasta 200 caracteres y no puede estar vacía. El motor procesa una baja por archivo. No hay una cuota de envío por empresa. Una cola grande puede demorar a otras empresas.

## Antes de un piloto

Confirma el plazo aplicable a boletas y sus notas, retenciones, percepciones y comprobantes de contingencia, la consulta de CDR de boletas y los códigos que demuestran que un comprobante no existe. Verifica también cómo proceder si el certificado vence entre la firma y el envío. El motor conserva el mismo ZIP en cada intento.

SUNAT no publica un ambiente de pruebas para las guías. Intio las ha probado con el simulador y con el esquema UBL. Empieza con una sola guía real.

La beta no reproduce todos los controles del servicio real. Sigue la [guía para pasar a producción](https://docs.keltam.com/intio/docs/guias/produccion/).
