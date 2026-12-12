# Introducción

Elige cómo usar MCP con netman.

MCP (Model Context Protocol) permite que un cliente descubra herramientas, lea recursos y obtenga prompts de un servidor. Netman convierte rutas HTTP seleccionadas en herramientas MCP y genera operaciones propias a partir de métodos de structs con directivas.

| Forma | Cuándo usarla |
| --- | --- |
| Embebido en el servidor | La API y MCP comparten proceso y quieres reutilizar los guards y middlewares de la API. |
| MCP propio en memoria | Quieres desplegar el MCP con un grafo propio y ejecutar las rutas con la API apagada. |
| MCP de desarrollo | Quieres que un agente explore el código de una aplicación y compruebe su generación desde el entorno local. |

## Mapa de la sección

- [Exponer rutas](https://docs.keltam.com/netman/docs/mcp/exponer-rutas/), [Autenticación y autorización](https://docs.keltam.com/netman/docs/mcp/autenticacion/), [Ajustar las herramientas](https://docs.keltam.com/netman/docs/mcp/ajustar-herramientas/) para montar y configurar el servidor.
- [Herramientas, recursos y prompts propios](https://docs.keltam.com/netman/docs/mcp/extensiones/), [Escrituras con confirmación](https://docs.keltam.com/netman/docs/mcp/escrituras/), [Errores y límites](https://docs.keltam.com/netman/docs/mcp/errores-y-limites/) para añadir operaciones, confirmar cambios y revisar el contrato.
- [MCP propio en memoria](https://docs.keltam.com/netman/docs/mcp/propio/) para ejecutar el MCP del módulo de forma independiente.
- [Catálogo](https://docs.keltam.com/netman/docs/mcp/catalogo/) y [MCP de desarrollo](https://docs.keltam.com/netman/docs/mcp/desarrollo/) para recorrer el código y trabajar desde un agente.

**Siguiente:** [Exponer rutas](https://docs.keltam.com/netman/docs/mcp/exponer-rutas/).
