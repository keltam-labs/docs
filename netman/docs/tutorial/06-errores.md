# Errores con RFC 9457

Responde con netman.Conflict y compañía, crea tus propios *netman.Problem y guarda la causa en el log con WithCause.

Tu API ya rechaza las peticiones mal formadas, pero todavía no tiene reglas propias: se pueden crear dos tareas con el mismo título y borrar una que no está hecha. En este paso agregas esas reglas y respondes con errores claros para el cliente, sin que se te escape un detalle interno.

En este paso vas a:

- Responder con los errores de netman, como `netman.Conflict`.
- Crear un `*netman.Problem` propio, con su `type` y su `title`.
- Guardar la causa de un error en el log con `WithCause`, sin que llegue al cliente.
- Ver qué pasa con cualquier otro error: un 500 sin detalles.

## Errores en netman

Ya usaste `netman.NotFound` para una tarea que no existe. Es uno de los errores del paquete `netman`: cada uno es un `*netman.Problem`, que netman responde como un problema de [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) en `application/problem+json`:

```json
{"type":"about:blank","title":"Not Found","status":404,"detail":"task 3 does not exist"}
```

Cada función recibe un formato y sus argumentos, como `fmt.Sprintf`, que dan el `detail`:

| Función | Status |
| --- | --- |
| `netman.BadRequest` | 400 |
| `netman.Unauthorized` | 401 |
| `netman.Forbidden` | 403 |
| `netman.NotFound` | 404 |
| `netman.Conflict` | 409 |
| `netman.Unprocessable` | 422 |
| `netman.TooManyRequests` | 429 |

