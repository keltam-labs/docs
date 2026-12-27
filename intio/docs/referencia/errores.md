# Errores y cómo actuar

Distingue una validación local, un problema al guardar y una respuesta de SUNAT antes de decidir si debes reenviar.

## Validación y firma

Con `errors.As(err, &problemas)`, donde `problemas` es de tipo `cpe.Errors`, obtienes una lista de errores con `Field` y `Message`. Corrige todos los campos indicados y vuelve a validar.

Si falla `LoadPKCS12`, comprueba el archivo y su contraseña. Si falla la firma, verifica la vigencia, la clave RSA y su correspondencia con el certificado. Si falla la lectura de la empresa, comprueba el identificador y el acceso al almacén de credenciales.

## Motor y almacenamiento

Usa `errors.Is` con las constantes de error de `intio`.

| Error | Qué hacer |
| --- | --- |
| `ErrNotFound` | Comprueba ambiente, empresa e identificador. En `LastVoid` puede indicar que nunca se pidió una baja |
| `ErrKeyReused` | Recupera los datos originales. Usa otra clave solo para una operación distinta |
| `ErrNumberTaken` | Busca el registro con `Find` y reconcilia la numeración antes de emitir |
| `ErrPastDeadline` | Verifica la fecha y el estado. No fuerces el reenvío pasado el límite |
| `ErrNotVoidable` | Verifica que el original esté aceptado, vigente y que no sea otra baja |
| `ErrVoidPending` | Consulta `LastVoid`. Ya hay una baja en curso, en revisión o aceptada |
| `ErrNotInReview` | Vuelve a leer el registro. Solo se resuelve una revisión disponible |
| `ErrLeaseLost` | Descarta la escritura con la reserva vencida. Otro proceso pudo tomar el registro |
| `ErrKeyTaken` | Si implementas `Store.Insert`, devuelve este error al repetirse la clave. El motor relee y compara el contenido |

## Envío sin motor

Usa `sunat.ClassOf(err)` sobre el error del envío. Devuelve la cadena vacía si no hubo error. Para ver el código, el mensaje y la causa, extrae un `*sunat.Error` con `errors.As`.

| Clase de `sunat` | Acción |
| --- | --- |
| `NotSent` | Verifica el RUC y la conexión. Reenvía el mismo ZIP |
| `Unknown` | Consulta el CDR antes de reenviar. Incluye cortes, HTTP sin respuesta SOAP válida y códigos desconocidos |
| `Duplicate` | El código 1033 indica que el número existe. Busca la constancia y comprueba a quién corresponde |
| `Refused` | Rechazo explícito, incluido el código 1032. Verifica el motivo y corrige con otro número si corresponde |
| `Credentials` | Revisa usuario, clave y permisos SOL. Reintenta con el mismo documento |

`sunat.ErrNoConsult` indica que el cliente carece de servicio de consulta. Verifica `CanConsult()` y el [ambiente](https://docs.keltam.com/intio/docs/referencia/configuracion/). Si no puedes confirmar un duplicado, pide revisión.

## Respuesta con constancia

Un CDR de código 0 o desde 4000 indica aceptación. De 2000 a 3999 indica rechazo. Un código desconocido requiere comprobación. Un HTTP 401 por sí solo no demuestra que la clave SOL sea incorrecta.
