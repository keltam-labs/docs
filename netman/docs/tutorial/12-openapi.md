# OpenAPI

Describe tu API en openapi.json desde tus tipos, tus comentarios y tus reglas de validación, sírvelo desde la app y mantenlo al día con -check.

Tu app tiene un `openapi.json` desde el paso 1: netman lo escribe cada vez que genera. Hasta ahora lo has ignorado. En este paso lo conviertes en una buena documentación de la API, sin escribir una línea de YAML.

En este paso vas a:

- dar **título, versión y descripción** a la API desde el paquete de `main`;
- escribir comentarios de handlers que sirven de **documentación**;
- ver cómo tus tipos y tus reglas `validate` pasan a **JSON Schema**;
- **servir** `openapi.json` desde la app y mantenerlo al día con `-check`.

## De dónde sale openapi.json

`openapi.json` describe la API en OpenAPI 3.1. netman lo arma con lo que ya escribiste:

| Lo que escribes | Lo que sale en openapi.json |
| --- | --- |
| comentario del paquete de `main` y sus directivas | `info`: descripción, título y versión |
| cada handler con su directiva de ruta | una operación, con `operationId` `ControllerMétodo` y el tag del controller |
| el comentario del handler | `summary` (su primera oración) y `description` |
| los campos de `In` con `path`, `query`, `header` o `cookie` | `parameters`, con el esquema de su tipo |
| `Body` y `Out` | el cuerpo y la respuesta, con el esquema de su tipo Go |
| los tags `validate` | reglas de JSON Schema: `minLength`, `enum`, `required`… |
| los errores de netman | respuestas 400, 413, 415, 422 y `default` con el esquema `Problem` |

