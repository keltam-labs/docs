# Varias empresas y certificados

Usa un motor por ambiente y entrega el certificado de cada empresa cuando Intio lo pida.

## Vincula el identificador al RUC

El primer argumento después del contexto en `Submit` identifica a la empresa en tu aplicación. Mantén estable esa relación. Si el RUC cambia después de firmar, el motor detiene el envío y deja el registro en `review`.

Configura `Companies` con una función que busque los datos por ese identificador. En este ejemplo, `leer` recupera y descifra los datos desde tu propio almacén.

```go
type datosEmpresa struct {
  emisor                         cpe.Issuer
  p12                            []byte
  claveP12, usuarioSOL, claveSOL string
}


func empresas(leer func(context.Context, string) (datosEmpresa, error)) intio.Companies {
  return intio.CompaniesFunc(func(ctx context.Context, id string) (sunat.Company, error) {
    d, err := leer(ctx, id)
    if err != nil {
      return sunat.Company{}, err
    }
    clave, cert, err := sunat.LoadPKCS12(d.p12, d.claveP12)
    if err != nil {
      return sunat.Company{}, err
    }
    return sunat.Company{
      Issuer: d.emisor, Certificate: cert, Key: clave,
      SOLUser: d.usuarioSOL, SOLPassword: sunat.Secret(d.claveSOL),
    }, nil
  })
}
```

Completa `cpe.Issuer` con `RUC`, `Name` y `Address`. Usa un usuario SOL secundario sin anteponer el RUC. La clave de firma debe ser RSA y corresponder al certificado. También puedes suministrar un `crypto.Signer`.

## Comprueba antes de emitir

`motor.Check(ctx, empresaID)` valida al emisor y el certificado. Devuelve su vencimiento y un error. Si hay servicio de consulta, también prueba las credenciales consultando F001-1 sin emitir. Comprueba el error incluso cuando recibas una fecha.

Guarda el archivo y las claves cifrados fuera de Intio. Evita incluirlos en los errores de tu función. Si recibes `company.paused`, corrige el acceso y llama a `motor.Resume(ctx, empresaID)`. Las demás empresas siguen trabajando.

[Revisa qué valida cada ambiente](https://docs.keltam.com/intio/docs/guias/ambientes/).
