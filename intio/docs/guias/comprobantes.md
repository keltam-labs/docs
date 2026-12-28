# Tipos de comprobantes

Prepara una factura, una boleta, una nota o un comprobante de retención o percepción. Calcula los importes antes de reservar el documento para el envío.

## Factura o boleta

Usa un puntero a `cpe.Invoice`. La serie tiene cuatro letras mayúsculas o dígitos. El número va de 1 a 99 999 999.

| Tipo | Serie | Cliente |
| --- | --- | --- |
| `cpe.Factura` (01) | Empieza con F | `Customer.Identity` debe ser `cpe.RUC` |
| `cpe.Boleta` (03) | Empieza con B | Para importes mayores de S/ 700, Intio exige identificar al cliente |

Indica la fecha en `IssueDate`, la moneda en `Currency` (`cpe.PEN`, `cpe.USD`, `cpe.EUR` o `cpe.GBP`) y al menos una línea. Puedes agregar una orden de compra en `PurchaseOrder` y citar guías existentes en `Waybills`.

Un comprobante que emitiste en contingencia conserva su serie numérica, como `0001`.

## Precio, IGV y descuentos

Usa `decimal.Decimal` de `github.com/shopspring/decimal`. Elige un solo importe unitario positivo por línea.

- `UnitPrice` incluye IGV. En la [primera factura](https://docs.keltam.com/intio/docs/quickstart/), diez unidades a S/ 15 suman S/ 150.
- `UnitValue` excluye IGV. Diez unidades gravadas de valor S/ 15 suman S/ 177 con la tasa predeterminada del 18 %.

`Discount` corresponde a toda la línea y sigue el mismo criterio que el precio elegido. Para operaciones gravadas, exoneradas o inafectas usa `cpe.Taxed`, `cpe.Exempt` o `cpe.Unaffected`. Para una bonificación gratuita, usa `cpe.FreeBonus` y un `UnitValue` referencial sin descuento.

Llama a `factura.Calculate()` para obtener los totales y el error de validación. Si tu sistema ya calculó el total, ponlo en `ExpectedTotal`. Un valor distinto de cero obliga a que coincida antes de firmar.

## Descuentos globales, cargos y anticipos

| Campo | Efecto |
| --- | --- |
| `Discount` | Descuento sin IGV sobre toda la venta. Baja la base gravada |
| `FinalDiscount`, `Charge` | Se restan o suman al total, sin cambiar los impuestos |
| `Prepayments` | Descuenta anticipos ya facturados. Indica el comprobante, el importe con IGV y su afectación |

Una nota admite `Charge`, pero no descuentos globales: pon en cada línea el importe ya descontado.

## Exportación y otros impuestos

- **Exportación:** elige `Operation`, por ejemplo `cpe.ExportGoods`, y usa `cpe.Export` en todas las líneas. Los servicios que se usan en el exterior llevan `UseCountry`.
- **IVAP:** usa `cpe.IVAP` en todas las líneas.
- **ISC:** completa `ISC` en la línea con su sistema de cálculo y su tasa o monto.
- **Bolsas de plástico:** `BagTax` es el ICBPER por bolsa. Se cobra aparte del precio.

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

Para transporte de carga (`cpe.CargoDetraction`, 027), agrega `Cargo` a cada línea. Indica origen y destino con ubigeo y dirección, detalle del viaje y los tres valores en soles de servicio, carga efectiva y carga nominal. Para recursos hidrobiológicos (`cpe.FishingDetraction`, 004), agrega `Fishing`.

## Percepción y retención en la factura

`Perception` cobra la percepción junto con la venta: elige su régimen y, si no es en soles, el tipo de cambio. `RetentionRate` informa que tu cliente retiene 3 o 6 %. Ninguna cambia el total de la factura.

## Notas de crédito y débito

Pasa un `*cpe.Note` a `Submit`. Indica el documento original en `Affected` con su `cpe.ID`. Asigna a la nota su propia numeración, con serie F o B según el original. Incluye cliente, moneda, fecha, líneas, motivo en `Reason` y código en `ReasonCode`.

| Tipo | Motivos admitidos |
| --- | --- |
| `cpe.CreditNote` (07) | 01 a 13 del catálogo 09 |
| `cpe.DebitNote` (08) | 01 a 03, 11 y 12 del catálogo 10 |

La nota con `cpe.NewTerms` (13) corrige las fechas o los importes de las cuotas: lleva `Installments` y ninguna línea.

## Comprobantes de retención y de percepción

Si tu empresa es agente de retención o de percepción, pasa un `*cpe.Withholding` a `Submit`.

```go
func retencion(proveedor cpe.Customer, hoy cpe.Date) *cpe.Withholding {
  return &cpe.Withholding{
    Type: cpe.RetentionVoucher, Series: "R001", Number: 1, IssueDate: hoy,
    Party: proveedor, Regime: cpe.RetentionThree,
    Documents: []cpe.WithheldDocument{{
      Reference: cpe.Reference{Type: cpe.Factura, Number: "F001-25"},
      IssueDate: hoy, Currency: cpe.PEN, Total: decimal.NewFromInt(1180),
      Payment: decimal.NewFromInt(1180), PaymentDate: hoy,
    }},
  }
}
```

La serie de retención empieza con R y la de percepción (`cpe.PerceptionVoucher`), con P. `Payment` es el importe antes de retener o percibir. Un comprobante en otra moneda lleva `ExchangeRate`.

Para anular un comprobante aceptado, revisa el procedimiento de [baja](https://docs.keltam.com/intio/docs/guias/bajas/).