El archivo se **versiona en el repositorio**, y es de netman: lo dice su marca, `"x-generator": "netman"`, en la raíz. No lo edites a mano: cambia el código y genera. La guía de [OpenAPI](https://docs.keltam.com/netman/docs/guias/openapi/) tiene todas las reglas.

**Archivos del proyecto`12-openapi/`**

- **cmd/**

  - **server/**

    - config.go
    - main_test.gocambia
    - main.gocambia
    - netman_gen_test.gogenerado
    - netman_gen.gocambiagenerado
    - netman_scope_gen.gogenerado
    - newman_gen.gogenerado
    - openapi.jsoncambiagenerado
- **internal/**

  - **tasks/**

    - **api/**

      - doc.go
      - guard.go
      - middleware.go
      - newman_structs_gen.gogenerado
      - problems.go
      - tagman_gen.gogenerado
      - tasks_controller.gocambia
      - tasks_dto.gocambia
      - tasks_mapper.go
    - **data/**

      - **datasource/**

        - doc.go
        - newman_structs_gen.gogenerado
        - task_local_mapper.go
        - task_local_row.go
        - task_local.go
      - doc.go
      - newman_structs_gen.gogenerado
      - task_repository.go
    - **domain/**

      - doc.go
      - errors.go
      - task_repository.go
      - task.go
    - **usecase/**

      - create_task.go
      - delete_task.go
      - doc.go
      - newman_structs_gen.gogenerado
      - update_task.go
- AGENTS.md
- go.mod
- go.sumgenerado
- newman.yaml

Respecto de `11-pruebas`: 0 nuevos, 6 cambian.generadolo escribe `go generate`: no se edita a mano.

## Documenta la API

1. **Describe la API en el comentario del paquete, en `cmd/server/main.go`.**

   **Cambios respecto de 11-pruebas+6−1**

   **cmd/server/main.go**

   ```go
   // Command server is an HTTP API built with netman.
   // Tareas es una API para llevar una lista de tareas: las lista, las crea, las
   // cambia y las borra. Para escribir hace falta el token de un editor en la
   // cabecera Authorization.
   //
   //netman:title Tareas API
   //netman:version 1.0.0
   //netman:openapi /openapi.json
   //go:generate go run github.com/keltam-labs/netman/cmd/netman ../../...
   package main

   import "github.com/keltam-labs/netman"

   func main() { netman.Run() }
   ```

   - El texto del comentario del paquete es la descripción de la API (`info.description`). El de `netman init` estaba en inglés; aquí lo cambias por uno que explica la API.
   - `//netman:title Tareas API` es el título. Sin él, el título es el último elemento de la ruta del paquete de `main`: hasta ahora era `tareas`.
   - `//netman:version 1.0.0` es la versión de la API. Sin ella, `0.0.0`.
   - `//netman:openapi /openapi.json` hace que la app sirva el archivo en `GET /openapi.json`. Es opcional.
   - La línea `//go:generate` no cambia.
2. **Reescribe los comentarios de los handlers en `internal/tasks/api/tasks_controller.go`.**

   **Cambios respecto de 11-pruebas+16−7**

   **internal/tasks/api/tasks_controller.go**

   ```go
   }

   // List devuelve las tareas pendientes, o las completadas con ?done=true,
   // ordenadas por id.
   // List devuelve las tareas pendientes, ordenadas por id.
   //
   // Con ?done=true devuelve las completadas. Cada ?tag deja solo las que
   // tienen esa etiqueta, y la cabecera X-Limit dice cuántas devolver, hasta 50.
   //
   //netman:get /
   //netman:use AllowAnyOrigin
   }

   // Get devuelve una tarea.
   // Get devuelve una tarea por su id.
   //
   //netman:get /{id}
   }

   // Create agrega una tarea y responde 201 con ella.
   // Create agrega una tarea.
   //
   // Sin priority, la tarea es normal. Dos tareas no pueden tener el mismo
   // título.
   //
   //netman:post /
   //netman:status 201
   }

   // Update cambia los campos que trae el cuerpo.
   // Update cambia una tarea.
   //
   // Solo cambian los campos que trae el cuerpo.
   //
   //netman:patch /{id}
   //netman:use AuthGuard
   }

   // Delete borra una tarea completada. Con 204 la respuesta no tiene cuerpo:
   // el handler devuelve struct{}.
   // Delete borra una tarea completada.
   //
   // Una tarea pendiente no se borra: la respuesta es un 409 de tipo
   // https://example.com/problems/task-not-done.
   //
   //netman:delete /{id}
   //netman:status 204
   ```

   - La **primera oración** de cada comentario es el `summary` de la operación: corta, para una lista de rutas.
   - El **comentario entero** es la `description`: aquí van los detalles, como qué hacen `?done`, `?tag` y `X-Limit`.
   - netman no quita el nombre del método del comentario: el `summary` de `List` es «List devuelve las tareas pendientes, ordenadas por id.». Escribe la oración para que se lea bien así.
   - Las directivas no entran en la descripción.
3. **Describe `Limit` en `internal/tasks/api/tasks_dto.go`.**

   **Cambios respecto de 11-pruebas+4−3**

   **internal/tasks/api/tasks_dto.go**

   ```go
   // validate, qué valores acepta.
   type ListTasksIn struct {
     Done  bool     `query:"done"`                             // ?done=true: las completadas; sin él, las pendientes
     Tags  []string `query:"tag"`                              // ?tag=a&tag=b: las que tienen todas esas etiquetas
     Limit int      `header:"X-Limit" validate:"min=0,max=50"` // cuántas como máximo; 0 es todas
     Done bool     `query:"done"` // ?done=true: las completadas; sin él, las pendientes
     Tags []string `query:"tag"`  // ?tag=a&tag=b: las que tienen todas esas etiquetas
     // Limit indica cuántas tareas devolver como máximo. Con 0 se devuelven todas.
     Limit int `header:"X-Limit" validate:"min=0,max=50"`
   }
   ```

   El comentario del campo aparece en la `description` del parámetro `X-Limit`.
4. **Comprueba en `cmd/server/main_test.go` que la app sirve el archivo.**

   **Cambios respecto de 11-pruebas+17−0**

   **cmd/server/main_test.go**

   ```go
     "net/http/httptest"
     "os"
     "strings"
   }

   // TestOpenAPI revisa que //netman:openapi sirva openapi.json tal como está
   // en el repositorio.
   func TestOpenAPI(t *testing.T) {
     handler := netman.Handler(netman.Config{}, netmanHandler())
     resp := httptest.NewRecorder()
     handler.ServeHTTP(resp, httptest.NewRequest(http.MethodGet, "/openapi.json", nil))
     got := resp.Body.String()
     want, err := os.ReadFile("openapi.json")
     if err != nil {
       t.Fatal(err)
     }
     if resp.Code != http.StatusOK || got != string(want) {
       t.Errorf("%d: %.80s", resp.Code, got)
     }
   }
   ```

   `TestOpenAPI` pide `GET /openapi.json` y lo compara con el archivo del repositorio: son el mismo.

## Genera y mira el resultado

**Terminal**

```
$ go generate ./...
$ go test ./...
netman: written netman_gen.go
netman: written openapi.json
ok   example.com/tareas/cmd/server 0.713s
```

Cambian dos archivos generados:

- `openapi.json`, con la información nueva y las descripciones.
- `netman_gen.go`, que ahora tiene el documento como una constante y una ruta `GET /openapi.json` que lo responde.

Así queda `openapi.json`. Despliega las partes plegadas para ver el resto:

**cmd/server/openapi.json**

```json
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
        "summary": "List devuelve las tareas pendientes, ordenadas por id.",
        "tags": [
          "Tasks"
        ]
  "tags": [
    {
      "description": "TasksController atiende las rutas de las tareas.",
      "name": "Tasks"
    }
  ],
  "x-generator": "netman"
}
```

Lo que tienes que ver en él:

- **`info`** (líneas 189 a 193) sale de `cmd/server/main.go`.
- **`CreateTaskBody`** es un componente, como cada struct con nombre (`Task`, `UpdateTaskBody` y `Problem` también). Sus reglas de tagman pasan a JSON Schema: 
  
  - `title` con `required,max=100`: está en `required` del objeto, con `minLength: 1` y `maxLength: 100`.
  - `priority` con `omitempty,oneof=low normal high`: `omitempty` es un `anyOf` entre el valor vacío (`""`) y las reglas; `oneof` es un `enum`.
  - `tags` con `max=5,dive,required,max=20`: `maxItems: 5` en el array, y lo que va después de `dive` en `items`.
- **`GET /tasks`** es la operación `TasksControllerList`, con el tag `Tasks` (el controller sin `Controller`). El parámetro `X-Limit` lleva `minimum: 0` y `maximum: 50`, de su `validate:"min=0,max=50"`.
- Las respuestas de error usan el esquema `Problem`, el de `application/problem+json`.

`GET /openapi.json` pasa por los middlewares de `NetmanConfig`, que pueden protegerlo. Los de un controller no lo envuelven: no es una ruta de ningún controller.

## Mantenlo al día con -check

Como `openapi.json` está en el repositorio, puede quedar desactualizado: basta cambiar un handler y no generar. `netman -check` no escribe nada, y termina con 1 si un archivo generado no es el que genera el código. Por ejemplo, con `//netman:title API de tareas` en `cmd/server/main.go` y sin generar:

**Terminal**

```
$ go run github.com/keltam-labs/netman/cmd/netman -check ./...
netman: cmd/server/netman_gen.go is out-of-date; run go generate
netman: cmd/server/openapi.json is out-of-date; run go generate
exit status 1
```

Cambian los dos porque la app sirve el documento desde `netman_gen.go`. Con todo al día, `-check` no imprime nada y termina con 0. En el próximo paso lo pones en CI.

## Pruébalo

**Pruébalo**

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

Petición

GET`/tasks`

La operación TasksControllerList de openapi.json: su summary es la primera oración del comentario de List.

Respuesta grabada

200 OK

**access-control-allow-origin:**

*

**cache-control:**

no-store

**content-type:**

application/json

**x-content-type-options:**

nosniff

**x-frame-options:**

DENY

```
[
  {
    "id": 2,
    "title": "Escribir el primer controller",
    "done": false,
    "priority": "normal",
    "tags": [
      "netman",
      "go"
    ]
  },
  {
    "id": 3,
    "title": "Comprar café",
    "done": false,
    "priority": "low",
    "tags": [
      "casa"
    ]
  }
]
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks'
```

Petición

POST`/tasks`

openapi.json dice que title es obligatorio (required, minLength: 1), como la regla de tagman que da este 422.

**Content-Type:**

application/json

**Authorization:**

Bearer ana-token

```
{
  "title": ""
}
```

Respuesta grabada

422 Unprocessable Entity

**cache-control:**

no-store

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

**x-frame-options:**

DENY

```
{
  "type": "about:blank",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "the request has invalid values",
  "errors": [
    {
      "in": "body",
      "pointer": "#/title",
      "rule": "required",
      "detail": "is required"
    }
  ]
}
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/tasks' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer ana-token' \
  --data-raw '{"title":""}'
```

- **Pedir openapi.json** devuelve el documento entero, el mismo del repositorio. Trae las cabeceras del middleware global, pero no `cache-control`, que es del controller.
- **Listar las tareas** es la operación `TasksControllerList`. Su `summary` es la primera oración del comentario de `List`.
- **Crear una tarea sin título** es el 422 de un título vacío: la regla que `openapi.json` describe con `required` y `minLength: 1`.

Punto de control

- `curl localhost:8080/openapi.json` devuelve la API con el título `Tareas API` y la versión `1.0.0`.
- Cada operación tiene su `summary` y su `description`.
- `go run github.com/keltam-labs/netman/cmd/netman -check ./...` no imprime nada.

`go test ./...`

## Errores frecuentes

### Servir el archivo en una ruta que ya existe

La ruta de `//netman:openapi` no puede coincidir con otra. Con `//netman:openapi /tasks`:

```text
cmd/server/main.go:7:1: netman: //netman:openapi /tasks conflicts with a route: GET /tasks matches the same requests as GET /tasks (NT103)
  openapi.json is served at GET /tasks; choose another path
```

**Cómo se arregla:** elige otra ruta, como `/openapi.json`. Más en [NT103](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt103).

### Editar openapi.json a mano

El archivo es de netman: lo que cambies a mano se pierde en la siguiente generación. Y si donde va el suyo, en el paquete de `main`, junto a `netman_gen.go`, hay un `openapi.json` que netman no generó, como uno escrito por ti, no genera nada y lo informa con [NT009](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt009). **Cómo se arregla:** cambia el código, no el archivo. Si editaste uno que generó netman, bórralo y genera: netman lo vuelve a escribir.

### Cambiar un handler sin generar

`openapi.json` queda viejo, y la app sigue sirviendo el anterior. **Cómo se arregla:** `go generate ./...` (o `netman dev`, que genera solo). En CI, `-check` lo detecta, como viste arriba.

## Comprueba lo que aprendiste

Comprueba lo que aprendisteEl comentario de `List` es «List devuelve las tareas pendientes, ordenadas por id.» seguido de un párrafo. ¿Qué es el `summary` de la operación?

- El párrafo

- «List devuelve las tareas pendientes, ordenadas por id.»

- «devuelve las tareas pendientes, ordenadas por id»

- El nombre `TasksControllerList`

El `summary` es la **primera oración** del comentario, tal cual: netman no quita el nombre del método. El comentario entero, con el párrafo, es la `description`, y `TasksControllerList` es el `operationId`.Comprueba lo que aprendiste`Title` tiene `validate:"required,max=100"`. ¿Cómo lo describe `openapi.json`?

- No lo describe: las reglas solo existen en Go

- Con `x-tagman-rules`

- En `required` del objeto, con `minLength: 1` y `maxLength: 100`

- Con `pattern`

Las reglas de tagman pasan a JSON Schema: `required` en un string es `required` del objeto y `minLength: 1`, y `max=100` es `maxLength: 100`. `x-tagman-rules` es para las reglas propias.

## Resumen

- `openapi.json` (OpenAPI 3.1) sale de tus tipos, comentarios y reglas; se versiona en el repositorio y no se edita a mano.
- El comentario del paquete de `main` es la descripción; `//netman:title` y `//netman:version`, el título y la versión.
- La primera oración del comentario de un handler es el `summary`, y el comentario entero, la `description`.
- Las reglas `validate` pasan a JSON Schema, y los errores usan `Problem`.
- `//netman:openapi /openapi.json` sirve el archivo; `netman -check` falla si quedó desactualizado.

[Siguiente · paso 13A produccióngo build, PORT, -check en CI y cómo actualizar netman.](https://docs.keltam.com/netman/docs/tutorial/13-produccion/)
