# Cuerpo JSON y status

Crea, cambia y borra tareas con el campo Body, elige el status con //netman:status y conoce el JSON estricto.

Al terminar este paso, tu API crea, cambia y borra tareas: `POST /tasks`, `PATCH /tasks/{id}` y `DELETE /tasks/{id}`.

**En este paso vas a:**

- leer el cuerpo JSON de la petición con el campo `Body`;
- responder 201 y 204 con `//netman:status`;
- hacer un `PATCH` parcial con punteros;
- ver cómo netman rechaza un cuerpo que no es el que la ruta espera.

## El cuerpo de la petición

Los parámetros del paso anterior salen del path, la query o las cabeceras. El cuerpo es distinto: en `In`, el campo que se llama **`Body`** es siempre el JSON del cuerpo, decodificado en su tipo. No lleva tag.

```go
type CreateTaskIn struct {
  Body CreateTaskBody // el JSON del cuerpo
}
```

`Body` puede ir junto a campos `path`, `query` o `header`: un `PATCH` lee el id del path y los cambios del cuerpo. Solo no va en `GET` ni `DELETE`, que no llevan cuerpo.

La respuesta correcta es un 200, salvo que la directiva **`//netman:status`** diga otro status de 200 a 299. Más en [La petición](https://docs.keltam.com/netman/docs/guias/peticion/) y [Directivas](https://docs.keltam.com/netman/docs/directivas/).

## Escribe las rutas

**Archivos del proyecto`04-cuerpo/`**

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

Respecto de `03-parametros`: 0 nuevos, 6 cambian.generadolo escribe `go generate`: no se edita a mano.

1. **Agrega las tres rutas a `internal/tasks/api/tasks_controller.go`**, después de `Get`. Incorpora también `next` e inicialízalo en `Init` para asignar los ids. El resto del archivo no cambia:

   **Cambios respecto de 03-parametros+59−2**

   **internal/tasks/api/tasks_controller.go**

   ```go
     mu    sync.Mutex     `newman:"-"`
     tasks map[int64]Task `newman:"-"`
     next  int64          `newman:"-"`
   }

   // Init corre una vez, después de que newman crea el controller: deja unas
   // tareas de ejemplo.
   func (c *TasksController) Init() {
     c.tasks = map[int64]Task{}
     for i, t := range []Task{
     c.next = 1
     for _, t := range []Task{
       {Title: "Instalar netman", Done: true, Priority: "high", Tags: []string{"netman"}},
       {Title: "Escribir el primer controller", Priority: "normal", Tags: []string{"netman", "go"}},
       {Title: "Comprar café", Priority: "low", Tags: []string{"casa"}},
     } {
       t.ID = int64(i + 1)
       t.ID = c.next
       c.next++
       c.tasks[t.ID] = t
     }
     return t, nil
   }

   // Create agrega una tarea y responde 201 con ella.
   //
   //netman:post /tasks
   //netman:status 201
   func (c *TasksController) Create(ctx context.Context, in CreateTaskIn) (Task, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     t := Task{ID: c.next, Title: in.Body.Title, Priority: in.Body.Priority, Tags: in.Body.Tags}
     if t.Priority == "" {
       t.Priority = "normal"
     }
     c.next++
     c.tasks[t.ID] = t
     return t, nil
   }

   // Update cambia los campos que trae el cuerpo.
   //
   //netman:patch /tasks/{id}
   func (c *TasksController) Update(ctx context.Context, in UpdateTaskIn) (Task, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     t, ok := c.tasks[in.ID]
     if !ok {
       return Task{}, netman.NotFound("task %d does not exist", in.ID)
     }
     if in.Body.Title != nil {
       t.Title = *in.Body.Title
     }
     if in.Body.Done != nil {
       t.Done = *in.Body.Done
     }
     if in.Body.Priority != nil {
       t.Priority = *in.Body.Priority
     }
     c.tasks[t.ID] = t
     return t, nil
   }

   // Delete borra una tarea. Con 204 la respuesta no tiene cuerpo: el handler
   // devuelve struct{}.
   //
   //netman:delete /tasks/{id}
   //netman:status 204
   func (c *TasksController) Delete(ctx context.Context, in DeleteTaskIn) (struct{}, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     if _, ok := c.tasks[in.ID]; !ok {
       return struct{}{}, netman.NotFound("task %d does not exist", in.ID)
     }
     delete(c.tasks, in.ID)
     return struct{}{}, nil
   }
   ```

   **Cambios respecto de 03-parametros+32−0**

   **internal/tasks/api/tasks_dto.go**

   ```go
     ID int64 `path:"id"`
   }

   // CreateTaskIn es la petición de Create: el campo Body siempre es el JSON
   // del cuerpo.
   type CreateTaskIn struct {
     Body CreateTaskBody
   }

   // CreateTaskBody es la tarea nueva.
   type CreateTaskBody struct {
     Title    string   `json:"title"`
     Priority string   `json:"priority"` // "normal" si no viene
     Tags     []string `json:"tags"`
   }

   // UpdateTaskIn junta el id del path y el cuerpo.
   type UpdateTaskIn struct {
     ID   int64 `path:"id"`
     Body UpdateTaskBody
   }

   // UpdateTaskBody tiene punteros: un campo que no viene en el JSON queda en
   // nil, y la tarea lo conserva.
   type UpdateTaskBody struct {
     Title    *string `json:"title"`
     Done     *bool   `json:"done"`
     Priority *string `json:"priority"`
   }

   // DeleteTaskIn es la petición de Delete: DELETE no lleva cuerpo.
   type DeleteTaskIn struct {
     ID int64 `path:"id"`
   }
   ```

   **Crear, con `POST /tasks`:**

   - **`Body CreateTaskBody`**: el JSON del cuerpo llega aquí. Los tags `json` de `CreateTaskBody` dan los nombres de sus campos.
   - **`//netman:post /tasks`**: la ruta, ahora con `post`.
   - **`//netman:status 201`**: `Create` responde **201 Created** en vez de 200. Va en su propia línea, debajo de la ruta.
   - Si el cuerpo no trae `priority`, la tarea queda en `"normal"`. La tarea nueva toma el id siguiente: la primera que crees es la 4.

   **Cambiar, con `PATCH /tasks/{id}`:**

   - **`ID` y `Body` juntos** en `UpdateTaskIn`: el id sale del path y los cambios, del cuerpo.
   - **Punteros en `UpdateTaskBody`**: un `PATCH` cambia solo lo que manda el cliente. Un campo que no viene en el JSON queda en `nil`, y `Update` lo deja como estaba. Con un `bool` normal no podrías distinguir «no vino» de `false`.
   - **`//netman:patch /tasks/{id}`**. Para reemplazar la tarea entera usarías `//netman:put`, que funciona igual; esta app no lo necesita.

   **Borrar, con `DELETE /tasks/{id}`:**

   - **`DeleteTaskIn`** solo tiene el id: `DELETE` no lleva cuerpo.
   - **`//netman:status 204`**: **204 No Content**, una respuesta sin cuerpo.
   - **`(struct{}, error)`**: con 204 el handler devuelve `struct{}`, porque no hay nada que responder.
2. **Prueba las tres rutas** en `cmd/server/main_test.go`. Agrega `TestCreateUpdateDelete` al final:

   **Cambios respecto de 03-parametros+21−0**

   **cmd/server/main_test.go**

   ```go
     }
   }

   func TestCreateUpdateDelete(t *testing.T) {
     c := newNetmanClient()
     created, err := c.TasksControllerCreate(api.CreateTaskIn{Body: api.CreateTaskBody{Title: "Probar netman"}})
     if err != nil || created.ID == 0 || created.Priority != "normal" {
       t.Fatalf("Create: %+v, %v", created, err)
     }
     done := true
     updated, err := c.TasksControllerUpdate(api.UpdateTaskIn{ID: created.ID, Body: api.UpdateTaskBody{Done: &done}})
     if err != nil || !updated.Done || updated.Title != "Probar netman" {
       t.Fatalf("Update: %+v, %v", updated, err)
     }
     if _, err := c.TasksControllerDelete(api.DeleteTaskIn{ID: created.ID}); err != nil {
       t.Fatalf("Delete: %v", err)
     }
     _, err = c.TasksControllerDelete(api.DeleteTaskIn{ID: created.ID})
     var p *netman.Problem
     if !errors.As(err, &p) || p.Status != http.StatusNotFound {
       t.Errorf("Delete twice: want a 404, got %v", err)
     }
   }
   ```

   El cliente manda `Body` como el JSON del cuerpo, con `Content-Type: application/json`. Para el puntero `Done` de `UpdateTaskBody`, la prueba guarda `true` en una variable y pasa `&done`.

## Genera y prueba

**Terminal**

```
$ go generate ./...
$ go test ./...
netman: written netman_gen.go
netman: written openapi.json
netman: written netman_gen_test.go
ok  	example.com/tareas/cmd/server	0.548s
```

La creación responde **201** con el resultado. Si el JSON de entrada es inválido, el handler no se ejecuta. Al borrar, la respuesta **204** lleva solo el status, sin cuerpo.

## El JSON estricto

netman no adivina: un cuerpo que no es el que la ruta espera se rechaza antes de llegar a tu handler.

| El cuerpo | Respuesta |
| --- | --- |
| tiene un `Content-Type` que no es JSON | **415** |
| no tiene `Content-Type` | se lee como JSON |
| trae un campo que el tipo de `Body` no tiene | **400**, con el campo |
| trae un valor del tipo equivocado | **400**, con el campo |
| trae más de un valor JSON | **400** |
| pasa del límite de tamaño, 1 MiB por defecto | **413** |

El 400 de un campo dice dónde está con un JSON Pointer, como `#/done`. El límite del cuerpo se cambia en la [configuración](https://docs.keltam.com/netman/docs/guias/configuracion/) del servidor, que verás en el [paso 10](https://docs.keltam.com/netman/docs/tutorial/10-configuracion/).

## Pruébalo

Las peticiones se graban en orden, contra la misma app: lo que hace una lo ven las siguientes.

**Pruébalo**

Respuestas **reales**, grabadas de la app del paso `04-cuerpo` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

POST`/tasks`

El JSON llega al campo Body. //netman:status 201 cambia el status de la respuesta.

**Content-Type:**

application/json

```
{
  "title": "Leer la guía de netman",
  "tags": [
    "netman"
  ]
}
```

Respuesta grabada

201 Created

**content-type:**

application/json

```
{
  "id": 4,
  "title": "Leer la guía de netman",
  "done": false,
  "priority": "normal",
  "tags": [
    "netman"
  ]
}
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/tasks' \
  -H 'Content-Type: application/json' \
  --data-raw '{"title":"Leer la guía de netman","tags":["netman"]}'
```

Petición

PATCH`/tasks/4`

PATCH con solo done: los demás campos del cuerpo quedan en nil y la tarea los conserva.

**Content-Type:**

application/json

```
{
  "done": true
}
```

Respuesta grabada

200 OK

**content-type:**

application/json

```
{
  "id": 4,
  "title": "Leer la guía de netman",
  "done": true,
  "priority": "normal",
  "tags": [
    "netman"
  ]
}
```

**Equivalente con curl**

```
curl -i \
  -X PATCH \
  'http://localhost:8080/tasks/4' \
  -H 'Content-Type: application/json' \
  --data-raw '{"done":true}'
```

Petición

GET`/tasks?done=true`

La tarea 4 ya aparece con las completadas: el controller guarda el estado entre peticiones.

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
  },
  {
    "id": 4,
    "title": "Leer la guía de netman",
    "done": true,
    "priority": "normal",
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

DELETE`/tasks/3`

Con //netman:status 204 el handler devuelve struct{} y la respuesta no tiene cuerpo.

Respuesta grabada

204 No Content

Sin cuerpo.

**Equivalente con curl**

```
curl -i -X DELETE 'http://localhost:8080/tasks/3'
```

Petición

DELETE`/tasks/3`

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
  "detail": "task 3 does not exist"
}
```

**Equivalente con curl**

```
curl -i -X DELETE 'http://localhost:8080/tasks/3'
```

Petición

POST`/tasks`

Con un Content-Type que no es JSON, netman responde 415 sin leer el cuerpo.

**Content-Type:**

text/plain

```
Leer la guía
```

Respuesta grabada

415 Unsupported Media Type

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Unsupported Media Type",
  "status": 415,
  "detail": "the body must be JSON, with Content-Type application/json"
}
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/tasks' \
  -H 'Content-Type: text/plain' \
  --data-raw 'Leer la guía'
```

Petición

POST`/tasks`

El JSON es estricto: un campo desconocido es un 400 que lo nombra.

**Content-Type:**

application/json

```
{
  "titel": "Leer la guía"
}
```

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
  "detail": "the body has a field that the request does not take",
  "errors": [
    {
      "in": "body",
      "pointer": "#/titel",
      "detail": "is not a field of the request"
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
  --data-raw '{"titel":"Leer la guía"}'
```

Petición

PATCH`/tasks/2`

done es un bool: "yes" es un 400 que dice dónde está el error.

**Content-Type:**

application/json

```
{
  "done": "yes"
}
```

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
  "detail": "the body has a value of the wrong type",
  "errors": [
    {
      "in": "body",
      "pointer": "#/done",
      "detail": "must be true or false"
    }
  ]
}
```

**Equivalente con curl**

```
curl -i \
  -X PATCH \
  'http://localhost:8080/tasks/2' \
  -H 'Content-Type: application/json' \
  --data-raw '{"done":"yes"}'
```

- **Crear una tarea**: un 201 con la tarea nueva, con el id 4 y la prioridad `normal`, porque el cuerpo no la traía.
- **Completar la tarea nueva**: el cuerpo solo trae `done`. `Title` y `Priority` quedan en `nil`, y la tarea los conserva.
- **Listar las completadas**: la tarea 4 ya está con la 1. El controller es singleton, así que el cambio queda entre peticiones.
- **Borrar la tarea 3**: un 204, sin cuerpo y sin `Content-Type`.
- **Borrarla otra vez**: ya no existe: `netman.NotFound`, un 404.
- **Un cuerpo que no es JSON**: con `Content-Type: text/plain`, netman responde 415 sin leer el cuerpo: `the body must be JSON, with Content-Type application/json`.
- **Un campo que la tarea no tiene**: `titel` en vez de `title` no se ignora en silencio. Es un 400 con `"pointer":"#/titel"` y `"detail":"is not a field of the request"`.
- **Un valor del tipo equivocado**: `"done":"yes"` no es un `bool`. Es un 400 con `"pointer":"#/done"` y `"detail":"must be true or false"`.

Si netman ignorara `titel`, la tarea se crearía sin título y el cliente no sabría por qué. Con el JSON estricto, el error de tipeo sale en la primera petición.

Punto de control

- `curl -i -X POST localhost:8080/tasks -H 'Content-Type: application/json' -d '{"title":"Probar netman"}'` responde `201 Created` con la tarea nueva.
- `curl -i -X DELETE localhost:8080/tasks/3` responde `204 No Content`, y la segunda vez un 404.
- Un cuerpo con un campo de más responde 400.

`go test ./...`

## Errores frecuentes

### `Body` en un `DELETE` o un `GET`

Esas peticiones no llevan cuerpo. Con un campo `Body` en `DeleteTaskIn`:

```txt
internal/tasks/api/tasks_dto.go:53:2: netman: DELETE requests have no body; read the field from path, query or header (NT204)
```

Lee el dato del path, la query o una cabecera. Ver [NT204](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt204).

### Un 204 que devuelve algo

Una respuesta 204 no tiene cuerpo. Con `Delete` devolviendo `(Task, error)`:

```txt
internal/tasks/api/tasks_controller.go:125:27: netman: a 204 response has no body: Delete must return (struct{}, error) (NT106)
```

Devuelve `struct{}`, o usa otro status si quieres responder la tarea borrada. Ver [NT106](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt106).

### `//netman:status` para un error

`//netman:status` es el status de la respuesta **correcta**. Con `//netman:status 404` en `Create`:

```txt
internal/tasks/api/tasks_controller.go:84:1: netman: //netman:status takes one status of success, from 200 to 299, as in //netman:status 201 (NT106)
  errors set their status with a problem: return netman.NotFound(...)
```

Los errores llevan su status en el error que devuelve el handler, como `netman.NotFound(...)`.

## Comprueba lo que aprendiste

Comprueba lo que aprendisteEl cliente manda `{"titel":"Leer la guía"}` a `POST /tasks`. ¿Qué responde netman?

- Un 201 con una tarea sin título

- Un 400 que señala `#/titel`

- Un 415, porque el JSON no es válido

- Un 422 con un error por campo

El JSON del cuerpo es estricto: un campo que el tipo de `Body` no tiene es un **400** con su JSON Pointer. El 415 es para un `Content-Type` que no es JSON, y el 422, para valores que no cumplen sus reglas `validate`.Comprueba lo que aprendiste¿Por qué `UpdateTaskBody` usa `*bool` y no `bool` para `Done`?

- Porque netman no sabe leer un `bool` del cuerpo

- Para distinguir un campo que no vino (`nil`) de uno que vino con `false`

- Porque `PATCH` exige punteros en todos los campos

- Para que el JSON de la respuesta lleve `null`

Un `PATCH` cambia solo lo que manda el cliente. Con `*bool`, un `done` que no viene queda en `nil` y la tarea lo conserva; con `bool` sería `false` y la marcaría como pendiente.

## Resumen

- El campo `Body` de `In` es el JSON del cuerpo. No va en `GET` ni `DELETE`.
- `//netman:status` elige el status de la respuesta correcta, de 200 a 299. Con 204, el handler devuelve `struct{}` y no hay cuerpo.
- Los punteros en el cuerpo distinguen «no vino» de un valor cero.
- El JSON es estricto: 415 por otro `Content-Type`, 400 por un campo desconocido, un tipo equivocado o más de un valor, y 413 por un cuerpo demasiado grande.

[Siguiente · paso 5Validación con tagmanTags validate y el 422 con un error por campo.](https://docs.keltam.com/netman/docs/tutorial/05-validacion/)
