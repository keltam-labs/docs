# Guías de remisión

Emite la guía del remitente o la del transportista con el mismo motor.

## Carga las credenciales de la API

SUNAT recibe las guías por otra API. Cada empresa genera sus credenciales en el portal SOL, en «Credenciales de API SUNAT». Agrégalas a los datos que entrega `Companies`.

```go
sunat.Company{
  // Emisor, certificado y usuario SOL, como en las facturas.
  ClientID: d.clienteAPI, ClientSecret: sunat.Secret(d.secretoAPI),
}
```

`CheckWaybills` comprueba el usuario SOL y las credenciales sin emitir nada.

```go
err := motor.CheckWaybills(ctx, "empresa-1")
```

## Emite una guía

```go
guia := &cpe.Waybill{
  Type: cpe.SenderWaybill, Series: "T001", Number: 1,
  IssuedAt: time.Now(), StartDate: cpe.DateOf(time.Now()),
  Recipient:   cpe.Customer{Identity: cpe.RUC, Number: "20131312955", Name: "CLIENTE"},
  Reason:      cpe.Sale,
  Transport:   cpe.PrivateTransport,
  Origin:      cpe.Stop{Place: cpe.Place{Ubigeo: "150101", Address: "AV. ORIGEN 1"}},
  Destination: cpe.Stop{Place: cpe.Place{Ubigeo: "130101", Address: "AV. DESTINO 2"}},
  Weight:      decimal.NewFromInt(120),
  Items:       []cpe.Item{{Description: "Aceite 1 L", Quantity: decimal.NewFromInt(10)}},
  Vehicles:    []cpe.Vehicle{{Plate: "ABC123"}},
  Drivers: []cpe.Driver{{
    Identity: cpe.DNI, Number: "12345678",
    FirstName: "ANA", LastName: "PRUEBA", License: "Q12345678",
  }},
}
registro, err := motor.Submit(ctx, "empresa-1", "guia-1", guia)
```

En el transporte público, usa `cpe.PublicTransport` e indica `Carrier`. Los vehículos y conductores son opcionales, y `HandoverDate` es la fecha de entrega al transportista.

La guía del transportista usa `cpe.CarrierWaybill` y una serie que empieza con V. Lleva `Sender`, vehículos y conductores, y no lleva motivo ni modalidad. Si otra empresa de transporte te subcontrató, indícala en `Subcontractor`.

## Importación y exportación

Usa `cpe.Import` o `cpe.Exportation` y cita la declaración aduanera en `Related`, con el tipo `cpe.CustomsDeclaration` (DAM) o `cpe.SimplifiedDeclaration` (DS). Cada bien lleva `Customs`, con el número de la declaración y su serie. Si trasladas todo lo declarado, marca `FullDeclaration`.

## Espera el QR

SUNAT entrega el QR de una guía en su constancia. `Record.QR` está vacío hasta el evento `document.accepted`.

## Resuelve los casos dudosos

Si se corta la respuesta, se pierde el ticket. El motor reenvía el mismo archivo. Si SUNAT responde que la guía ya existe, queda en `review`: búscala en el portal SOL y usa `Resolve`.

Una guía no admite `Void`. Su baja se hace en el portal SOL.
