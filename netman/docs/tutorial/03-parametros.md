# Parámetros de la petición

Lee el path, la query y las cabeceras desde los campos del struct In, y agrega GET /tasks/{id}.

Al terminar este paso, `GET /tasks` filtra por estado y etiquetas, y `GET /tasks/{id}` devuelve una tarea o un 404.

**En este paso vas a:**

- leer parámetros de la query, de una cabecera y del path con tags en `In`;
- agregar una ruta con un parámetro en el path, `GET /tasks/{id}`;
- responder un 404 con `netman.NotFound`;
- ver el 400 que da netman cuando un parámetro no se puede leer.

## De dónde sale cada dato

En el paso anterior, `List` recibía `in struct{}`: no leía nada. Ahora su `In` tiene campos, y cada campo dice **de dónde sale** con un tag:

| Tag | Lee |
| --- | --- |
| `path:"id"` | el segmento `{id}` de la ruta |
| `query:"done"` | el parámetro `?done=` de la URL |
| `header:"X-Limit"` | la cabecera `X-Limit` |
| `cookie:"session"` | la cookie `session` |

netman genera el código que lee cada campo, lo convierte a su tipo y llama a tu handler con el `In` ya lleno. Pasa el puntero (o haz foco con Tab) sobre cada parte de esta petición para ver a qué campo llega:

Petición HTTP

```
GET /tasks?done=true&tag=netman HTTP/1.1
Host: localhost:8080
X-Limit: 10
```

struct In

```
type ListTasksIn struct {
Done  bool     `query:"done"`
Tags  []string `query:"tag"`
Limit int      `header:"X-Limit"`
}
```

**Pasa el mouse o navega con Tab por las partes resaltadas para ver de dónde sale cada campo.**

`?done=true` llega a `Done` por `query:"done"`, leído como `bool`.`?tag=` llega a `Tags`. Al ser un slice, junta los valores repetidos: `?tag=netman&tag=go`.La cabecera `X-Limit` llega a `Limit` por `header:"X-Limit"`, leída como `int`.

