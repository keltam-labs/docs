# Configuración del motor y del cliente

Crea primero el cliente de SUNAT. El motor hereda su ambiente y usa el almacén y las empresas que le entregues.

## sunat.Config

`sunat.NewClient(config)` devuelve `(*sunat.Client, error)`. Puedes compartir el cliente entre empresas y goroutines.

| Campo | Tipo y comportamiento |
| --- | --- |
| `Environment` | `sunat.Environment` obligatorio. Elige `sunat.Simulated`, `sunat.Beta` o `sunat.Production` |
| `BillURL` | `string`. Servicio de envío y consulta de tickets. Obligatorio en el simulador |
| `WithholdingURL` | `string`. Servicio de retenciones y percepciones. Si se omite, es el de SUNAT o, con `BillURL`, esa misma dirección |
| `WaybillURL`, `TokenURL` | `string`. API de guías y la que da su token. Van juntas. El simulador usa `BillURL` y la beta no tiene |
| `ConsultURL` | `string`. Servicio de consulta del CDR de un comprobante |
| `Transport` | `http.RoundTripper`. Si se omite, se usa el transporte HTTP predeterminado |
| `Timeout` | `time.Duration` por llamada. Si es cero o negativo, 90 segundos |

En el simulador, `ConsultURL` toma el valor de `BillURL` si se omite. En beta no hay consulta predeterminada. En producción se configura la consulta de SUNAT si ambas direcciones están vacías. Si sustituyes solo `BillURL` en producción, `CanConsult()` devuelve `false`.

El cliente exige HTTPS excepto en el simulador. Rechaza direcciones con credenciales y no sigue redirecciones. El simulador no admite dominios de SUNAT. Beta y producción comprueban que el servidor de SUNAT no sea del ambiente contrario.

## intio.Config

`intio.New(config)` devuelve `(*intio.Engine, error)`. Requiere los tres primeros campos.

| Campo | Tipo y comportamiento |
| --- | --- |
| `Client` | `*sunat.Client`. Fija el ambiente |
| `Companies` | `intio.Companies`. Busca al emisor por identificador |
| `Store` | `intio.Store`. Conserva registros, eventos y pausas |
| `OnEvent` | `func(context.Context, intio.Event) error`. Si es `nil`, no se guardan eventos |
| `Logger` | `*slog.Logger`. Por defecto, `slog.Default()` |
| `Workers` | `int`. Hasta 4 registros a la vez si el valor es cero o negativo |
| `Pace` | `time.Duration`. Con cero, 3 segundos entre llamadas por proceso en beta y producción, sin espera en el simulador. Un valor negativo elimina la espera |
| `PollInterval` | `time.Duration`. Busca trabajo cada 5 segundos si el valor es cero o negativo |
| `Risk` | `time.Duration`. Avisa 24 horas antes del vencimiento si el valor es cero o negativo |
| `FirstVoid` | `int`. Primer correlativo diario para bajas. Por defecto, 1 |

## Configuración mínima con eventos

```go
func nuevoMotor(cliente *sunat.Client, empresas intio.Companies, almacen intio.Store,
  avisar func(context.Context, intio.Event) error,
) (*intio.Engine, error) {
  return intio.New(intio.Config{
    Client: cliente, Companies: empresas, Store: almacen, OnEvent: avisar,
  })
}
```

`Workers` controla la concurrencia. Aumentarlo no elimina la separación entre llamadas de `Pace`. Consulta [cómo responde el motor a una caída](https://docs.keltam.com/intio/docs/conceptos/recuperacion/).
