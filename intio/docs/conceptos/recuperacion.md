# Cuando SUNAT no responde

Si el envío pudo llegar, conserva el número y el ZIP. Una respuesta perdida puede ocultar una aceptación.

## ¿Llegó la factura?

**La conexión nunca se abrió.** El envío vuelve a `queued`. Es seguro intentar de nuevo con los mismos bytes.

**Hubo un corte después de escribir, un HTTP 503 o una constancia ilegible.** El registro queda en `uncertain`. Si el proceso murió en `sending`, el siguiente proceso trata el envío como incierto al vencer la reserva.

Con servicio de consulta, el motor pide el CDR. Si lo obtiene, aplica el resultado. Si la consulta falla, espera. Ante una respuesta válida sin CDR y sin duplicados previos, vuelve a la cola si aún hay plazo. En beta, sin consulta por defecto, reenvía el ZIP firmado.

## Si SUNAT dice que el número ya existe

El código 1033 en el primer envío lleva a `review`. Comprueba si otro sistema usó el número. Tras un corte, el motor busca la constancia y evita seguir reenviando. Si se agotan las consultas por duplicado o no puede consultar, pide revisión.

Las [bajas](https://docs.keltam.com/intio/docs/guias/bajas/) se consultan por ticket. Si se perdió el ticket, el motor solo puede reenviar el archivo dentro del plazo.

## Durante una caída prolongada

La espera por registro parte de 30 segundos y crece hasta una base de 15 minutos, con una variación aleatoria de hasta el 20 % en cada intento.

Tras cinco fallas seguidas de disponibilidad, el motor suspende las llamadas al servicio afectado. Prueba con un registro a los 30 segundos. Si sigue fallando, duplica la espera hasta 10 minutos. En la selección habitual de cada grupo tienen prioridad los plazos más cercanos.

`motor.Health()` indica si cada servicio está disponible en este proceso. Un error de credenciales pausa solo a la empresa afectada. Revisa también los [avisos de vencimiento](https://docs.keltam.com/intio/docs/conceptos/plazos/).
