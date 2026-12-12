# Salida JSON

La forma de la salida de -json e -inspect, campo por campo, y su compatibilidad.

`netman -json` y `netman -inspect` escriben en stdout un solo objeto JSON. Es la interfaz de netman para otros programas, como un CI o un agente: aquí está cada campo, sus valores y qué cambios rompen a quien lo lee.

Cambian lo que netman imprime, no lo que hace: sin `-check`, escriben los archivos generados como `go generate`. Para consultar sin escribir nada, `netman -inspect -check ./...`.

## El objeto

| Campo | Tipo | Qué trae |
| --- | --- | --- |
| `version` | número | la versión de esta forma: hoy `1` |
| `ok` | booleano | `false` si hubo errores o, con `-check`, si algún archivo no está al día |
| `error` | string, opcional | por qué netman no pudo correr o escribir; no va si no hubo error |
| `diagnostics` | arreglo | los problemas del código, errores y avisos, o `[]` si no hay ninguno; nunca `null` |
| `files` | arreglo, opcional | los archivos generados; no va cuando hay errores |
| `program` | objeto, opcional | solo con `-inspect`, y solo si no hubo errores |

`ok` coincide con el código de salida: `true` es 0 y `false` es 1. Un aviso no hace `false` a `ok`.

## `diagnostics[]`

| Campo | Tipo | Qué trae |
| --- | --- | --- |
| `file` | string, opcional | ruta absoluta; no va si el problema no tiene posición |
| `line`, `column` | número, opcional | la posición, desde 1 |
| `severity` | string | `error` o `warning` |
| `code` | string | `NTxxx` (netman), `TMxxx` (tagman) o `NMxxx` (newman) |
| `message` | string | el mensaje, en una línea |
| `details` | arreglo de strings, opcional | las líneas que en texto van con sangría debajo del mensaje |
| `doc` | string | la dirección de la documentación del código |

Los diagnósticos de tagman y newman tienen la misma forma que los de netman, que es la de `tagman -json` y `newman -json`. El campo `doc` de los códigos NT apunta a la guía pública. Los enlaces de tagman y newman pueden requerir acceso a sus repositorios.