La regla es simple: lo que el cliente debe ver es un `*netman.Problem`. **Cualquier otro error es un 500 sin detalles**, con el error en el log. Así un mensaje interno («connection refused», una consulta SQL) nunca llega al cliente por accidente. Todo esto está en la guía [Errores y validación](https://docs.keltam.com/netman/docs/guias/errores/).

**Archivos del proyecto`06-errores/`**

- **cmd/**

  - **server/**

    - main_test.gocambia
    - main.go
    - netman_gen_test.gogenerado
    - netman_gen.gogenerado
    - netman_scope_gen.gogenerado
    - newman_gen.gogenerado
    - openapi.jsoncambiagenerado
- **internal/**

  - **tasks/**

    - **api/**

      - doc.go
      - newman_structs_gen.gogenerado
      - problems.gonuevo
      - tagman_gen.gogenerado
      - tasks_controller.gocambia
      - tasks_dto.go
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

Respecto de `05-validacion`: 1 nuevo, 3 cambian.generadolo escribe `go generate`: no se edita a mano.

## Agrega las reglas de las tareas

Edita el controller y escribe el problema HTTP en `internal/tasks/api`. Comprueba ambos conflictos en `cmd/server/main_test.go`.

1. **Un error de dominio para el título repetido.** En `internal/tasks/api/tasks_controller.go`, agrega los imports `errors` y `fmt`, y al final del archivo `errTitleTaken` y `save`:

   **internal/tasks/api/tasks_controller.go**

   ```go
   package api

   import (
     "context"
     "errors"
     "fmt"
     "maps"
     "slices"
     "sync"
   // errTitleTaken es el error de save cuando otra tarea tiene el mismo título.
   var errTitleTaken = errors.New("title taken")

   // save guarda t si ninguna otra tarea tiene su título. Se llama con el
   // mutex tomado.
   func (c *TasksController) save(t Task) error {
     for _, other := range c.tasks {
       if other.ID != t.ID && other.Title == t.Title {
         return fmt.Errorf("task %d has title %q: %w", other.ID, t.Title, errTitleTaken)
       }
     }
     c.tasks[t.ID] = t
     return nil
   }

   // saveError convierte un error de save en el de la respuesta.
   func saveError(err error, title string) error {
     if errors.Is(err, errTitleTaken) {
       // El cliente ve el 409; la causa, con el id de la otra tarea, queda
       // en la línea de log de la petición.
       return netman.Conflict("a task titled %q already exists", title).WithCause(err)
     }
     return err // cualquier otro error es un 500 sin detalles para el cliente
   }
   ```

   - `errTitleTaken` es un error centinela: el que devolvería un índice único de una base de datos. No sabe nada de HTTP.
   - `save` guarda la tarea si ninguna otra tiene su título. Si hay otra, envuelve `errTitleTaken` con `%w` y agrega el id de la otra tarea: un dato útil para ti, que no tiene por qué ver el cliente.
2. **Traduce el error a uno de netman.** Debajo de `save`, agrega `saveError`:

   **internal/tasks/api/tasks_controller.go**

   ```go
   // saveError convierte un error de save en el de la respuesta.
   func saveError(err error, title string) error {
     if errors.Is(err, errTitleTaken) {
       // El cliente ve el 409; la causa, con el id de la otra tarea, queda
       // en la línea de log de la petición.
       return netman.Conflict("a task titled %q already exists", title).WithCause(err)
     }
     return err // cualquier otro error es un 500 sin detalles para el cliente
   }
   ```

   - `errors.Is(err, errTitleTaken)` reconoce el error aunque venga envuelto.
   - `netman.Conflict(...)` es el 409 que ve el cliente, con un `detail` que solo dice lo que él mandó.
   - `.WithCause(err)` le agrega la causa, con el id de la otra tarea. La causa no llega al cliente: queda en la línea de log de la petición.
   - Cualquier otro error se devuelve tal cual, y es un 500 sin detalles.
3. **Usa `save` en `Create` y `Update`.** Donde guardaban la tarea con `c.tasks[t.ID] = t`, ahora llaman a `save` y responden con `saveError`:

   **internal/tasks/api/tasks_controller.go**

   ```go
   //netman:post /tasks
   //netman:status 201
   func (c *TasksController) Create(ctx context.Context, in CreateTaskIn) (Task, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     t := Task{ID: c.next, Title: in.Body.Title, Priority: in.Body.Priority, Tags: in.Body.Tags}
     if t.Priority == "" {
       t.Priority = "normal"
     }
     if err := c.save(t); err != nil {
       return Task{}, saveError(err, t.Title)
     }
     c.next++
     return t, nil
   }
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
     if err := c.save(t); err != nil {
       return Task{}, saveError(err, t.Title)
     }
     return t, nil
   }

     return err // cualquier otro error es un 500 sin detalles para el cliente
   }
   ```

   En `Create`, `c.next++` va después de guardar: si el título está tomado, el id no se gasta.
4. **Un problema propio para borrar una tarea pendiente.** Desde ahora solo se borra una tarea completada. Agrega `taskNotDone` en `internal/tasks/api/problems.go` y úsalo en `Delete`:

   **internal/tasks/api/problems.go**

   ```go
   package api

   import (
     "fmt"
     "net/http"

     "github.com/keltam-labs/netman"
   )

   // taskNotDone es un *netman.Problem propio: con Type y Title, el cliente
   // distingue este 409 de los demás sin leer el detalle.
   func taskNotDone(id int64) *netman.Problem {
     return &netman.Problem{
       Status: http.StatusConflict,
       Type:   "https://example.com/problems/task-not-done",
       Title:  "Task not done",
       Detail: fmt.Sprintf("task %d is not done; complete it before deleting it", id),
     }
   }
   ```

   `taskNotDone` arma el `*netman.Problem` a mano:

   - `Status: http.StatusConflict`: tiene que ser de 400 a 599.
   - `Type`: una URI que identifica la clase de problema. Sin él es `about:blank`, un problema que su status ya explica. Con él, el cliente distingue este 409 del de título repetido sin leer el `detail`.
   - `Title`: un resumen corto de la clase de problema. Sin él es el texto del status, como `Conflict`.
   - `Detail`: lo que pasó esta vez, para el cliente.
5. **Comprueba tus cambios.** Este es el cambio completo de `internal/tasks/api/tasks_controller.go` respecto del paso anterior:

   **Cambios respecto de 05-validacion+39−4**

   **internal/tasks/api/tasks_controller.go**

   ```go
     "context"
     "errors"
     "fmt"
     "maps"
     }
     if err := c.save(t); err != nil {
       return Task{}, saveError(err, t.Title)
     }
     c.next++
     c.tasks[t.ID] = t
     return t, nil
     }
     c.tasks[t.ID] = t
     if err := c.save(t); err != nil {
       return Task{}, saveError(err, t.Title)
     }
     return t, nil
   }

   // Delete borra una tarea. Con 204 la respuesta no tiene cuerpo: el handler
   // Delete borra una tarea completada. Con 204 la respuesta no tiene cuerpo: el handler
   // devuelve struct{}.
     defer c.mu.Unlock()
     if _, ok := c.tasks[in.ID]; !ok {
     t, ok := c.tasks[in.ID]
     if !ok {
       return struct{}{}, netman.NotFound("task %d does not exist", in.ID)
     }
     if !t.Done {
       return struct{}{}, taskNotDone(t.ID)
     }
     delete(c.tasks, in.ID)
     return struct{}{}, nil
   }

   // errTitleTaken es el error de save cuando otra tarea tiene el mismo título.
   var errTitleTaken = errors.New("title taken")

   // save guarda t si ninguna otra tarea tiene su título. Se llama con el
   // mutex tomado.
   func (c *TasksController) save(t Task) error {
     for _, other := range c.tasks {
       if other.ID != t.ID && other.Title == t.Title {
         return fmt.Errorf("task %d has title %q: %w", other.ID, t.Title, errTitleTaken)
       }
     }
     c.tasks[t.ID] = t
     return nil
   }

   // saveError convierte un error de save en el de la respuesta.
   func saveError(err error, title string) error {
     if errors.Is(err, errTitleTaken) {
       // El cliente ve el 409; la causa, con el id de la otra tarea, queda
       // en la línea de log de la petición.
       return netman.Conflict("a task titled %q already exists", title).WithCause(err)
     }
     return err // cualquier otro error es un 500 sin detalles para el cliente
   }
   ```
6. **Prueba los conflictos.** En `cmd/server/main_test.go`, agrega `TestConflicts`:

   **Cambios respecto de 05-validacion+13−0**

   **cmd/server/main_test.go**

   ```go
     }
   }

   func TestConflicts(t *testing.T) {
     c := newNetmanClient()
     _, err := c.TasksControllerCreate(api.CreateTaskIn{Body: api.CreateTaskBody{Title: "Comprar café"}})
     var p *netman.Problem
     if !errors.As(err, &p) || p.Status != http.StatusConflict {
       t.Errorf("duplicate title: want a 409, got %v", err)
     }
     _, err = c.TasksControllerDelete(api.DeleteTaskIn{ID: 3})
     if !errors.As(err, &p) || p.Type != "https://example.com/problems/task-not-done" {
       t.Errorf("pending task: want task-not-done, got %v", err)
     }
   }
   ```

   Un título repetido vuelve como un `*netman.Problem` con `Status` 409, y la tarea pendiente, con el `Type` propio. Así prueba un cliente que su problema es el que espera.

## Genera y prueba

**Terminal**

```
$ go generate ./...
netman: written openapi.json
```

No cambió ninguna ruta, ningún `In` y ningún tag, así que `netman_gen.go` y `tagman_gen.go` siguen iguales y netman no los reescribe. Solo cambia `openapi.json`, porque el comentario de `Delete`, que es la descripción de su operación, ahora dice «completada».

**Terminal**

```
$ go test ./...
ok   example.com/tareas/cmd/server 0.290s
```

## Pruébalo

**Pruébalo**

Respuestas **reales**, grabadas de la app del paso `06-errores` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

POST`/tasks`

netman.Conflict da un 409. La causa, que dice qué tarea tiene el título, va con WithCause: queda en el log y no llega al cliente.

**Content-Type:**

application/json

```
{
  "title": "Comprar café"
}
```

Respuesta grabada

409 Conflict

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "a task titled \"Comprar café\" already exists"
}
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/tasks' \
  -H 'Content-Type: application/json' \
  --data-raw '{"title":"Comprar café"}'
```

Petición

PATCH`/tasks/2`

Update pasa por el mismo save, y su error se convierte igual.

**Content-Type:**

application/json

```
{
  "title": "Instalar netman"
}
```

Respuesta grabada

409 Conflict

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "a task titled \"Instalar netman\" already exists"
}
```

**Equivalente con curl**

```
curl -i \
  -X PATCH \
  'http://localhost:8080/tasks/2' \
  -H 'Content-Type: application/json' \
  --data-raw '{"title":"Instalar netman"}'
```

Petición

DELETE`/tasks/3`

Un *netman.Problem propio: su Type y su Title distinguen este 409 de los demás.

Respuesta grabada

409 Conflict

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "https://example.com/problems/task-not-done",
  "title": "Task not done",
  "status": 409,
  "detail": "task 3 is not done; complete it before deleting it"
}
```

**Equivalente con curl**

```
curl -i -X DELETE 'http://localhost:8080/tasks/3'
```

Petición

PATCH`/tasks/3`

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
  "id": 3,
  "title": "Comprar café",
  "done": true,
  "priority": "low",
  "tags": [
    "casa"
  ]
}
```

**Equivalente con curl**

```
curl -i \
  -X PATCH \
  'http://localhost:8080/tasks/3' \
  -H 'Content-Type: application/json' \
  --data-raw '{"done":true}'
```

Petición

DELETE`/tasks/3`

Respuesta grabada

204 No Content

Sin cuerpo.

**Equivalente con curl**

```
curl -i -X DELETE 'http://localhost:8080/tasks/3'
```

Petición

GET`/tasks/3`

netman.NotFound, como desde el paso 3.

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
curl -i 'http://localhost:8080/tasks/3'
```

- **Crear una tarea con un título que ya existe:** un 409 de `netman.Conflict`. La respuesta no dice qué tarea tiene ese título: eso está en la causa.
- **Renombrar con un título que ya existe:** el mismo `saveError`, desde `Update`.
- **Borrar una tarea pendiente:** el problema propio, con su `type` y su `title`.
- **Completarla** y **borrarla:** ahora sí, 200 y 204.
- **Ya no existe:** el 404 de `netman.NotFound`, que ya conocías.

### Lo que ve el log

La causa de `WithCause` no está en la respuesta, pero sí en la línea de log de la petición, en el atributo `err`. Esta es la del título repetido, real:

```text
2026/12/06 10:44:35 INFO request method=POST path=/tasks status=409 duration=402.333µs bytes=113 id=ac28e7a161986c117a8c37aad8e2b005 err="409 Conflict: a task titled \"Comprar café\" already exists: task 3 has title \"Comprar café\": title taken"
```

El `err` junta el problema y su causa: ahí está el id de la otra tarea. La línea sigue en nivel `INFO`, porque un 4xx es un error del cliente, no de tu app. Y como el error puede citar lo que mandó el cliente, el log toma de él hasta 1 KiB.

### Un error inesperado

¿Y si `Get` devolviera un error cualquiera, como el de un disco que falla? Esta respuesta es real, pero no está en la app: se provocó con un `Get` que devuelve `errors.New("disk is on fire")` para el id 2.

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/problem+json
X-Content-Type-Options: nosniff
X-Request-Id: 261d7fbf9e23a3bafd1f95b75740b14e


{"type":"about:blank","title":"Internal Server Error","status":500}
```

El cliente no ve el mensaje, solo el 500 y el `X-Request-Id`. El error queda en el log, ahora en nivel `ERROR`, con el mismo id:

```text
2026/12/06 10:52:13 ERROR request method=GET path=/tasks/2 status=500 duration=303.75µs bytes=68 id=261d7fbf9e23a3bafd1f95b75740b14e err="disk is on fire"
```

Si alguien te reporta un 500, pídele el `X-Request-Id` de la respuesta: es el `id` de su línea de log, con el error completo.

Punto de control

- `go generate ./...` termina sin errores.
- Crear una tarea con el título `Comprar café` responde 409, sin la causa en el cuerpo, y la causa aparece en el log de `netman dev`.
- `curl -i -X DELETE localhost:8080/tasks/3` responde 409 con `"type":"https://example.com/problems/task-not-done"`.
- `TestConflicts` pasa.

`go test ./...`

## Errores frecuentes

### Devolver `fmt.Errorf` y esperar que el cliente lo vea

`return Task{}, fmt.Errorf("the title %q is taken", title)` no es un 409 con ese mensaje: es un 500 sin detalles, como el de arriba. Lo que el cliente debe ver va en un `*netman.Problem`: `netman.Conflict("a task titled %q already exists", title)`. Si además quieres el error original en el log, agrégalo con `.WithCause(err)`.

### Un `*netman.Problem` sin `Status`

Un `&netman.Problem{Title: "Task not done"}`, sin `Status` o con uno fuera de 400 a 599, se responde como un 500. Pon siempre el status, con las constantes de `net/http`: `Status: http.StatusConflict`.

### Datos internos en `Detail`

`Detail` llega al cliente tal cual. Un id de otra tarea, una consulta SQL o el nombre de un servidor no van ahí: van en la causa, con `WithCause`, que solo ve el log.

## Repaso

Comprueba lo que aprendisteUn handler devuelve `fmt.Errorf("query failed: %w", err)`. ¿Qué recibe el cliente?

- Un 500 con `"detail":"query failed: …"`

- Un 400 con el error en `errors`

- Un 500 sin `detail`: el error queda en el log

- La conexión se corta sin respuesta

Solo un `*netman.Problem` llega al cliente. Cualquier otro error es un **500 sin detalles**, y el error queda en la línea de log de la petición, en nivel `ERROR`.Comprueba lo que aprendiste¿Dónde aparece la causa que agregas con `WithCause`?

- En el `detail` de la respuesta

- En el atributo `err` de la línea de log de la petición

- En una cabecera de la respuesta

La causa nunca llega al cliente: queda en la línea de log de la petición, en el atributo `err`. Un 4xx con causa sigue en nivel `INFO`.

## Resumen

- Los errores que ve el cliente son `*netman.Problem`, en `application/problem+json` (RFC 9457): `netman.NotFound`, `Conflict`, `Forbidden` y compañía.
- Un `*netman.Problem` propio lleva `Status` (de 400 a 599), y si quieres `Type`, `Title` y `Detail`.
- `WithCause(err)` guarda la causa en el log, en el atributo `err`, sin mostrarla al cliente.
- Cualquier otro error es un 500 sin detalles, con el error en el log y el `X-Request-Id` para encontrarlo.
- Traduce los errores de dominio con `errors.Is`, en un solo lugar (`saveError`).

[Siguiente · paso 7Capas, repositorios y casos de usoCasos de uso y repositorios conectados por newman.](https://docs.keltam.com/netman/docs/tutorial/07-servicios/)
