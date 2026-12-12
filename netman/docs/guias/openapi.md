# OpenAPI

openapi.json generado desde tus tipos, comentarios y reglas: info, operaciones, esquemas, reglas de tagman y cómo servirlo.

Con esta guía vas a entender el `openapi.json` que netman genera para tu API: de dónde sale cada parte, cómo pasan tus tipos y tus reglas `validate` a JSON Schema, cómo servirlo y cómo mantenerlo al día. No escribes nada aparte: el documento sale de tu código.

## El archivo

`openapi.json` describe la API en **OpenAPI 3.1**. netman lo escribe en el directorio del paquete de `main` que llama a `netman.Run()` (el [paquete de salida](https://docs.keltam.com/netman/docs/directivas/generacion/#el-paquete-de-salida)), junto a `netman_gen.go`. En la app de `init`, su ruta es `cmd/server/openapi.json`:

- **Se versiona en el repo**, como los demás archivos generados. Así el cambio de la API se ve en el mismo diff que el cambio del código.
- **`netman -check` en CI falla si quedó desactualizado**: si alguien cambió un handler y no generó.

**Una ruta cambiada sin generar**

```
$ netman -check ./...
netman: cmd/server/netman_gen.go is out-of-date; run go generate
netman: cmd/server/openapi.json is out-of-date; run go generate
netman: cmd/server/netman_gen_test.go is out-of-date; run go generate
```

`openapi.json` es de netman: para cambiarlo, cambia el código (un tipo, un comentario, una regla) y genera. La próxima generación reescribe lo que edites, y `-check` lo da por desactualizado.

### La marca `x-generator`

El archivo es de netman, y lo dice su marca en la raíz del documento:

```json
"x-generator": "netman"
```

netman **solo reemplaza un `openapi.json` que generó él**:

| El `openapi.json` que encuentra | Qué hace netman |
| --- | --- |
| tiene la marca | lo reemplaza |
| no tiene la marca, pero coincide con el formato sin marca de netman | lo reemplaza, y le pone la marca |
| cualquier otro | no genera nada y lo informa (**NT009**) |

El formato sin marca se reconoce por su contenido: en la raíz tiene `openapi`, `info`, `paths` y `components`, y nada más; su `openapi` es `"3.1.0"`; y su `components.schemas.Problem` es el esquema de `netman.Problem`, que netman escribe igual en todos sus documentos. No hace falta que tenga al lado su `netman_gen.go`.

Cualquier otro `openapi.json` donde va el de netman es de la aplicación, **también si está junto a un `netman_gen.go` generado**. netman no lo toca: falla con NT009 para que lo muevas o le cambies el nombre.

- Si es uno que netman generó y alguien editó, bórralo: netman lo vuelve a escribir.
- Cuando netman borra un `netman_gen.go` que quedó en otro paquete, borra el `openapi.json` de al lado solo si lo generó él, con la misma regla. El de la aplicación se queda donde está.

## `info`: el comentario del paquete de `main`

El comentario del paquete de `cmd/server/main.go` da `info`. Su texto es la descripción, y tres directivas dan el título, la versión y, si quieres, la ruta en la que se sirve el archivo:

**cmd/server/main.go**

```go
// Tareas tracks tasks. It lists, creates, updates, and deletes them.
// Write operations require an editor token in the Authorization header.
//
//netman:title Tareas API
//netman:version 1.0.0
//netman:openapi /openapi.json
//go:generate go run github.com/keltam-labs/netman/cmd/netman ../../...
package main


import "github.com/keltam-labs/netman"


func main() { netman.Run() }
```

| Directiva | Da | Sin ella |
| --- | --- | --- |
| `//netman:title Tareas API` | `info.title` | el último elemento de la ruta del paquete de `main` |
| `//netman:version 1.0.0` | `info.version` | `0.0.0` |
| `//netman:openapi /openapi.json` | la ruta en la que la app sirve el archivo | la app no lo sirve |
| el texto del comentario | `info.description` | sin descripción |

Así queda `info` en la app del tutorial:

```json
"info": {
  "description": "Tareas es una API para llevar una lista de tareas: las lista, las crea, las\ncambia y las borra. Para escribir hace falta el token de un editor en la\ncabecera Authorization.",
  "title": "Tareas API",
  "version": "1.0.0"
}
```

### Servir el archivo

Con `//netman:openapi /openapi.json`, la app responde `GET /openapi.json` con el mismo archivo. Va como una constante en `netman_gen.go`, así que el binario no necesita leerlo del disco.

- Pasa por los middlewares de [`NetmanConfig`](https://docs.keltam.com/netman/docs/guias/configuracion/#middlewares-globales), que pueden protegerlo (por ejemplo, pedir un token).
- Si su ruta choca con una de tus rutas, es **NT103**. Real, con `//netman:openapi /tasks`:

  ```plaintext
  cmd/server/main.go:7:1: netman: //netman:openapi /tasks conflicts with a route: GET /tasks matches the same requests as GET /tasks (NT103)
    openapi.json is served at GET /tasks; choose another path
  ```

**GET /openapi.json**

Respuestas **reales**, grabadas de la app del paso `12-openapi` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

GET`/openapi.json`

Con //netman:openapi /openapi.json la app sirve el mismo archivo que está en el repositorio: título y versión de las directivas, descripción del comentario del paquete, y un esquema por tipo con las reglas de tagman.

Respuesta grabada

200 OK

**content-type:**

application/json

**x-content-type-options:**

nosniff

**x-frame-options:**

DENY

```
{
  "components": {
    "schemas": {
      "CreateTaskBody": {
        "description": "CreateTaskBody es la tarea nueva.",
        "properties": {
          "priority": {
            "allOf": [
              {
                "anyOf": [
                  {
                    "const": ""
                  },
                  {
                    "enum": [
                      "low",
                      "normal",
                      "high"
                    ]
                  }
                ]
              }
            ],
            "type": "string"
          },
          "tags": {
            "items": {
              "maxLength": 20,
              "minLength": 1,
              "type": "string"
            },
            "maxItems": 5,
            "type": "array"
          },
          "title": {
            "maxLength": 100,
            "minLength": 1,
            "type": "string"
          }
        },
        "required": [
          "title"
        ],
        "type": "object"
      },
      "Problem": {
        "description": "A problem of RFC 9457 (application/problem+json).",
        "properties": {
          "detail": {
            "description": "What happened in this request.",
            "type": "string"
          },
          "errors": {
            "description": "The values of the request that are wrong, one per field.",
            "items": {
              "properties": {
                "detail": {
                  "description": "What is wrong with the value.",
                  "type": "string"
                },
                "in": {
                  "enum": [
                    "body",
                    "path",
                    "query",
                    "header",
                    "cookie"
                  ],
                  "type": "string"
                },
                "name": {
                  "description": "The name of the parameter, outside the body.",
                  "type": "string"
                },
                "params": {
                  "description": "The parameters of the rule, as [\"1\"].",
                  "items": {
                    "type": "string"
                  },
                  "type": "array"
                },
                "pointer": {
                  "description": "A JSON Pointer to the value in the body, as #/items/2/sku.",
                  "type": "string"
                },
                "rule": {
                  "description": "The rule of tagman that failed, as min.",
                  "type": "string"
                }
              },
              "required": [
                "in",
                "detail"
              ],
              "type": "object"
            },
            "type": "array"
          },
          "status": {
            "description": "The HTTP status.",
            "type": "integer"
          },
          "title": {
            "description": "A short summary of the kind of problem.",
            "type": "string"
          },
          "type": {
            "description": "Identifies the kind of problem; about:blank when the status says it all.",
            "format": "uri-reference",
            "type": "string"
          }
        },
        "required": [
          "type",
          "title",
          "status"
        ],
        "type": "object"
      },
      "Task": {
        "description": "Task es una tarea de la lista.",
        "properties": {
          "done": {
            "type": "boolean"
          },
          "id": {
            "format": "int64",
            "type": "integer"
          },
          "priority": {
            "type": "string"
          },
          "tags": {
            "items": {
              "type": "string"
            },
            "type": "array"
          },
          "title": {
            "type": "string"
          }
        },
        "type": "object"
      },
      "UpdateTaskBody": {
        "description": "UpdateTaskBody tiene punteros: un campo que no viene en el JSON queda en\nnil, y la tarea lo conserva. Las reglas valen para lo que apuntan, cuando\nviene.",
        "properties": {
          "done": {
            "type": [
              "boolean",
              "null"
            ]
          },
          "priority": {
            "allOf": [
              {
                "anyOf": [
                  {
                    "type": "null"
                  },
                  {
                    "enum": [
                      "low",
                      "normal",
                      "high"
                    ]
                  }
                ]
              }
            ],
            "type": [
              "string",
              "null"
            ]
          },
          "title": {
            "maxLength": 100,
            "minLength": 1,
            "type": [
              "string",
              "null"
            ]
          }
        },
        "type": "object"
      }
    }
  },
  "info": {
    "description": "Tareas es una API para llevar una lista de tareas: las lista, las crea, las\ncambia y las borra. Para escribir hace falta el token de un editor en la\ncabecera Authorization.",
    "title": "Tareas API",
    "version": "1.0.0"
  },
  "openapi": "3.1.0",
  "paths": {
    "/tasks": {
      "get": {
        "description": "List devuelve las tareas pendientes, ordenadas por id.\n\nCon ?done=true devuelve las completadas. Cada ?tag deja solo las que\ntienen esa etiqueta, y la cabecera X-Limit dice cuántas devolver, hasta 50.",
        "operationId": "TasksControllerList",
        "parameters": [
          {
            "in": "query",
            "name": "done",
            "schema": {
              "type": "boolean"
            }
          },
          {
            "in": "query",
            "name": "tag",
            "schema": {
              "items": {
                "type": "string"
              },
              "type": "array"
            }
          },
          {
            "description": "Limit indica cuántas tareas devolver como máximo. Con 0 se devuelven todas.",
            "in": "header",
            "name": "X-Limit",
            "schema": {
              "format": "int64",
              "maximum": 50,
              "minimum": 0,
              "type": "integer"
            }
          }
        ],
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "items": {
                    "$ref": "#/components/schemas/Task"
                  },
                  "type": "array"
                }
              }
            },
            "description": "OK"
          },
          "400": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "A parameter or the body cannot be read"
          },
          "422": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "The request has invalid values"
          },
          "default": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "An error: the status and the problem say which"
          }
        },
        "summary": "List devuelve las tareas pendientes, ordenadas por id.",
        "tags": [
          "Tasks"
        ]
      },
      "post": {
        "description": "Create agrega una tarea.\n\nSin priority, la tarea es normal. Dos tareas no pueden tener el mismo\ntítulo.",
        "operationId": "TasksControllerCreate",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/CreateTaskBody"
              }
            }
          },
          "required": true
        },
        "responses": {
          "201": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Task"
                }
              }
            },
            "description": "Created"
          },
          "400": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "A parameter or the body cannot be read"
          },
          "413": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "The body is too large"
          },
          "415": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "The body is not JSON"
          },
          "422": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "The request has invalid values"
          },
          "default": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "An error: the status and the problem say which"
          }
        },
        "summary": "Create agrega una tarea.",
        "tags": [
          "Tasks"
        ]
      }
    },
    "/tasks/{id}": {
      "delete": {
        "description": "Delete borra una tarea completada.\n\nUna tarea pendiente no se borra: la respuesta es un 409 de tipo\nhttps://example.com/problems/task-not-done.",
        "operationId": "TasksControllerDelete",
        "parameters": [
          {
            "in": "path",
            "name": "id",
            "required": true,
            "schema": {
              "format": "int64",
              "minimum": 1,
              "type": "integer"
            }
          }
        ],
        "responses": {
          "204": {
            "description": "No Content"
          },
          "400": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "A parameter or the body cannot be read"
          },
          "422": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "The request has invalid values"
          },
          "default": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "An error: the status and the problem say which"
          }
        },
        "summary": "Delete borra una tarea completada.",
        "tags": [
          "Tasks"
        ]
      },
      "get": {
        "description": "Get devuelve una tarea por su id.",
        "operationId": "TasksControllerGet",
        "parameters": [
          {
            "in": "path",
            "name": "id",
            "required": true,
            "schema": {
              "format": "int64",
              "minimum": 1,
              "type": "integer"
            }
          }
        ],
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Task"
                }
              }
            },
            "description": "OK"
          },
          "400": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "A parameter or the body cannot be read"
          },
          "422": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "The request has invalid values"
          },
          "default": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "An error: the status and the problem say which"
          }
        },
        "summary": "Get devuelve una tarea por su id.",
        "tags": [
          "Tasks"
        ]
      },
      "patch": {
        "description": "Update cambia una tarea.\n\nSolo cambian los campos que trae el cuerpo.",
        "operationId": "TasksControllerUpdate",
        "parameters": [
          {
            "in": "path",
            "name": "id",
            "required": true,
            "schema": {
              "format": "int64",
              "minimum": 1,
              "type": "integer"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/UpdateTaskBody"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Task"
                }
              }
            },
            "description": "OK"
          },
          "400": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "A parameter or the body cannot be read"
          },
          "413": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "The body is too large"
          },
          "415": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "The body is not JSON"
          },
          "422": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "The request has invalid values"
          },
          "default": {
            "content": {
              "application/problem+json": {
                "schema": {
                  "$ref": "#/components/schemas/Problem"
                }
              }
            },
            "description": "An error: the status and the problem say which"
          }
        },
        "summary": "Update cambia una tarea.",
        "tags": [
          "Tasks"
        ]
      }
    }
  },
  "tags": [
    {
      "description": "TasksController atiende las rutas de las tareas.",
      "name": "Tasks"
    }
  ],
  "x-generator": "netman"
}
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/openapi.json'
```

## Las operaciones

Cada ruta es una operación:

| Parte | De dónde sale | En el tutorial |
| --- | --- | --- |
| `operationId` | `ControllerMétodo` | `TasksControllerList` |
| `tags` | el controller sin `Controller` | `Tasks` |
| `summary` | la primera oración del comentario del handler | `List devuelve las tareas pendientes, ordenadas por id.` |
| `description` | el comentario entero del handler, sin sus directivas | la oración y el párrafo que sigue |

El `operationId` es también el nombre del método del [cliente de pruebas](https://docs.keltam.com/netman/docs/guias/pruebas/). netman no quita el nombre del método del comentario: escríbelo pensando en quien lee la documentación.

Escribe el resumen y la descripción junto al handler, en el controller de `internal/<feature>/api`. El comentario del tipo del controller describe el tag. Si dos controllers comparten un tag y lo describen con textos distintos, **NT108** avisa y OpenAPI conserva la primera descripción.

### Paths: `{path...}` y `{$}`

Las rutas de netman son patrones de `net/http`, y OpenAPI no tiene ni `{nombre...}` ni `{$}`:

| Patrón de la ruta | Path en OpenAPI |
| --- | --- |
| `/files/{path...}` | `/files/{path}` |
| `/items/{$}` | `/items/` |

Dos rutas que así quedan con el mismo path y el mismo método son **una sola operación**: `openapi.json` describe la última, y netman avisa de la otra con **NT107**. Es un aviso: netman genera igual, y la app sirve las dos rutas.

### Parámetros

Cada parámetro lleva el esquema de **cómo lo lee netman**:

- el de su tipo de base: `integer` con su `format`, `boolean`, `string`…;
- un slice, `array` con sus `items`;
- `string` si el tipo tiene `UnmarshalText` (`time.Time` es `string` con `format: date-time`). Entonces sus reglas `validate` solo dicen si es obligatorio: hablan del valor que lee `UnmarshalText`, no del texto.

Un parámetro del path siempre es `required`. Uno de la query, de una cabecera o de una cookie lo es si tiene la regla `required`. Las demás reglas van en su esquema. El comentario de documentación encima del campo de `In` da la descripción del parámetro, como en `X-Limit` del tutorial:

```json
{
  "description": "Limit indica cuántas tareas devolver como máximo. Con 0 se devuelven todas.",
  "in": "header",
  "name": "X-Limit",
  "schema": {
    "format": "int64",
    "maximum": 50,
    "minimum": 0,
    "type": "integer"
  }
}
```

### Respuestas

| Respuesta | Cuándo va | Esquema |
| --- | --- | --- |
| el status de la ruta (200, o el de `//netman:status`) | siempre | el de `Out`, en `application/json`; un 204 no tiene contenido |
| `400` | si la ruta lee parámetros o un cuerpo | `Problem` |
| `413` y `415` | si la ruta lee un cuerpo | `Problem` |
| `422` | si la ruta tiene reglas `validate` | `Problem` |
| `default` | siempre | `Problem` |

Las respuestas de error van en `application/problem+json`, con el esquema `Problem` de `components`: el de `netman.Problem`, igual en todos los documentos de netman.

## Los esquemas

El cuerpo y la respuesta llevan el esquema de su tipo Go **como lo escribe `encoding/json`**:

| En Go | En el esquema |
| --- | --- |
| el tag `json:"nombre"` | el nombre de la propiedad |
| un campo con la opción `string` | `string` |
| un campo embebido | sus campos, promovidos; entre dos con el mismo nombre queda el menos profundo |
| un puntero | admite `null` |
| `time.Time` | `string` con `format: date-time` |
| `[]byte` | `string` en base64 |
| un slice o un map | `array` u `object` |

Un slice o un map `nil` se escribe en JSON como `null`, y el esquema no lo dice: es `array` u `object`. Si tu cliente no espera `null`, inicializa el slice (`[]Task{}`), como hace el `List` del tutorial.

El comentario de documentación encima de cada campo que se escribe en JSON describe su propiedad, incluso si el esquema tiene un `$ref`. Se conservan los nombres y los párrafos. Las notas al final de la línea y las directivas se omiten.

### Componentes

Cada struct con nombre es un componente de `components.schemas`, y las operaciones lo nombran con `$ref`. En el tutorial son `Task`, `CreateTaskBody`, `UpdateTaskBody` y `Problem`. El comentario de documentación encima del tipo describe el componente. En un bloque `type (...)` se usa el comentario propio de cada tipo. netman recoge los comentarios de los DTO del módulo de la aplicación, incluidos los que se importan de otros paquetes. Los DTO de otros módulos aportan su esquema sin sus descripciones.

| Tipo | Componente |
| --- | --- |
| `Page[User]` | `Page_User` |
| `Page[[]User]` | `Page_UserList` |
| `Page[*User]` | `Page_NullableUser` |
| `Page[map[string]User]` | `Page_MapOfUser` |
| `users.User` y `other.User` | `User` el primero, `OtherUser` el segundo |

- Cada instancia de un **tipo genérico** es un componente distinto, con el nombre de sus argumentos.
- Dos tipos con el **mismo nombre en paquetes distintos** son dos componentes: el segundo lleva el nombre de su paquete delante.

## Las reglas de tagman en JSON Schema

Las reglas `validate` de un campo pasan a su esquema, así que el documento dice lo mismo que la validación:

| Regla de tagman | JSON Schema |
| --- | --- |
| `required` | en `required` del objeto; strings con `minLength: 1`, slices con `minItems: 1`, maps con `minProperties: 1`, números con `not: {const: 0}`, `bool` con `const: true`; un puntero deja de admitir `null` |
| `min`, `max`, `len` | `minimum`/`maximum`, `minLength`/`maxLength`, `minItems`/`maxItems` o `minProperties`/`maxProperties` según el tipo |
| `gt`, `gte`, `lt`, `lte` | `exclusiveMinimum`, `minimum`, `exclusiveMaximum`, `maximum` |
| `eq`, `ne`, `oneof` | `const`, `not: {const}`, `enum` |
| `email`, `url`, `uuid`, `ip` | `format`: `email`, `uri`, `uuid`, `ipv4`/`ipv6` |
| `alpha`, `alphanum`, `numeric`, `lowercase`, `uppercase`, `contains`, `startswith`, `endswith` | `pattern` |
| `dive` | las reglas siguientes van en `items` o `additionalProperties` |
| `omitempty` | `anyOf` entre el valor vacío y las reglas; el valor vacío de un puntero es `null` |
| regla propia | `x-tagman-rules: [{"rule": "cuit"}]`, con `params` si los lleva |

Cómo se combinan:

- **Las reglas de un campo valen todas a la vez.** De dos cotas queda la más estricta: `min=3,required` es `minLength: 3`.
- **Dos reglas con la misma palabra clave van en `allOf`.**
- **Las reglas de lo que apunta un puntero no rechazan `null`**: un puntero puede venir vacío. La excepción es `required`, con la que el puntero deja de admitir `null`.
- **Una regla de un tagman más nuevo**, que netman todavía no conoce, sale en `x-tagman-rules`, como una regla propia.

Así quedan los dos cuerpos del tutorial:

Con `required,max=100` en `Title`, `omitempty,oneof=low normal high` en `Priority` y `max=5,dive,required,max=20` en `Tags`:

```json
{
  "description": "CreateTaskBody es la tarea nueva.",
  "properties": {
    "priority": {
      "allOf": [{ "anyOf": [{ "const": "" }, { "enum": ["low", "normal", "high"] }] }],
      "type": "string"
    },
    "tags": {
      "items": { "maxLength": 20, "minLength": 1, "type": "string" },
      "maxItems": 5,
      "type": "array"
    },
    "title": { "maxLength": 100, "minLength": 1, "type": "string" }
  },
  "required": ["title"],
  "type": "object"
}
```

Punteros, con `min=1,max=100` en `Title` y `oneof=low normal high` en `Priority`: las reglas valen para lo que apuntan, y `null` sigue valiendo.

```json
{
  "description": "UpdateTaskBody tiene punteros: un campo que no viene en el JSON queda en\nnil, y la tarea lo conserva. Las reglas valen para lo que apuntan, cuando\nviene.",
  "properties": {
    "done": { "type": ["boolean", "null"] },
    "priority": {
      "allOf": [{ "anyOf": [{ "type": "null" }, { "enum": ["low", "normal", "high"] }] }],
      "type": ["string", "null"]
    },
    "title": { "maxLength": 100, "minLength": 1, "type": ["string", "null"] }
  },
  "type": "object"
}
```

## Errores frecuentes

| Código | Severidad | Qué pasa | Qué hacer |
| --- | --- | --- | --- |
| [NT009](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt009) | error | donde va `openapi.json` hay un archivo que netman no generó | muévelo o cámbiale el nombre; si es uno de netman editado, bórralo |
| [NT103](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt103) | error | la ruta de `//netman:openapi` choca con una ruta | elige otra ruta para el archivo |
| [NT107](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt107) | aviso | dos rutas son la misma operación en OpenAPI | `openapi.json` describe solo la última; si quieres las dos, cambia una de las rutas |
| [NT108](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt108) | aviso | dos controllers describen el mismo tag con textos distintos | usa la misma descripción en ambos controllers |

## Ver también

- Tutorial: [paso 12, OpenAPI](https://docs.keltam.com/netman/docs/tutorial/12-openapi/) y [paso 13, A producción](https://docs.keltam.com/netman/docs/tutorial/13-produccion/) (`-check` en CI).
- [Directivas](https://docs.keltam.com/netman/docs/directivas/): `//netman:title`, `//netman:version` y `//netman:openapi`.
- [La petición: In](https://docs.keltam.com/netman/docs/guias/peticion/): los parámetros y las reglas `validate`.
- [CLI](https://docs.keltam.com/netman/docs/cli/): `-check`, `-json` e `-inspect`.
