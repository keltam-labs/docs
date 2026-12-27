# Tipos de comprobantes

Prepara una factura, una boleta o una nota. Calcula los importes antes de reservar el documento para el envío.

## Factura o boleta

Usa un puntero a `cpe.Invoice`. La serie tiene cuatro letras mayúsculas o dígitos. El número va de 1 a 99 999 999.

| Tipo | Serie | Cliente |
| --- | --- | --- |
| `cpe.Factura` (01) | Empieza con F | `Customer.Identity` debe ser `cpe.RUC` |
| `cpe.Boleta` (03) | Empieza con B | Para importes mayores de S/ 700, Intio exige identificar al cliente |

Indica la fecha en `IssueDate`, la moneda en `Currency` (`cpe.PEN` o `cpe.USD`) y al menos una línea. Puedes agregar una orden de compra en `PurchaseOrder` y citar guías existentes en `Waybills`.

## Precio, IGV y descuentos

Usa `decimal.Decimal` de `github.com/shopspring/decimal`. Elige un solo importe unitario positivo por línea.

- `UnitPrice` incluye IGV. En la [primera factura](https://docs.keltam.com/intio/docs/quickstart/), diez unidades a S/ 15 suman S/ 150.
- `UnitValue` excluye IGV. Diez unidades gravadas de valor S/ 15 suman S/ 177 con la tasa predeterminada del 18 %.

`Discount` corresponde a toda la línea y sigue el mismo criterio que el precio elegido. Para operaciones gravadas, exoneradas o inafectas usa `cpe.Taxed`, `cpe.Exempt` o `cpe.Unaffected`. Para una bonificación gratuita, usa `cpe.FreeBonus` y un `UnitValue` referencial sin descuento.

Llama a `factura.Calculate()` para obtener los totales y el error de validación. Si tu sistema ya calculó el total, ponlo en `ExpectedTotal`. Un valor distinto de cero obliga a que coincida antes de firmar.

## Venta al crédito

Sin cuotas, la factura es al contado. Para financiar los S/ 150 del ejemplo en dos cuotas, completa `Installments` antes de emitir.

```go
func financiar(f *cpe.Invoice) error {
  f.Installments = []cpe.Installment{
    {Due: f.IssueDate.AddDays(30), Amount: decimal.NewFromInt(75)},
    {Due: f.IssueDate.AddDays(60), Amount: decimal.NewFromInt(75)},
  }
  _, err := f.Calculate()
  return err
}
```

Las fechas deben ser posteriores a la emisión y crecer con cada cuota. Los importes son positivos, con hasta dos decimales. La suma no puede superar el total.

## Detracción

Solo en facturas, asigna a `Detraction` un `*cpe.Detraction` con `Code` del catálogo 54, `Percent` y `Account`. Si omites `Means`, se usa 001, depósito en cuenta. En dólares incluye `ExchangeRate` para calcular el importe en soles.

Para transporte de carga (`cpe.CargoDetraction`, 027), agrega `Cargo` a cada línea. Indica origen y destino con ubigeo y dirección, detalle del viaje y los tres valores en soles de servicio, carga efectiva y carga nominal.

## Notas de crédito y débito

Pasa un `*cpe.Note` a `Submit`. Indica el documento original en `Affected` con su `cpe.ID`. Asigna a la nota su propia numeración, con serie F o B según el original. Incluye cliente, moneda, fecha, líneas, motivo en `Reason` y código en `ReasonCode`.

| Tipo | Motivos admitidos |
| --- | --- |
| `cpe.CreditNote` (07) | 01 a 10 del catálogo 09 |
| `cpe.DebitNote` (08) | 01 a 03 del catálogo 10 |

Para anular un comprobante aceptado, revisa el procedimiento de [baja](https://docs.keltam.com/intio/docs/guias/bajas/).
