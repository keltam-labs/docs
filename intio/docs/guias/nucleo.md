# Usar solo el núcleo

Usa cpe y sunat si tu aplicación ya guarda documentos, controla plazos y recupera envíos inciertos.

## Firma y guarda antes de enviar

Prepara una [empresa con certificado](https://docs.keltam.com/intio/docs/guias/empresas/) y un cliente del ambiente correcto. La función `guardar` debe conservar el documento firmado de forma duradera. Incluye el ambiente en la identificación del registro.

```go
func enviar(ctx context.Context, cliente *sunat.Client, empresa sunat.Company,
  doc cpe.Document, guardar func(sunat.Environment, sunat.Signed) error,
) (sunat.CDR, error) {
  firmado, err := sunat.Prepare(doc, empresa)
  if err != nil {
    return sunat.CDR{}, fmt.Errorf("preparar: %w", err)
  }
  if err := guardar(cliente.Environment(), firmado); err != nil {
    return sunat.CDR{}, fmt.Errorf("guardar: %w", err)
  }
  return cliente.SendBill(ctx, empresa, firmado)
}
```

Para facturas, boletas y notas, `sunat.Prepare` valida, calcula los totales y devuelve el XML firmado, el ZIP, el resumen de la firma y los datos del QR. Usa esta función de ejemplo solo para el primer envío.

## Interpreta el resultado

Los errores de preparación o almacenamiento detienen la operación antes de llamar a SUNAT. Si `SendBill` devuelve un error, consulta [su clase y la acción indicada](https://docs.keltam.com/intio/docs/referencia/errores/). Si devuelve un CDR sin error, guarda `cdr.Raw` y comprueba `cdr.Accepted()` o `cdr.Rejected()`. Un rechazo también puede llegar sin error de transporte.

Ante un envío incierto, usa `cliente.GetStatusCDR(ctx, empresa, firmado.ID)` si `cliente.CanConsult()`. Revisa `status.Code`, `status.Message` y `status.CDR`. La ausencia de constancia por sí sola no prueba que el envío haya fallado.

Si corresponde reenviar, recupera el `sunat.Signed` guardado y llama directamente a `SendBill`. Firmar de nuevo cambiaría el archivo.

## Bajas

Para una baja preparada y firmada usa `SendSummary`, conserva el ticket y consulta `cliente.GetStatus(ctx, empresa, ticket, firmado.ID)`. Un CDR nulo sin error indica que sigue en proceso. Si prefieres delegar el seguimiento, usa [el motor de bajas](https://docs.keltam.com/intio/docs/guias/bajas/).
