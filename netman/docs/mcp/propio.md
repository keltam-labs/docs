# MCP propio en memoria

Genera y ejecuta el MCP del módulo con un grafo propio.

## 1. Prepara el comando

`netman init` crea `cmd/server` y `cmd/mcp`. En un módulo con una API de netman existente, elige un destino nuevo o vacío y ejecuta este comando desde la raíz. Crea el comando MCP y prepara sus dependencias de Go.

```sh
netman mcp init ./cmd/mcp
```

**cmd/mcp/main.go**

```go
// Command mcp serves the application's MCP operations.
//
//go:generate go run github.com/keltam-labs/netman/cmd/netman mcp generate .
package main


import "github.com/keltam-labs/netman"


func main() { netman.RunMCP() }
```

Las rutas marcadas con `//netman:mcp` y los métodos de structs MCP se registran juntos. El saludo de la aplicación inicial ya está marcado.

## 2. Configura quién puede llamar

El hook inicial deniega el acceso y devuelve un error antes de que el servidor escuche.

**cmd/mcp/mcp.go**

```go
//netman:mcp /mcp
package main


import (
  "context"
  "errors"
  "net/http"


  "github.com/keltam-labs/netman/mcp"
)


func NetmanMCP(c *mcp.Config) error {
  c.Authenticate = func(*http.Request) (mcp.Principal, string, error) {
    return mcp.Principal{}, "", errors.New("authentication is not configured")
  }
  c.Authorize = func(context.Context, mcp.Principal, mcp.Operation) bool { return false }
  return errors.New("configure MCP Authenticate and Authorize before serving")
}
```

Configura `Authenticate` para verificar la identidad y `Authorize` para decidir qué puede listar y ejecutar cada actor. La política vuelve a evaluarse en cada llamada. Consulta [Autenticación y autorización](https://docs.keltam.com/netman/docs/mcp/autenticacion/).

## 3. Genera y conecta

```sh
go generate ./...
go run ./cmd/mcp
```

Conecta tu cliente Streamable HTTP a `http://127.0.0.1:8081/mcp` con la credencial esperada por tu hook. Puedes listar y llamar a `hello_greet` con `{"path":{"name":"mundo"}}` sin arrancar la API. Los guards y middlewares de cada ruta también se aplican cuando la llamas desde MCP. Un `NetmanConfig` en `cmd/mcp` puede cambiar la dirección y los middlewares globales. `netman dev` sigue sirviendo la API con recarga.

Cada proceso tiene sus propios singletons. Los providers compartidos deben estar en paquetes importables. Los métodos de structs pueden recibir el contexto de llamada mediante Newman y `mcp.PrincipalFromContext` permite leer la identidad verificada.

## 4. Comprueba el catálogo

```sh
netman mcp generate -check ./cmd/mcp
netman mcp inspect ./cmd/mcp
```

El JSON v1 incluye módulo, paquete, montaje y operaciones con sus contratos. El catálogo describe las declaraciones. El hook puede ajustar los nombres, añadir operaciones y decidir qué ve cada actor durante la ejecución.