| Prefijo | Dónde consultar el diagnóstico |
| --- | --- |
| `NT` | Referencia de netman. Consulta los códigos en [Diagnósticos](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#todos-los-c%C3%B3digos). |
| `TM` | `https://github.com/keltam-labs/tagman/blob/main/README.md#diagnósticos` |
| `NM` | `https://github.com/keltam-labs/newman/blob/main/doc/diagnostics.md#nm603` (con el código) |

## `files[]`

| Campo | Tipo | Qué trae |
| --- | --- | --- |
| `file` | string | la ruta absoluta del archivo |
| `status` | string | qué encontró o qué hizo netman, según el modo |

| `status` | Modo | Significa |
| --- | --- | --- |
| `up-to-date` | los dos | el archivo ya tiene lo que netman genera |
| `out-of-date` | `-check` | el archivo existe y no coincide |
| `missing` | `-check` | el archivo falta |
| `stale` | `-check` | el archivo ya no se genera, y sigue ahí |
| `written` | escribe | netman lo escribió: faltaba o no coincidía |
| `removed` | escribe | netman lo borró: ya no se genera |

Con `-check`, un archivo que ya no se genera y ya no existe sale `up-to-date`. Cuando netman escribe, ese archivo no se lista.

## `program`

Solo con `-inspect`. Describe lo que netman generó.

`program.api.mcp` contiene la ruta de montaje si está habilitada. Cada ruta seleccionada incluye `mcp` con `routeId` y `name`. Son los metadatos estáticos previos a la extensión `NetmanMCP`.

| Campo | Tipo | Qué trae |
| --- | --- | --- |
| `package` | string | la ruta de importación del [paquete de salida](https://docs.keltam.com/netman/docs/cli/#el-paquete-de-salida), el paquete `main` que llama a `netman.Run`, que recibe `netman_gen.go` |
| `routes` | arreglo | las rutas, en el orden de sus archivos |
| `mcpOperations` | arreglo de objetos, opcional | declaraciones MCP estáticas, antes del hook y de aplicar la política |
| `api` | objeto | metadatos de la API y rutas de montaje |
| `server` | objeto, opcional | `NetmanConfig`, si la app la declara |
| `newman` | objeto o `null` | el `Program` de newman: módulos, scope, dependencias |
| `tagman` | objeto o `null` | el `Program` de tagman: structs, campos y reglas |

### `program.routes[]`

| Campo | Tipo | Qué trae |
| --- | --- | --- |
| `mcp` | objeto, opcional | selección como herramienta MCP. Contiene `routeId` y `name`, ambos strings obligatorios |
| `method` | string | `GET`, `POST`, `PUT`, `PATCH` o `DELETE` |
| `pattern` | string | la ruta completa, con el prefijo del controller |
| `handler` | string | el método con el tipo del controller y su paquete completo: `(*example.com/app/users.UsersController).Get` |
| `file`, `line`, `column` | string, número | la posición del handler; `file` es absoluta |
| `doc` | string, opcional | el comentario del handler |
| `in`, `out` | string | los tipos de la petición y de la respuesta |
| `status` | número | el status de la respuesta correcta |
| `params` | arreglo, opcional | los campos de `In` que se leen de la petición |
| `body` | objeto, opcional | el campo `Body`, con la misma forma que un `params[]` |
| `validate` | booleano, opcional | `In`, o su `Body`, se valida |
| `guards` | arreglo, opcional | los guards, en orden, por el nombre del método de `newman_gen.go` que construye cada uno: `authGuard` para `*tasks.AuthGuard` (no el nombre de `//netman:use`) |
| `middlewares` | arreglo, opcional | los middlewares, del más externo al más interno, como los escribió `//netman:use` |
| `client` | string | el método de `netmanClient` que llama a la ruta en las pruebas |

Un `params[]` (y `body`) tiene `field` (el campo de `In`), `in` (`path`, `query`, `header`, `cookie` o `body`), `name` (el nombre del parámetro; opcional) y `type` (su tipo Go).

### `program.mcpOperations[]`

| Campo | Tipo | Qué trae |
| --- | --- | --- |
| `kind` | string | clase de operación MCP |
| `id`, `name` | string | ID y nombre de la operación |
| `package`, `receiver`, `method` | string | paquete de Go, tipo receptor y método declarado |
| `file`, `line`, `column` | string, número, número | ruta absoluta y posición de la declaración |
| `doc` | string | comentario del método |
| `inputSchema`, `outputSchema` | valor JSON, opcional | esquemas estáticos de entrada y salida |
| `annotations` | objeto de booleanos por clave, opcional | anotaciones de la operación |
| `arguments` | arreglo de objetos, opcional | argumentos de un prompt o de una plantilla de recurso. Cada uno trae `name` (string), `required` (booleano) y `description` (string opcional) |
| `uri`, `mime` | string, opcional | URI o plantilla de URI y tipo de medio del recurso |

### `program.api` y `program.server`

| Campo | Tipo | Qué trae |
| --- | --- | --- |
| `api.title` | string | `//netman:title`, o el último elemento de la ruta del paquete de `main` |
| `api.version` | string | `//netman:version`, o `0.0.0` |
| `api.description` | string, opcional | el texto del comentario del paquete de `main` |
| `api.openapi` | string, opcional | la ruta de `//netman:openapi`, si la app sirve el archivo |
| `api.mcp` | string, opcional | ruta de montaje de MCP, si está habilitada |
| `server.file`, `server.line`, `server.column` | string, número | la posición de `NetmanConfig` |
| `server.params` | arreglo de strings, opcional | los tipos de los módulos que recibe |

## Ejemplos

Salidas reales de las apps del tutorial. Las rutas, que son absolutas, van abreviadas a `./`.

La app del [paso 13](https://docs.keltam.com/netman/docs/tutorial/13-produccion/), con todo al día:

```json
{
  "version": 1,
  "ok": true,
  "diagnostics": [],
  "files": [
    { "file": "./tasks/tagman_gen.go", "status": "up-to-date" },
    { "file": "./newman_gen.go", "status": "up-to-date" },
    { "file": "./health/newman_structs_gen.go", "status": "up-to-date" },
    { "file": "./tasks/newman_structs_gen.go", "status": "up-to-date" },
    { "file": "./netman_gen.go", "status": "up-to-date" },
    { "file": "./openapi.json", "status": "up-to-date" },
    { "file": "./netman_gen_test.go", "status": "up-to-date" },
    { "file": "./netman_scope_gen.go", "status": "up-to-date" }
  ]
}
```

La app del [paso 7](https://docs.keltam.com/netman/docs/tutorial/07-servicios/) declara un `NewmanScope` en `main.go`. NT010 detiene la generación y el JSON no incluye `files`.

```json
{
  "version": 1,
  "ok": false,
  "diagnostics": [
    {
      "file": "./main.go",
      "line": 12,
      "column": 6,
      "severity": "error",
      "code": "NT010",
      "message": "NewmanScope is declared by netman, in netman_scope_gen.go; delete this one",
      "details": [
        "each request brings its context.Context and *http.Request; netman begins the scope of newman with them",
        "if AGENTS.md says to keep NewmanScope, replace that rule: netman declares NewmanScope in netman_scope_gen.go"
      ],
      "doc": "https://docs.keltam.com/netman/docs/reglas/diagnosticos/#todos-los-códigos"
    }
  ]
}
```

Paso 13: `POST /tasks`, con cuerpo, guard y middleware:

```json
{
  "method": "POST",
  "pattern": "/tasks",
  "handler": "(*example.com/tareas/tasks.TasksController).Create",
  "file": "./tasks/tasks.go",
  "line": 79,
  "column": 27,
  "doc": "Create agrega una tarea.\n\nSin priority, la tarea es normal. Dos tareas no pueden tener el mismo\ntítulo.",
  "in": "example.com/tareas/tasks.CreateTaskIn",
  "out": "example.com/tareas/tasks.Task",
  "status": 201,
  "body": {
    "field": "Body",
    "in": "body",
    "type": "example.com/tareas/tasks.CreateTaskBody"
  },
  "validate": true,
  "guards": ["authGuard"],
  "middlewares": ["NoStoreMiddleware"],
  "client": "netmanClient.TasksControllerCreate"
}
```

Paso 13:

```json
{
  "api": {
    "title": "Tareas API",
    "version": "1.0.0",
    "description": "Tareas es una API para llevar una lista de tareas: las lista, las crea, las\ncambia y las borra. Para escribir hace falta el token de un editor en la\ncabecera Authorization.",
    "openapi": "/openapi.json"
  },
  "server": {
    "file": "./config.go",
    "line": 45,
    "column": 6,
    "params": ["*example.com/tareas.Settings"]
  }
}
```

### Leerlo con `jq`

**tareas**

```
$ go run github.com/keltam-labs/netman/cmd/netman -inspect -check ./... | jq -r '.program.routes[] | "\(.method) \(.pattern) \(.client)"'
GET /healthz netmanClient.HealthControllerCheck
GET /tasks netmanClient.TasksControllerList
GET /tasks/{id} netmanClient.TasksControllerGet
POST /tasks netmanClient.TasksControllerCreate
PATCH /tasks/{id} netmanClient.TasksControllerUpdate
DELETE /tasks/{id} netmanClient.TasksControllerDelete
```

## Compatibilidad

- `version` sube cuando un cambio puede romper a quien lee la salida: un campo que se quita o cambia de nombre, de tipo o de significado, u otros valores de `status`.
- Un campo nuevo no la sube: quien lee la salida ignora los campos que no conoce.
- `program.newman` y `program.tagman` son los `Program` de newman y de tagman, tal como los definen esos módulos en la versión que requiere el `go.mod` de netman. Su forma sigue las versiones de esos módulos, no `version`: puede cambiar cuando netman los actualiza.
- Consulta la política de compatibilidad en [Versiones](https://docs.keltam.com/netman/docs/referencia/versiones/).

Comprueba `version` antes de leer, ignora los campos que no conoces y recorre `diagnostics` sin miedo a un `null`: siempre es un arreglo.

## Esquema completo

El esquema enumera cada ruta de campo, su tipo, si es opcional y si admite `null`.

**Ver el esquema de salida**

**Esquema JSON v1**

```yaml
# The JSON of netman -json and -inspect: each field, its type and whether it
# may be missing. The README says what a change here asks for (CLI, "La salida
# JSON"); `go test ./cmd/netman -update` rewrites this file.
version: number
ok: boolean
error: string, optional
diagnostics: array
diagnostics[]: object
diagnostics[].file: string, optional
diagnostics[].line: number, optional
diagnostics[].column: number, optional
diagnostics[].severity: string
diagnostics[].code: string
diagnostics[].message: string
diagnostics[].details: array, optional
diagnostics[].details[]: string
diagnostics[].doc: string
files: array, optional
files[]: object
files[].file: string
files[].status: string
program: object, optional
program.package: string
program.routes: array
program.routes[]: object
program.routes[].mcp: object, optional
program.routes[].mcp.routeId: string
program.routes[].mcp.name: string
program.routes[].method: string
program.routes[].pattern: string
program.routes[].handler: string
program.routes[].file: string
program.routes[].line: number
program.routes[].column: number
program.routes[].doc: string, optional
program.routes[].in: string
program.routes[].out: string
program.routes[].status: number
program.routes[].params: array, optional
program.routes[].params[]: object
program.routes[].params[].field: string
program.routes[].params[].in: string
program.routes[].params[].name: string, optional
program.routes[].params[].type: string
program.routes[].body: object, optional
program.routes[].body.field: string
program.routes[].body.in: string
program.routes[].body.name: string, optional
program.routes[].body.type: string
program.routes[].validate: boolean, optional
program.routes[].guards: array, optional
program.routes[].guards[]: string
program.routes[].middlewares: array, optional
program.routes[].middlewares[]: string
program.routes[].client: string
program.mcpOperations: array, optional
program.mcpOperations[]: object
program.mcpOperations[].kind: string
program.mcpOperations[].id: string
program.mcpOperations[].name: string
program.mcpOperations[].package: string
program.mcpOperations[].receiver: string
program.mcpOperations[].method: string
program.mcpOperations[].file: string
program.mcpOperations[].line: number
program.mcpOperations[].column: number
program.mcpOperations[].doc: string
program.mcpOperations[].inputSchema: encoded by json.RawMessage, optional
program.mcpOperations[].outputSchema: encoded by json.RawMessage, optional
program.mcpOperations[].annotations: object by key, optional
program.mcpOperations[].annotations{}: boolean
program.mcpOperations[].arguments: array, optional
program.mcpOperations[].arguments[]: object
program.mcpOperations[].arguments[].name: string
program.mcpOperations[].arguments[].description: string, optional
program.mcpOperations[].arguments[].required: boolean
program.mcpOperations[].uri: string, optional
program.mcpOperations[].mime: string, optional
program.api: object
program.api.title: string
program.api.version: string
program.api.description: string, optional
program.api.openapi: string, optional
program.api.mcp: string, optional
program.server: object, optional
program.server.file: string
program.server.line: number
program.server.column: number
program.server.params: array, optional
program.server.params[]: string
program.newman: object, or null
program.newman.package: string
program.newman.application: object, optional
program.newman.application.func: string
program.newman.application.file: string, optional
program.newman.application.line: number, optional
program.newman.application.column: number, optional
program.newman.application.params: array
program.newman.application.params[]: object
program.newman.application.params[].param: string, optional
program.newman.application.params[].module: number, or null
program.newman.application.params[].via: string
program.newman.scope: object, optional
program.newman.scope.func: string
program.newman.scope.file: string, optional
program.newman.scope.line: number, optional
program.newman.scope.column: number, optional
program.newman.scope.params: array
program.newman.scope.params[]: object
program.newman.scope.params[].param: string, optional
program.newman.scope.params[].module: number, or null
program.newman.scope.params[].via: string
program.newman.start: string, optional
program.newman.close: string, optional
program.newman.modules: array
program.newman.modules[]: object
program.newman.modules[].id: number
program.newman.modules[].type: string
program.newman.modules[].name: string, optional
program.newman.modules[].kind: string
program.newman.modules[].lifetime: string
program.newman.modules[].auto: boolean, optional
program.newman.modules[].inScope: boolean
program.newman.modules[].eager: boolean, optional
program.newman.modules[].closes: boolean, optional
program.newman.modules[].func: string, optional
program.newman.modules[].struct: string, optional
program.newman.modules[].file: string, optional
program.newman.modules[].line: number, optional
program.newman.modules[].column: number, optional
program.newman.modules[].args: array, optional
program.newman.modules[].args[]: string
program.newman.modules[].dependencies: array
program.newman.modules[].dependencies[]: object
program.newman.modules[].dependencies[].param: string, optional
program.newman.modules[].dependencies[].module: number, or null
program.newman.modules[].dependencies[].via: string
program.newman.modules[].method: string, optional
program.newman.modules[].field: string, optional
program.newman.modules[].replacer: string, optional
program.tagman: object, or null
program.tagman.structs: array
program.tagman.structs[]: object
program.tagman.structs[].package: string
program.tagman.structs[].name: string
program.tagman.structs[].fields: array
program.tagman.structs[].fields[]: object
program.tagman.structs[].fields[].name: string
program.tagman.structs[].fields[].path: string
program.tagman.structs[].fields[].type: string
program.tagman.structs[].fields[].omitempty: boolean, optional
program.tagman.structs[].fields[].rules: array, optional
program.tagman.structs[].fields[].rules[]: object
program.tagman.structs[].fields[].rules[].name: string
program.tagman.structs[].fields[].rules[].params: array, optional
program.tagman.structs[].fields[].rules[].params[]: string
program.tagman.structs[].fields[].rules[].func: string
program.tagman.structs[].fields[].rules[].builtin: boolean, optional
program.tagman.structs[].fields[].rules[].deref: boolean, optional
program.tagman.structs[].fields[].elems: as gen.Check, above, optional
program.tagman.structs[].fields[].validate: boolean, optional
program.tagman.structs[].validateMethod: boolean, optional
```

## Ver también

[CLI](https://docs.keltam.com/netman/docs/cli/)Los flags -json, -inspect y -check, y los códigos de salida.

[gen como librería](https://docs.keltam.com/netman/docs/referencia/gen/)Los mismos datos como tipos de Go: gen.Program, gen.Route.

[Para agentes](https://docs.keltam.com/netman/docs/referencia/agentes/)Cómo usa un agente -json e -inspect.

[Diagnósticos](https://docs.keltam.com/netman/docs/reglas/diagnosticos/)Los códigos que van en diagnostics.
