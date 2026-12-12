# Generar la aplicación

Cómo actualizar y comprobar los archivos generados de tu aplicación.

## Una línea

Todo empieza en el `//go:generate` del paquete de `main`, que escribe `netman init`:

**cmd/server/main.go**

```go
// Command server is an HTTP API built with netman.
//
//go:generate go run github.com/keltam-labs/netman/cmd/netman ../../...
package main


import "github.com/keltam-labs/netman"


func main() { netman.Run() }
```

Ejecuta `go generate ./...` desde la raíz del módulo después de cambiar tus rutas, tipos o configuración. El comando actualiza los archivos de la API, el cliente de pruebas y la descripción OpenAPI.

**Terminal**

```
$ go generate ./...
```

## Archivos generados

| Herramienta | Entrada de tu aplicación | Archivo y contenido | Dónde |
| --- | --- | --- | --- |
| **tagman** | los tags `validate` | `tagman_gen.go`, con un `Validate()` por struct | en cada paquete con tags `validate` |
| **newman** | `newman.yaml`, los structs módulo y los constructores | `newman_structs_gen.go`, con los constructores de los módulos desde structs | en cada paquete con structs módulo |
|  |  | `newman_gen.go`, el contenedor y el scope | en el paquete de `main` |
| **netman** | las directivas `//netman:`, los `In` y `Out`, `NetmanConfig` | `netman_gen.go`, `netman_gen_test.go`, `netman_scope_gen.go` y `openapi.json` | en el [paquete de salida](https://docs.keltam.com/netman/docs/directivas/generacion/#el-paquete-de-salida): el paquete `main` que llama a `netman.Run` |

Los generados del servidor quedan en `cmd/server`. Los de cada módulo o DTO quedan en su propio paquete bajo `internal`.

### Todo o nada

- **Con un error, no escribe ningún archivo.** Los diagnósticos de tagman (TMxxx), newman (NMxxx) y netman (NTxxx) salen en la misma lista, con su código. Los avisos no impiden generar: NT006, NT008, NT107, NT108, NT206, NT207, NT401 y NT402 de netman, o NM603 de newman.
- **Un archivo que ya tiene lo que netman generaría no se reescribe.**
- **Un archivo generado desactualizado que ya no compila no impide regenerar.** Si cambias una firma y `netman_gen.go` queda roto, `go generate` lo arregla.
- **Los generados obsoletos se retiran al generar.** Un archivo generado que quedó donde ya no corresponde se borra al escribir (el estado `removed` de la salida `-json`), y `-check` lo informa como `stale`. Cuando netman borra un `netman_gen.go` que quedó en otro paquete, borra el `openapi.json` de al lado solo si lo generó él. Si el paquete de salida cambia, borra lo que generó en el anterior, `netman_scope_gen.go` incluido. También borra el `newman_gen.go` que quedó allí si el paquete no declara `NewmanApplication`. Los archivos propios del paquete de salida se conservan. Ver [Borrados durante go generate](https://docs.keltam.com/netman/docs/referencia/limites/#borrados-durante-go-generate).

`tagman_gen.go`, `newman_gen.go`, `newman_structs_gen.go`, `netman_gen.go`, `netman_gen_test.go`, `netman_scope_gen.go` y `openapi.json` se versionan en el repo, pero no se editan a mano: cambias tu código y vuelves a generar. `netman -check ./...` en CI falla si alguno quedó desactualizado o falta. Hace falta, porque `main` compila sin ellos: un binario sin `netman_gen.go` sale con 1 al arrancar (`netman: no application is registered`). Un `openapi.json` donde va el de netman que netman no generó es NT009: netman no genera nada hasta que lo muevas o le cambies el nombre.

### El paquete de salida

netman genera la aplicación en el **paquete de salida**: el paquete `main` de los analizados que llama a `netman.Run` (con el nombre con el que importa `github.com/keltam-labs/netman`; un import `_` o `.` no cuenta). `main` solo llama a `netman.Run()`, así que compila antes de que exista ningún archivo generado. Puedes ejecutar netman desde el directorio de `main` o desde la raíz del módulo con `main` en `cmd/server`:

```plaintext
app/
├── go.mod
├── newman.yaml
├── cmd/server/main.go        func main() { netman.Run() }
└── internal/hello/
```

Desde `app/`, `go run github.com/keltam-labs/netman/cmd/netman ./...` escribe `netman_gen.go`, `netman_gen_test.go`, `netman_scope_gen.go`, `newman_gen.go` y `openapi.json` en `cmd/server/`, y `netman -check ./...` desde la raíz termina con 0. El `//go:generate` de `cmd/server/main.go` tiene que llegar a los mismos paquetes: `../../...`. Consulta el árbol completo en [Estructura](https://docs.keltam.com/netman/docs/guias/estructura/).

Si netman no encuentra un paquete de salida, no genera (NT012). Pasa cuando corre donde `./...` no llega a `main`, como desde `internal/hello/api` (código de salida 1):

```plaintext
netman: no package main among the analyzed packages calls netman.Run; netman generates the application in the one that does (NT012)
  write main as: func main() { netman.Run() }
  if main calls os.Exit(serve()), replace it with netman.Run()
  netman ./... analyzes the packages below the current directory: run it from the directory of main or from the root of the module
```

Con dos aplicaciones bajo el mismo directorio también sale NT012. CI corre `-check` por aplicación, nombrando sus paquetes (con `cmd/server` y `cmd/admin`):

```plaintext
netman: packages example.com/app/cmd/admin, example.com/app/cmd/server call netman.Run; netman generates one application per run (NT012)
  name the packages of one application, as in netman ./cmd/api ./internal/...
```

Con `netman -check ./cmd/server ./internal/...`, termina con 0. Un `main.go` a medio escribir da un error de sintaxis antes de validar la entrada o un `NewmanScope` propio.

### Los patrones

Sin paquetes, `netman` analiza solo `.`, como el comando `go`; por eso la línea de `//go:generate` en `cmd/server` pasa `../../...`. Si un paquete del módulo con directivas `//netman` quedó fuera de los patrones, y los analizados lo importan o está bajo el directorio actual, netman genera igual y lo avisa (NT008): sus rutas no se sirven. Los flags (`-check`, `-dry-run`, `-json`, `-inspect`, `-tags`, `-explain`) están en la [referencia de la CLI](https://docs.keltam.com/netman/docs/cli/).

## Lo que se genera

`netman_gen.go` conecta tus rutas con sus handlers. En las pruebas puedes usar `netmanHandler()` con `httptest` y obtener la configuración de tu servidor con `netmanConfig()`. Ambos usos se muestran en [Pruebas](https://docs.keltam.com/netman/docs/guias/pruebas/).

Además:

- `netman_gen_test.go` declara `newNetmanClient()`, el cliente con un método por ruta para las pruebas (ver [Pruebas](https://docs.keltam.com/netman/docs/guias/pruebas/)).
- `netman_scope_gen.go` declara `NewmanScope(ctx context.Context, r *http.Request)`: lo que trae cada petición al scope de newman (ver [Módulos e inyección](https://docs.keltam.com/netman/docs/guias/modulos/#newmanscope-lo-que-trae-cada-petici%C3%B3n)). La aplicación no lo declara; si lo hace, es el error NT010.
- `openapi.json` describe la API en OpenAPI 3.1 (ver [OpenAPI](https://docs.keltam.com/netman/docs/guias/openapi/)).

## Nombres reservados

- Una app de netman **no declara `NewmanApplication`** (NT004): su entrada es `netman.Run()`.
- Los identificadores `serve`, `newNetmanClient` y los que empiezan con `netman` están reservados en el paquete de `main`, también en sus pruebas (NT005). Real, al añadir `func netmanEditor() {}` al final de `cmd/server/main_test.go`:

  ```plaintext
  cmd/server/main_test.go:37:6: netman: netmanEditor is reserved for code generated by netman; rename it (NT005)
  ```
- **Una referencia al antiguo `serve()`** es un error (NT011) en el código del paquete de salida y en sus pruebas; un `serve` que declara una función de una prueba no cuenta.
- **`netman.Register` y `netman.App` son del código generado**: usarlos en el paquete de salida o en sus pruebas es un error (NT014). Usa `netman.Run()` como punto de entrada. Real, con `netman.Register(netman.App{})` en `main`:

  ```plaintext
  cmd/server/main.go:9:2: netman: netman.Register is for code generated by netman; delete this use (NT014)
    netman_gen.go registers the application; main calls netman.Run()
  cmd/server/main.go:9:18: netman: netman.App is for code generated by netman; delete this use (NT014)
    netman_gen.go registers the application; main calls netman.Run()
  ```

## Límites

Consulta las [restricciones de generación](https://docs.keltam.com/netman/docs/referencia/limites/#compatibilidad-con-tagman-y-newman).

## Ver también

[Tutorial: instalación y primer proyecto](https://docs.keltam.com/netman/docs/tutorial/01-instalacion/)netman init, la estructura que genera y el primer go generate.

[Módulos e inyección](https://docs.keltam.com/netman/docs/guias/modulos/)Lo que lee newman: newman.yaml y los structs módulo.

[Referencia: CLI](https://docs.keltam.com/netman/docs/cli/)-check, -dry-run, -json, -inspect y -explain.

[Referencia: gen como librería](https://docs.keltam.com/netman/docs/referencia/gen/)El mismo generador desde otro programa.