Más en [La petición](https://docs.keltam.com/netman/docs/guias/peticion/).

## Escribe los parámetros

**Archivos del proyecto`03-parametros/`**

- **cmd/**

  - **server/**

    - main_test.gocambia
    - main.go
    - netman_gen_test.gocambiagenerado
    - netman_gen.gocambiagenerado
    - netman_scope_gen.gogenerado
    - newman_gen.gogenerado
    - openapi.jsoncambiagenerado
- **internal/**

  - **tasks/**

    - **api/**

      - doc.go
      - newman_structs_gen.gogenerado
      - tasks_controller.gocambia
      - tasks_dto.gocambia
    - **data/**

      - **datasource/**

        - doc.go
      - doc.go
    - **domain/**

      - doc.go
    - **usecase/**

      - doc.go
- AGENTS.md
- go.mod
- go.sumgenerado
- newman.yaml

Respecto de `02-controller`: 0 nuevos, 6 cambian.generadolo escribe `go generate`: no se edita a mano.

Edita el controller y los DTOs en `internal/tasks/api` y las pruebas en `cmd/server/main_test.go`.

1. **Cambia `internal/tasks/api/tasks_controller.go`.** Estos son todos sus cambios respecto del paso anterior: el import de netman, los filtros de `List` y la ruta nueva, `Get`, al final del archivo.

   **Cambios respecto de 02-controller+36−3**

   **internal/tasks/api/tasks_controller.go**

   ```go
     "maps"
     "slices"
     "sync"

     "github.com/keltam-labs/netman"
   )

   // TasksController atiende las rutas de las tareas. Por ahora las guarda él
     }
   }

   // List devuelve todas las tareas, ordenadas por id.
   // List devuelve las tareas pendientes, o las completadas con ?done=true,
   // ordenadas por id.
   //
   //netman:get /tasks
   func (c *TasksController) List(ctx context.Context, in struct{}) ([]Task, error) {
   func (c *TasksController) List(ctx context.Context, in ListTasksIn) ([]Task, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     out := []Task{}
     for _, id := range slices.Sorted(maps.Keys(c.tasks)) {
       out = append(out, c.tasks[id])
       t := c.tasks[id]
       if t.Done != in.Done || !hasAll(t.Tags, in.Tags) {
         continue
       }
       if in.Limit > 0 && len(out) == in.Limit {
         break
       }
       out = append(out, t)
     }
     return out, nil
   }

   // hasAll dice si have tiene todas las etiquetas de want.
   func hasAll(have, want []string) bool {
     for _, tag := range want {
       if !slices.Contains(have, tag) {
         return false
       }
     }
     return true
   }

   // Get devuelve una tarea.
   //
   //netman:get /tasks/{id}
   func (c *TasksController) Get(ctx context.Context, in GetTaskIn) (Task, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     t, ok := c.tasks[in.ID]
     if !ok {
       return Task{}, netman.NotFound("task %d does not exist", in.ID)
     }
     return t, nil
   }
   ```

   **Cambios respecto de 02-controller+12−0**

   **internal/tasks/api/tasks_dto.go**

   ```go
     Tags     []string `json:"tags,omitempty"`
   }

   // ListTasksIn son los filtros de List: cada campo dice de dónde sale.
   type ListTasksIn struct {
     Done  bool     `query:"done"`     // ?done=true: las completadas; sin él, las pendientes
     Tags  []string `query:"tag"`      // ?tag=a&tag=b: las que tienen todas esas etiquetas
     Limit int      `header:"X-Limit"` // cuántas como máximo; 0 es todas
   }

   // GetTaskIn lee el id del path: el campo con path:"id" es el {id} de la ruta.
   type GetTaskIn struct {
     ID int64 `path:"id"`
   }
   ```

   Primero, **los filtros de `List`**. `ListTasksIn` vive en `internal/tasks/api/tasks_dto.go`, y `List` lo recibe como su `In`:

   - **`Done bool query:"done"`**: `?done=true` da las completadas. Un `bool` que no viene es `false`, así que sin `?done` son las pendientes.
   - **`Tags []string query:"tag"`**: un slice junta los valores repetidos de la query, `?tag=netman&tag=go`. `hasAll` deja las tareas que tienen todas esas etiquetas.
   - **`Limit int header:"X-Limit"`**: cuántas tareas devolver como máximo; 0, o sin la cabecera, son todas.
   - **`List(ctx context.Context, in ListTasksIn)`**: la firma es la misma que antes, con otro `In`.

   El límite va en una cabecera para mostrar `header:"…"` con un efecto visible. En una API real suele ir en la query, como `?limit=10`.

   Después, **la ruta `GET /tasks/{id}`**, con su propio `In`:

   - **`ID int64 path:"id"`** es el `{id}` de la ruta. Cada `{nombre}` de la ruta tiene su campo `path:"nombre"`, y al revés: si falta uno, netman no genera.
   - **`//netman:get /tasks/{id}`**: el patrón es el de `net/http`, con `{id}` como comodín.
   - **`netman.NotFound("task %d does not exist", in.ID)`** arma el `detail` del error con un formato, como `fmt.Sprintf`. netman lo responde como un 404 en `application/problem+json`. Por eso el archivo ahora importa `github.com/keltam-labs/netman`. Los errores tienen su propio [paso 6](https://docs.keltam.com/netman/docs/tutorial/06-errores/).
2. **Prueba los filtros y la ruta nueva** en `cmd/server/main_test.go`:

   **Cambios respecto de 02-controller+29−4**

   **cmd/server/main_test.go**

   ```go
   package main

   import "testing"
   import (
     "errors"
     "net/http"
     "testing"

     "github.com/keltam-labs/netman"

     "example.com/tareas/internal/tasks/api"
   )

   // TestList llama a la ruta en memoria con netmanClient, de
   // netman_gen_test.go.
   // netman_gen_test.go: los campos de In van como parámetros de la petición.
   func TestList(t *testing.T) {
     c := newNetmanClient()
     got, err := c.TasksControllerList(struct{}{})
     if err != nil || len(got) != 3 || got[0].Title != "Instalar netman" {
     got, err := c.TasksControllerList(api.ListTasksIn{Tags: []string{"netman"}})
     if err != nil || len(got) != 1 || got[0].ID != 2 {
       t.Fatalf("pending: got %+v, %v", got, err)
     }
     got, err = c.TasksControllerList(api.ListTasksIn{Done: true})
     if err != nil || len(got) != 1 || got[0].ID != 1 {
       t.Fatalf("done: got %+v, %v", got, err)
     }
   }

   func TestGet(t *testing.T) {
     c := newNetmanClient()
     got, err := c.TasksControllerGet(api.GetTaskIn{ID: 3})
     if err != nil || got.Title != "Comprar café" {
       t.Fatalf("got %+v, %v", got, err)
     }
     _, err = c.TasksControllerGet(api.GetTaskIn{ID: 42})
     var p *netman.Problem
     if !errors.As(err, &p) || p.Status != http.StatusNotFound {
       t.Errorf("want a 404, got %v", err)
     }
   }
   ```

   El cliente generado manda los campos de `In` como parámetros de la petición: `ListTasksIn{Tags: []string{"netman"}}` es `GET /tasks?tag=netman`. Los valores cero no se mandan, como haría un cliente HTTP. Un status de error vuelve como un `*netman.Problem`, que miras con `errors.As`.

## Genera y prueba

**Terminal**

```
$ go generate ./...
$ go test ./...
netman: written netman_gen.go
netman: written openapi.json
netman: written netman_gen_test.go
ok  	example.com/tareas/cmd/server	0.291s
```

Si omites `done`, `Done` conserva su valor cero (`false`). Los valores repetidos de `tag` se reúnen en un slice. Un parámetro que no se puede convertir devuelve **400** antes de llamar a tu handler.

## Los tipos que netman sabe leer

Un parámetro puede ser:

- `string`, `bool`, un entero o un float;
- un tipo con uno de esos tipos de base, como `type Priority string`;
- un tipo con `UnmarshalText([]byte) error`, como `time.Time`; si es tuyo, dale también `MarshalText`, con el que lo escribe el cliente de pruebas (si falta, netman avisa: [NT206](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt206));
- en la query y en las cabeceras, también un slice de cualquiera de ellos.

Las cookies se leen igual. Esta app no las usa, pero un campo así leería la cookie `session`:

```go
type MeIn struct {
  Session string `cookie:"session"`
}
```

Un tipo que netman no sabe leer es un error al generar ([NT203](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt203)).

## Pruébalo

**Pruébalo**

Respuestas **reales**, grabadas de la app del paso `03-parametros` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

GET`/tasks`

Sin ?done, Done es false: List responde las tareas pendientes.

Respuesta grabada

200 OK

**content-type:**

application/json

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

GET`/tasks?done=true`

query:"done" lee ?done=true como un bool.

Respuesta grabada

200 OK

**content-type:**

application/json

```
[
  {
    "id": 1,
    "title": "Instalar netman",
    "done": true,
    "priority": "high",
    "tags": [
      "netman"
    ]
  }
]
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks?done=true'
```

Petición

GET`/tasks?tag=netman&tag=go`

Un slice en la query junta los valores repetidos: ?tag=netman&tag=go.

Respuesta grabada

200 OK

**content-type:**

application/json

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
  }
]
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks?tag=netman&tag=go'
```

Petición

GET`/tasks`

header:"X-Limit" lee la cabecera como un int.

**X-Limit:**

1

Respuesta grabada

200 OK

**content-type:**

application/json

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
  }
]
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks' -H 'X-Limit: 1'
```

Petición

GET`/tasks/3`

El {id} de la ruta llega al campo con path:"id".

Respuesta grabada

200 OK

**content-type:**

application/json

```
{
  "id": 3,
  "title": "Comprar café",
  "done": false,
  "priority": "low",
  "tags": [
    "casa"
  ]
}
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks/3'
```

Petición

GET`/tasks/42`

Get devuelve netman.NotFound: un 404 en application/problem+json.

Respuesta grabada

404 Not Found

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "task 42 does not exist"
}
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks/42'
```

Petición

GET`/tasks/abc`

netman no puede leer "abc" como int64: responde 400 con el parámetro, sin llamar al handler.

Respuesta grabada

400 Bad Request

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "the request has a malformed path parameter",
  "errors": [
    {
      "in": "path",
      "name": "id",
      "detail": "must be an integer"
    }
  ]
}
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks/abc'
```

Petición

GET`/tasks`

Lo mismo vale para la query y las cabeceras.

**X-Limit:**

muchas

Respuesta grabada

400 Bad Request

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "the request has a malformed header parameter",
  "errors": [
    {
      "in": "header",
      "name": "X-Limit",
      "detail": "must be an integer"
    }
  ]
}
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks' -H 'X-Limit: muchas'
```

- **Listar las pendientes**: sin `?done`, `Done` es `false`: las tareas 2 y 3.
- **Listar las completadas**: `?done=true` da la tarea 1.
- **Filtrar por varias etiquetas**: `?tag=netman&tag=go` llega como `[]string{"netman", "go"}`: solo la tarea 2 tiene las dos.
- **Limitar con una cabecera**: `X-Limit: 1` deja una sola de las pendientes.
- **Obtener la tarea 3**: el `{id}` llega a `ID`.
- **Una tarea que no existe**: `Get` devuelve `netman.NotFound`, un 404 con `detail` `task 42 does not exist`.
- **Un id que no es un número**: `abc` no es un `int64`. netman responde 400 sin llamar al handler, y el error dice dónde está: `{"in":"path","name":"id","detail":"must be an integer"}`.
- **Una cabecera que no se puede leer**: lo mismo con `X-Limit: muchas`, ahora con `"in":"header"`.

Fíjate en la diferencia: un valor que **no se puede leer** (`abc` como entero) es un 400. Un valor que se lee pero **no cumple una regla** (un id negativo, por ejemplo) es un 422, que verás con la validación en el [paso 5](https://docs.keltam.com/netman/docs/tutorial/05-validacion/).

Punto de control

- `curl localhost:8080/tasks` responde las tareas 2 y 3, y `curl 'localhost:8080/tasks?done=true'` la tarea 1.
- `curl -H 'X-Limit: 1' localhost:8080/tasks` responde una sola tarea.
- `curl localhost:8080/tasks/3` responde la tarea 3, y `/tasks/42` un 404.

`go test ./...`

## Errores frecuentes

### Un campo de `In` sin origen

Todo campo de `In` dice de dónde sale, salvo `Body` (el cuerpo, en el [paso 4](https://docs.keltam.com/netman/docs/tutorial/04-cuerpo/)). Con un `Search string` sin tag:

```txt
internal/tasks/api/tasks_dto.go:14:2: netman: field Search has no source; tag it with path, query, header or cookie, or name it Body for the JSON of the body (NT201)
```

Agrégale su tag, por ejemplo `query:"search"`. Ver [NT201](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt201).

### Un `{id}` sin su campo `path`

Si la ruta tiene `{id}` y el campo lo lee de otro lado, como `ID int64 query:"id"`:

```txt
internal/tasks/api/tasks_controller.go:68:27: netman: route GET /tasks/{id} has {id}, and no field of api.GetTaskIn has path:"id" (NT202)
```

Cada `{nombre}` de la ruta necesita su campo `path:"nombre"`, y cada campo `path` necesita su `{nombre}` en la ruta. Ver [NT202](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt202).

### Esperar que sin `?done` vengan todas

Un `bool` no distingue «no vino» de `false`: sin `?done`, `Done` es `false` y `List` da las pendientes. Por eso esta app lista las pendientes por defecto. Si quieres «todas» cuando no viene, usa otro tipo, como un `string` con los valores `all`, `done` y `pending`.

## Comprueba lo que aprendiste

Comprueba lo que aprendiste¿Qué responde la app a `GET /tasks/abc`?

- Un 404, porque no hay una tarea `abc`

- Un 400 que nombra el parámetro `id`, sin llamar a `Get`

- Un 422, porque `abc` no pasa la validación

- Un 500, porque `Get` recibe un id inválido

netman no puede leer `abc` como `int64`, así que responde **400** con `in: path` y `name: id`, antes de llamar al handler. El 422 es para valores que se leen pero no cumplen sus reglas `validate`.Comprueba lo que aprendiste¿Cómo lees `?tag=netman&tag=go` en un solo campo?

- `Tags string query:"tag"`, y lo separas por comas

- `Tags []string query:"tag"`

- `Tags []string path:"tag"`

- No se puede: netman lee solo el primer valor

En la query y en las cabeceras, un slice junta todos los valores repetidos del parámetro. En el path no hay slices.

## Resumen

- Cada campo de `In` lleva su origen: `path`, `query`, `header` o `cookie`.
- Cada `{nombre}` de la ruta tiene su campo `path:"nombre"`, y al revés.
- netman lee strings, bools, enteros, floats, tipos con esa base o con `UnmarshalText`, y en query y cabeceras también slices.
- Un parámetro que no viene deja su campo en el valor cero.
- Un valor que no se puede leer es un 400 con el parámetro, sin llamar al handler.
- `netman.NotFound(...)` responde un 404 en `application/problem+json`.

[Siguiente · paso 4Cuerpo JSON y statusPOST, PATCH y DELETE con Body, //netman:status y JSON estricto.](https://docs.keltam.com/netman/docs/tutorial/04-cuerpo/)
