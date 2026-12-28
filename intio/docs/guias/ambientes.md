# Ambientes y simulador

Prueba primero los errores que necesitas controlar. Después comprueba el XML y la firma en la beta de SUNAT.

## Elige un destino

| `sunat.Environment` | Destino | Qué puedes comprobar |
| --- | --- | --- |
| `sunat.Simulated` | Tu simulador | Cortes, reintentos, duplicados, pausas y tickets |
| `sunat.Beta` | SUNAT beta | Firma, formato y sumas. No valida duplicados, plazos ni credenciales SOL |
| `sunat.Production` | Servicio real | Emisión con efectos tributarios |

Crea un cliente y un motor por ambiente. Pueden compartir el almacén. Cada registro conserva su ambiente y el motor solo toma los de su cola. Una factura simulada no se convierte en una factura real.

## Provoca un corte después de enviar

Desde la raíz del repositorio, inicia el simulador en una terminal.

```sh
go run ./cmd/intio-sim -addr 127.0.0.1:8090
```

Usa `sunat.Simulated` y `BillURL` igual a `http://127.0.0.1:8090` en tu aplicación. En otra terminal, programa la falla antes de enviar una factura nueva.

```sh
curl -d '{"kind":"drop_after"}' http://127.0.0.1:8090/_sim/faults
```

Después del envío, ejecuta `curl http://127.0.0.1:8090/_sim/records`. La factura ya figura en el simulador aunque el motor la vea como `uncertain`. Deja correr `Run` hasta recuperar la constancia.

El [inicio rápido](https://docs.keltam.com/intio/docs/quickstart/) abre su propio servidor. Para provocar el mismo corte allí, añade `simulador.Next(intiotest.Fault{Kind: intiotest.DropAfter})` antes de emitir. Amplía el tiempo de espera y cancela solo al recibir `document.accepted`. El primer aviso será de incertidumbre.

## Monta el simulador en tu ambiente de pruebas

La imagen `ghcr.io/keltam-labs/intio-sim` escucha en el puerto 8090. Con `-data` recuerda lo registrado si se reinicia, y así puedes anular después lo que ya aceptó.

```sh
docker run -p 127.0.0.1:8090:8090 -v intio-sim:/data ghcr.io/keltam-labs/intio-sim:v0.3.1 -data /data/sim.jsonl
```

Déjalo en la red privada, porque su control no pide clave. Usa un solo proceso por archivo. `GET /_sim/health` responde 200 cuando está listo.

## Fallas disponibles

Cada llamada al servicio consume una falla en orden. Una consulta también cuenta.

| `kind` | Resultado |
| --- | --- |
| `down` | HTTP 503 sin registrar |
| `drop_before` | Corta antes de registrar |
| `drop_after` | Registra y corta la conexión |
| `reject` | CDR de rechazo |
| `reject_fault` | Rechazo mediante SOAP Fault |
| `observe` | Aceptación con observación |
| `bad_credentials` | Error de autenticación |
| `duplicate` | Número ya registrado |
| `unreadable_cdr` | Registra y entrega una constancia dañada |
| `processing` | El ticket de la baja o la guía sigue en proceso durante dos consultas |
| `slow` | Demora la respuesta según `delay` |

Puedes fijar `code` en rechazos y observaciones, o añadir `"delay":"5s"` a cualquier falla. Para vaciar los registros y las fallas del simulador de prueba, envía un POST a `/_sim/reset`.
