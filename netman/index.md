# APIs REST en Go con reglas verificables, para agentes

Declara rutas con directivas y genera el código repetitivo. Comprueba nombres, estructura y contratos con diagnósticos deterministas. Crea features y piezas desde el CLI o el MCP de desarrollo.

[Inicio rápido](https://docs.keltam.com/netman/docs/quickstart/) · [Conectar el MCP](https://docs.keltam.com/netman/docs/quickstart/#2-conecta-el-mcp-de-desarrollo)

## Una regla que se puede ejecutar

Una instrucción en `AGENTS.md` o en un prompt depende de que el agente la recuerde al editar. Netman comprueba el código al generar. Un prefijo de controller debe empezar con `/`. Si falta, la generación falla y el CLI indica la ubicación y la corrección.

```go
//netman:prefix hello
```

**Salida del CLI · netman ./...**

```text
internal/hello/api/hello_controller.go:11:1: netman: //netman:prefix takes one path that starts with / and does not end with /, as in //netman:prefix /users (NT101)
```

## Qué aporta netman

Directivas y generación

Declara rutas sobre métodos Go. Netman genera el cableado HTTP, OpenAPI y un cliente tipado para pruebas en memoria. [Directivas](https://docs.keltam.com/netman/docs/directivas/)

Validación determinista

Los errores de contrato detienen la generación y los avisos señalan reglas de arquitectura. Usa los códigos NT para buscar la causa y corregirla. [Reglas y diagnósticos](https://docs.keltam.com/netman/docs/reglas/diagnosticos/)

CLI y MCP de desarrollo

Inicializa con `netman init`, crea piezas con `netman new` y consulta rutas, planes y diagnósticos con herramientas tipadas por stdio. [MCP de desarrollo](https://docs.keltam.com/netman/docs/mcp/desarrollo/)

## De la instrucción a la validación

1. **El humano pide un cambio**  
   «Crea la feature orders».
2. **El agente invoca el MCP o el CLI**  
   Usa la herramienta `new` o `netman new`.
3. **Se genera la estructura**  
   Los paquetes de la feature quedan listos para implementar.
4. **Netman y Go validan**  
   El agente ejecuta `go generate ./...` y `go test ./...`.

## Instala netman

Con Go 1.26 o superior y acceso de lectura al módulo privado:

```sh
export GOPRIVATE="${GOPRIVATE:+$GOPRIVATE,}github.com/keltam-labs/netman"
go install github.com/keltam-labs/netman/cmd/netman@v0.1.0
```

[Inicio rápido](https://docs.keltam.com/netman/docs/quickstart/) · [Licencia y soporte](https://docs.keltam.com/netman/docs/referencia/licencia/) ·
