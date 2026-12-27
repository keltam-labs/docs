# Inicio rápido

Firma tu primera factura y recibe una constancia del simulador local. La prueba no tiene validez tributaria.

## Prepara el proyecto

Usa Go 1.26 o superior. Necesitas conexión para descargar las dependencias. La prueba usa un puerto local, un certificado temporal y una cola en memoria.

```sh
mkdir prueba && cd prueba
go mod init example.com/prueba
go get github.com/keltam-labs/intio@latest
```

## Crea main.go

Copia este archivo completo. El cliente apunta al simulador que arranca el propio programa.

**main.go**

```go
// primera-factura emite una factura contra una SUNAT simulada: no necesita
// certificado, base de datos ni internet, y no tiene validez tributaria.
package main


import (
  "context"
  "fmt"
  "log"
  "time"


  "github.com/shopspring/decimal"


  "github.com/keltam-labs/intio"
  "github.com/keltam-labs/intio/cpe"
  "github.com/keltam-labs/intio/intiotest"
  "github.com/keltam-labs/intio/sunat"
)


func main() {
  ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
  defer cancel()


  simulador := intiotest.NewServer()
  defer simulador.Close()


  clave, certificado, err := intiotest.NewCertificate("20000000001", "MI EMPRESA S.A.C.")
  if err != nil {
    log.Fatal(err)
  }
  empresa := sunat.Company{
    Issuer:      cpe.Issuer{RUC: "20000000001", Name: "MI EMPRESA S.A.C.", Address: "AV. UNO 123"},
    Certificate: certificado, Key: clave,
    SOLUser: "MODDATOS", SOLPassword: "MODDATOS",
  }


  cliente, err := sunat.NewClient(sunat.Config{Environment: sunat.Simulated, BillURL: simulador.URL})
  if err != nil {
    log.Fatal(err)
  }
  motor, err := intio.New(intio.Config{
    Client: cliente,
    Store:  intiotest.NewStore(), // en memoria: solo para pruebas
    Companies: intio.CompaniesFunc(func(context.Context, string) (sunat.Company, error) {
      return empresa, nil
    }),
    OnEvent: func(_ context.Context, e intio.Event) error {
      fmt.Println("aviso:", e.Type, e.Number)
      cancel() // basta con el primero
      return nil
    },
  })
  if err != nil {
    log.Fatal(err)
  }


  registro, err := motor.Submit(ctx, "empresa-1", "venta-1", &cpe.Invoice{
    Type: cpe.Factura, Series: "F001", Number: 1, IssueDate: cpe.DateOf(time.Now()), Currency: cpe.PEN,
    Customer: cpe.Customer{Identity: cpe.RUC, Number: "20131312955", Name: "CLIENTE"},
    Lines: []cpe.Line{{
      Description: "Aceite 1 L", Quantity: decimal.NewFromInt(10), UnitPrice: decimal.NewFromInt(15), Affectation: cpe.Taxed,
    }},
  })
  if err != nil {
    log.Fatal(err)
  }
  fmt.Println("firmada:", registro.Number, registro.State)


  if err := motor.Run(ctx); err != nil {
    log.Fatal(err)
  }
  registro, err = motor.Get(context.Background(), "empresa-1", registro.ID)
  if err != nil {
    log.Fatal(err)
  }
  fmt.Println("SUNAT respondió:", registro.State, registro.Message)
}
```

## Ejecuta y compara

```sh
go mod tidy
go run .
```

**Salida**

```text
firmada: F001-1 queued
aviso: document.accepted F001-1
SUNAT respondió: accepted SIMULADO, sin validez tributaria: el comprobante F001-1 ha sido aceptado
```

1. `Submit` firma F001-1 y la deja en `queued`. El cliente compra diez unidades a S/ 15 cada una, con IGV incluido.
2. `Run` envía el ZIP. Cuando llega `document.accepted`, el ejemplo cancela el contexto para terminar.
3. `Get` usa otro contexto para leer el estado y el mensaje guardados.

Si ya tienes el repositorio, ejecuta `go run ./examples/primera-factura` desde la raíz.

En una aplicación, mantén `Run` activo y guarda los registros en [PostgreSQL](https://docs.keltam.com/intio/docs/guias/postgres/). Para probar un corte, consulta las [fallas del simulador](https://docs.keltam.com/intio/docs/guias/ambientes/).
