# Cómo atender los eventos

Usa OnEvent para actualizar una venta, avisar de un plazo o pedir que alguien revise un envío.

## Confirma después de guardar

Configura `OnEvent` en cada motor que procese registros. Sin esa función, el motor no guarda los eventos que genera. Con ella, el almacén guarda el cambio y su evento en la misma transacción.

La entrega puede repetirse y el orden no está garantizado. Una forma de procesar cada aviso una sola vez en tu base es la siguiente.

1. Abre una transacción. Inserta `e.ID` en una tabla con clave única. Si ya existe, termina sin repetir el efecto.
2. Busca la venta con `e.Environment`, `e.CompanyID` y `e.RecordID`. Para una baja, `e.Voids` identifica el original.
3. Si el aviso puede haber quedado atrás, lee el registro actual con `Get`. Así un aviso tardío de incertidumbre no revierte una aceptación.
4. Guarda el cambio y confirma la transacción. Devuelve `nil` solo después de confirmar.

Si la operación falla, revierte la transacción y devuelve el error. Intio podrá entregar el mismo aviso con el mismo `ID` cuando venza su reserva.

## Separa avisos y acciones

`document.uncertain` permite mostrar «pendiente de confirmación». Deja que el motor consulte. En cambio, `document.review` necesita una decisión. Envía ese aviso a quien pueda comprobar el resultado en SUNAT.

Consulta el [catálogo de eventos](https://docs.keltam.com/intio/docs/referencia/estados/) para incluir también bajas, plazos y pausas por empresa.
