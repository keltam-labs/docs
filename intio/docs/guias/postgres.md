# PostgreSQL y transacciones

Guarda la venta, el correlativo y el comprobante en una sola transacción. Si falla la firma, puedes revertir toda la operación.

## Prepara el almacén

Abre un `*sql.DB` con el controlador de PostgreSQL de tu aplicación. Crea el almacén con `almacen := postgres.New(db)` y comprueba el error de `almacen.Migrate(ctx)` antes de iniciar el motor.

La migración crea `intio_records`, `intio_events` e `intio_pauses`. Puedes ejecutarla en cada arranque. Si administras el esquema por separado, incorpora `postgres.Schema` a tus migraciones.

Asigna el almacén a `intio.Config.Store`. Tu aplicación sigue a cargo de cerrar la conexión.

## Confirma todo junto

En este ejemplo, tu función `guardarVenta` reserva el número, lo asigna a la factura y guarda la venta usando la misma transacción. El motor debe usar la misma base.

```go
func cerrarVenta(ctx context.Context, db *sql.DB, motor *intio.Engine,
  empresaID, ventaID string, factura *cpe.Invoice,
  guardarVenta func(context.Context, *sql.Tx, *cpe.Invoice) error,
) (intio.Record, error) {
  tx, err := db.BeginTx(ctx, nil)
  if err != nil {
    return intio.Record{}, err
  }
  defer tx.Rollback()


  if err := guardarVenta(ctx, tx, factura); err != nil {
    return intio.Record{}, err
  }
  r, err := motor.Submit(postgres.WithTx(ctx, tx), empresaID, ventaID, factura)
  if err != nil {
    return intio.Record{}, err
  }
  if err := tx.Commit(); err != nil {
    return intio.Record{}, err
  }
  return r, nil
}
```

`Submit` no llama a SUNAT. Ejecuta `Run` con un contexto independiente, fuera de la transacción. Si se corta la conexión al confirmar, verifica la venta antes de asignar otro número.

## Comparte la cola

Varios procesos pueden usar la misma base. Cada uno reserva los registros que procesa. Si un proceso se detiene durante el envío, otro podrá [recuperar el registro](https://docs.keltam.com/intio/docs/conceptos/recuperacion/) al vencer la reserva.

Para otro motor de base de datos, implementa `intio.Store` y verifica su contrato con `intiotest.TestStore`.
