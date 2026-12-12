# Tres usos de MCP

Dónde se ejecuta cada servidor MCP y qué puede hacer su cliente.

| Servidor | Dónde corre | Para qué sirve |
| --- | --- | --- |
| [De desarrollo](https://docs.keltam.com/netman/docs/mcp/desarrollo/) | `netman mcp dev`, por stdio desde el módulo Go | Un agente consulta el código, comprueba la generación y planifica o aplica scaffolding. |
| [Embebido](https://docs.keltam.com/netman/docs/mcp/) | En el servidor HTTP de la aplicación | Un cliente invoca operaciones de la API seleccionadas para MCP y las extensiones que registra la aplicación. |
| [Propio](https://docs.keltam.com/netman/docs/mcp/propio/) | En una entrada separada con `netman.RunMCP()` | Un cliente usa un endpoint MCP servido aparte, con su propio hook `NetmanMCP`. |

La aplicación decide qué operaciones expone y cómo las [autoriza](https://docs.keltam.com/netman/docs/mcp/autenticacion/). Para diseñar herramientas, recursos y prompts con structs Go, consulta [Extensiones](https://docs.keltam.com/netman/docs/mcp/extensiones/).
