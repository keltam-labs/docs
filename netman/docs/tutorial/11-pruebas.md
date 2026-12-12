# Pruebas con netmanClient

Prueba toda la API en memoria con el cliente tipado que genera netman, lee los errores como *netman.Problem y aísla cada prueba con newmanReplace.

Desde el paso 2 escribes pruebas con `newNetmanClient()`, una por pieza nueva. Ahora que la API está completa, vas a reescribir `cmd/server/main_test.go` para probarla entera, y para que las pruebas con el cliente generado trabajen con sus propias tareas.

En este paso vas a:

- entender qué hace el **cliente que genera netman**, en `netman_gen_test.go`;
- probar cada ruta y sus errores, leídos como `*netman.Problem`;
- **aislar las pruebas con el cliente generado** con su propio repositorio, con `newmanReplace(t)`;
- dejar las cabeceras para un servidor de prueba con `httptest`.

## Por qué hace falta aislar las pruebas

`TasksRepository` es un singleton: hay uno solo para toda la app. Cuando una prueba crea o borra una tarea, la siguiente la ve. Con eso, el resultado de una prueba depende de cuáles corrieron antes, y basta cambiar el orden para que falle.

newman lo resuelve con `newmanReplace(t)`: mientras dura la prueba, un módulo se reemplaza por otro valor, y lo reciben todos los módulos que dependen de él. Las pruebas con el cliente generado usan un repositorio nuevo con las tres tareas de ejemplo y sus cambios quedan dentro de cada prueba. La guía de [pruebas](https://docs.keltam.com/netman/docs/guias/pruebas/) lo explica con más detalle.

**Archivos del proyecto`11-pruebas/`**

- **cmd/**

  - **server/**

    - config.go
    - main_test.gocambia
    - main.go
    - netman_gen_test.gogenerado
    - netman_gen.gogenerado
    - netman_scope_gen.gogenerado
    - newman_gen.gogenerado
    - openapi.jsongenerado
- **internal/**

  - **tasks/**

    - **api/**

      - doc.go
      - guard.go
      - middleware.go
      - newman_structs_gen.gogenerado
      - problems.go
      - tagman_gen.gogenerado
      - tasks_controller.go
      - tasks_dto.go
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

Respecto de `10-configuracion`: 0 nuevos, 1 cambia.generadolo escribe `go generate`: no se edita a mano.

En este paso solo cambia `cmd/server/main_test.go`. Ninguna ruta cambia, así que `go generate ./...` no tiene nada que escribir.

## Escribe las pruebas

1. **Mira el cliente que genera netman.**

   No lo escribes tú: está en `netman_gen_test.go`, junto a `cmd/server/main.go`, y se vuelve a generar cada vez que cambian las rutas.

   - `newNetmanClient()` arma el mismo router que sirve `netman.Run()`, con la configuración de `NetmanConfig` (los middlewares globales y el límite del cuerpo), salvo el logger: las pruebas no llenan la salida de logs.
   - `Header` va en cada petición del cliente: es el lugar para un `Authorization`.
   - Hay **un método por ruta**, con el nombre `ControllerMétodo`. Recibe el `In` de la ruta y devuelve su `Out`: `TasksControllerList(in api.ListTasksIn) ([]api.Task, error)`.
   - El método arma la petición como la mandaría un cliente HTTP: `Done` va en la query como `?done=true`, `Tags` como `?tag=…`, y `Limit` en la cabecera `X-Limit`. Los valores cero no se mandan.
   - La petición se sirve **en memoria**, sin abrir un puerto. Un status de error vuelve como un `*netman.Problem`.

   Como es un archivo `_test.go`, `httptest` no llega a tu binario.
2. **Escribe los ayudantes al principio de `cmd/server/main_test.go`.**

   Reemplaza el contenido de `cmd/server/main_test.go`. Empieza por tres funciones que usan todas las pruebas:

   **cmd/server/main_test.go**

   ```go
   package main

   import (
     "context"
     "errors"
     "net/http"
     "net/http/httptest"
     "strings"
     "testing"

     "github.com/keltam-labs/netman"

     "example.com/tareas/internal/tasks/api"
     "example.com/tareas/internal/tasks/data"
     "example.com/tareas/internal/tasks/data/datasource"
     "example.com/tareas/internal/tasks/domain"
   )

   // newEditor devuelve un cliente con el token de un editor: c.Header va en
   // cada petición del cliente.
   func newEditor() *netmanClient {
     c := newNetmanClient()
     c.Header.Set("Authorization", "Bearer ana-token")
     return c
   }

   // problem devuelve el *netman.Problem de err, o falla la prueba si err no
   // es uno con ese status.
   func problem(t *testing.T, err error, status int) *netman.Problem {
     t.Helper()
     var p *netman.Problem
     if !errors.As(err, &p) || p.Status != status {
       t.Fatalf("want a %d, got %v", status, err)
     }
     return p
   }

   // newRepository devuelve un repositorio solo de la prueba, que reemplaza al
   // de la app mientras dura: las rutas lo usan mediante la interfaz
   // del dominio. Los cambios quedan aislados de las demás pruebas.
   func newRepository(t *testing.T) *data.TaskRepository {
     source := datasource.NewTaskLocalDataSource()
     repo := data.NewTaskRepository(source)
     newmanReplace(t).TaskRepositoryAsTaskRepository(repo)
     return repo
   }
   ```

   - `newEditor()` devuelve un cliente con el token de un editor, para las rutas que escriben.
   - `problem(t, err, status)` comprueba que `err` es un `*netman.Problem` con ese status, con `errors.As`, y lo devuelve para mirar el resto: `Type`, `Detail` y `Errors`.
   - `newRepository(t)` construye una fuente con `datasource.NewTaskLocalDataSource()` y la conecta a `data.NewTaskRepository(source)`. `newmanReplace(t).TaskRepositoryAsTaskRepository(repo)` reemplaza el repositorio que reciben el controller y los casos de uso durante la prueba.
3. **Escribe una prueba por ruta.**

   **cmd/server/main_test.go**

   ```go
   func TestList(t *testing.T) {
     newRepository(t)
     c := newNetmanClient()

     pending, err := c.TasksControllerList(api.ListTasksIn{})
     if err != nil || len(pending) != 2 || pending[0].ID != 2 {
       t.Errorf("pending: %+v, %v", pending, err)
     }
     done, err := c.TasksControllerList(api.ListTasksIn{Done: true})
     if err != nil || len(done) != 1 || done[0].ID != 1 {
       t.Errorf("done: %+v, %v", done, err)
     }
     // Tags va en la query (?tag=netman&tag=go) y Limit en la cabecera X-Limit.
     got, err := c.TasksControllerList(api.ListTasksIn{Tags: []string{"netman", "go"}, Limit: 1})
     if err != nil || len(got) != 1 || got[0].ID != 2 {
       t.Errorf("tags and limit: %+v, %v", got, err)
     }

     _, err = c.TasksControllerList(api.ListTasksIn{Limit: 500})
     p := problem(t, err, http.StatusUnprocessableEntity)
     if e := p.Errors[0]; e.In != "header" || e.Name != "X-Limit" || e.Rule != "max" {
       t.Errorf("limit: %+v", e)
     }
   }

   func TestGet(t *testing.T) {
     newRepository(t)
     c := newNetmanClient()

     got, err := c.TasksControllerGet(api.GetTaskIn{ID: 3})
     if err != nil || got.Title != "Comprar café" {
       t.Errorf("got %+v, %v", got, err)
     }
     _, err = c.TasksControllerGet(api.GetTaskIn{ID: 42})
     if p := problem(t, err, http.StatusNotFound); p.Detail != "task 42 does not exist" {
       t.Errorf("detail %q", p.Detail)
     }
   }

   func TestCreate(t *testing.T) {
     repo := newRepository(t)
     c := newEditor()

     created, err := c.TasksControllerCreate(api.CreateTaskIn{Body: api.CreateTaskBody{Title: "Probar netman", Tags: []string{"go"}}})
     if err != nil || created.ID != 4 || created.Priority != "normal" {
       t.Fatalf("Create: %+v, %v", created, err)
     }
     if _, err := repo.Find(context.Background(), created.ID); err != nil {
       t.Error("the task is not in the repository of the test")
     }

     _, err = c.TasksControllerCreate(api.CreateTaskIn{Body: api.CreateTaskBody{Title: "Probar netman"}})
     problem(t, err, http.StatusConflict)

     _, err = c.TasksControllerCreate(api.CreateTaskIn{Body: api.CreateTaskBody{Priority: "urgent", Tags: []string{"casa", ""}}})
     p := problem(t, err, http.StatusUnprocessableEntity)
     var pointers []string
     for _, e := range p.Errors {
       pointers = append(pointers, e.Pointer)
     }
     if got := strings.Join(pointers, " "); got != "#/title #/priority #/tags/1" {
       t.Errorf("pointers: %s", got)
     }
   }

   func TestUpdateDelete(t *testing.T) {
     repo := newRepository(t)
     c := newEditor()

     _, err := c.TasksControllerDelete(api.DeleteTaskIn{ID: 3})
     if p := problem(t, err, http.StatusConflict); p.Type != "https://example.com/problems/task-not-done" {
       t.Errorf("type %q", p.Type)
     }

     done := true
     updated, err := c.TasksControllerUpdate(api.UpdateTaskIn{ID: 3, Body: api.UpdateTaskBody{Done: &done}})
     if err != nil || !updated.Done || updated.Title != "Comprar café" {
       t.Fatalf("Update: %+v, %v", updated, err)
     }
     if _, err := c.TasksControllerDelete(api.DeleteTaskIn{ID: 3}); err != nil {
       t.Fatalf("Delete: %v", err)
     }
     var missing *domain.TaskNotFoundError
     if _, err := repo.Find(context.Background(), 3); !errors.As(err, &missing) {
       t.Errorf("Find after Delete: want task not found, got %v", err)
     }
     _, err = c.TasksControllerDelete(api.DeleteTaskIn{ID: 3})
     problem(t, err, http.StatusNotFound)
   }

   func TestGuard(t *testing.T) {
     newRepository(t)
     in := api.CreateTaskIn{Body: api.CreateTaskBody{Title: "Sin permiso"}}

     c := newNetmanClient()
     _, err := c.TasksControllerCreate(in)
     problem(t, err, http.StatusUnauthorized)

     c.Header.Set("Authorization", "Bearer luis-token")
     _, err = c.TasksControllerCreate(in)
     problem(t, err, http.StatusForbidden)
   }

   // TestConfig revisa NetmanConfig: newNetmanClient usa la misma
   // configuración, así que ve el límite del cuerpo.
   func TestConfig(t *testing.T) {
     newRepository(t)
     big := api.CreateTaskBody{Title: strings.Repeat("x", 2<<10)}
     _, err := newEditor().TasksControllerCreate(api.CreateTaskIn{Body: big})
     problem(t, err, http.StatusRequestEntityTooLarge)
   }

   // TestHeaders ejecuta la app en memoria para comprobar las cabeceras de los middlewares, que el cliente no devuelve.
   func TestHeaders(t *testing.T) {
     cfg, err := netmanConfig()
     if err != nil {
       t.Fatal(err)
     }
     handler := netman.Handler(cfg, netmanHandler())
     resp := httptest.NewRecorder()
     handler.ServeHTTP(resp, httptest.NewRequest(http.MethodGet, "/tasks", nil))
     for name, want := range map[string]string{
       "X-Frame-Options":             "DENY",     // de NetmanConfig
       "Cache-Control":               "no-store", // del controller
       "Access-Control-Allow-Origin": "*",        // de la ruta
     } {
       if got := resp.Header().Get(name); got != want {
         t.Errorf("%s: %q, want %q", name, got, want)
       }
     }
   }
   ```

   - Cada prueba que usa el cliente generado empieza con `newRepository(t)`. Tiene sus propias tres tareas y, si crea una, recibe primero el id 4.
   - `TestList` pasa `Tags` y `Limit` en el `In`, y el cliente los manda en la query y en la cabecera. Un `Limit` de 500 es un 422, con el error en `In: "header"` y `Name: "X-Limit"`.
   - `TestCreate` guarda el repositorio que devuelve `newRepository` y mira dentro (`repo.Find`): la tarea creada está ahí. Del 422 compara los `Pointer` de los tres errores.
   - `TestUpdateDelete` lee el `Type` del problema propio del paso 6.
   - `TestGuard` cambia `c.Header` entre dos llamadas: sin token es un 401, y con el de un lector, un 403.
4. **Prueba las cabeceras con `httptest`.**

   El cliente devuelve el `Out` o el problema, no las cabeceras. Para ver las de los tres niveles de middlewares, `TestHeaders` llama al mismo handler con `httptest.NewRecorder()`:

   **cmd/server/main_test.go**

   ```go
   // TestHeaders ejecuta la app en memoria para comprobar las cabeceras de los middlewares, que el cliente no devuelve.
   func TestHeaders(t *testing.T) {
     cfg, err := netmanConfig()
     if err != nil {
       t.Fatal(err)
     }
     handler := netman.Handler(cfg, netmanHandler())
     resp := httptest.NewRecorder()
     handler.ServeHTTP(resp, httptest.NewRequest(http.MethodGet, "/tasks", nil))
     for name, want := range map[string]string{
       "X-Frame-Options":             "DENY",     // de NetmanConfig
       "Cache-Control":               "no-store", // del controller
       "Access-Control-Allow-Origin": "*",        // de la ruta
     } {
       if got := resp.Header().Get(name); got != want {
         t.Errorf("%s: %q, want %q", name, got, want)
       }
     }
   }
   ```

   `netman.Handler(cfg, netmanHandler())`, con `cfg` de `netmanConfig()`, es lo mismo que sirve `netman.Run()`. `TestHeaders` usa el repositorio de la app.

Los módulos los comparte todo el paquete: reemplázalos antes de usarlos, y no en pruebas con `t.Parallel()`.

## Corre las pruebas

**Terminal**

```
$ go test ./...
ok  	example.com/tareas/cmd/server	0.264s
```

Para comprobar que ninguna prueba depende de otra, córrelas varias veces y en otro orden:

**Terminal**

```
$ go test -count=3 -shuffle=on ./...
ok  	example.com/tareas/cmd/server	0.279s
```

Consulta la [prueba de arranque](https://docs.keltam.com/netman/docs/guias/pruebas/#el-arranque-main-en-un-proceso-hijo) para comprobar cómo responde la app ante una configuración inválida.

## Pruébalo

Estas son las peticiones que arman las pruebas, con las respuestas reales que reciben:

**Pruébalo**

Respuestas **reales**, grabadas de la app del paso `11-pruebas` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

GET`/tasks?tag=netman&tag=go`

c.TasksControllerList(tasks.ListTasksIn{Tags: []string{"netman", "go"}, Limit: 1}) arma esta petición: Tags en la query y Limit en la cabecera.

**X-Limit:**

1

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
  }
]
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks?tag=netman&tag=go' -H 'X-Limit: 1'
```

Petición

POST`/tasks`

El cliente devuelve este 422 como un *netman.Problem: la prueba lee sus Errors y compara los Pointer.

**Content-Type:**

application/json

**Authorization:**

Bearer ana-token

```
{
  "title": "",
  "priority": "urgent",
  "tags": [
    "casa",
    ""
  ]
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
    },
    {
      "in": "body",
      "pointer": "#/priority",
      "rule": "oneof",
      "params": [
        "low",
        "normal",
        "high"
      ],
      "detail": "must be one of: low, normal, high"
    },
    {
      "in": "body",
      "pointer": "#/tags/1",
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
  --data-raw '{"title":"","priority":"urgent","tags":["casa",""]}'
```

Petición

DELETE`/tasks/3`

El Type del problema llega al campo Type del *netman.Problem.

**Authorization:**

Bearer ana-token

Respuesta grabada

409 Conflict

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
  "type": "https://example.com/problems/task-not-done",
  "title": "Task not done",
  "status": 409,
  "detail": "task 3 is not done; complete it before deleting it"
}
```

**Equivalente con curl**

```
curl -i \
  -X DELETE \
  'http://localhost:8080/tasks/3' \
  -H 'Authorization: Bearer ana-token'
```

- **Lo que manda el cliente para List** es la petición de `TasksControllerList(api.ListTasksIn{Tags: []string{"netman", "go"}, Limit: 1})`: `?tag=netman&tag=go` en la query y `X-Limit: 1` en la cabecera.
- **Lo que TestCreate espera de una tarea inválida** es un 422. El cliente lo devuelve como un `*netman.Problem`, y sus `errors` son `p.Errors`, con los punteros `#/title`, `#/priority` y `#/tags/1`.
- **Lo que TestUpdateDelete espera al borrar una pendiente** es un 409: el `type` del cuerpo llega a `p.Type`.

Punto de control

- Las pruebas con el cliente generado empiezan con `newRepository(t)`.
- Los errores se leen con `errors.As` como `*netman.Problem`.
- Las pruebas pasan en cualquier orden y varias veces seguidas.

`go test -count=3 -shuffle=on ./...`

## Errores frecuentes

### Un nombre reservado

Los identificadores que empiezan con `netman`, además de `serve` y `newNetmanClient`, están reservados en el paquete de `main`, también en sus pruebas. Con `func netmanEditor()` en `cmd/server/main_test.go`:

```text
cmd/server/main_test.go:21:6: netman: netmanEditor is reserved for code generated by netman; rename it (NT005)
```

**Cómo se arregla:** cámbiale el nombre, por ejemplo `newEditor`. Más en [NT005](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt005).

`netman.Register` y `netman.App` tampoco son para tu código: son del código generado. Usarlos en el paquete de `main` o en sus pruebas es un error ([NT014](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt014)), porque `netman_gen.go` ya registra la app y un segundo registro hace `panic`.

### Pruebas que comparten estado

Sin `newmanReplace`, todas las pruebas usan el mismo repositorio singleton. Una prueba que crea una tarea cambia lo que ve la siguiente, y el resultado depende del orden. No hay diagnóstico para esto: `-shuffle=on` lo destapa. **Cómo se arregla:** usa `newRepository(t)` en las pruebas que necesitan su propio repositorio.

### Buscar las cabeceras en lo que devuelve el cliente

Un método del cliente devuelve el `Out` de la ruta o un `*netman.Problem`, y nada más. **Cómo se arregla:** para las cabeceras, sirve `netmanHandler()` con `httptest`, como en `TestHeaders`.

## Comprueba lo que aprendiste

Comprueba lo que aprendiste`c.TasksControllerDelete(api.DeleteTaskIn{ID: 3})` recibe un 409. ¿Qué devuelve?

- Un `struct{}` vacío y `nil`

- Un error de tipo `*netman.Problem`, con `Status` 409 y el `Type` del problema

- Un `*http.Response` con el cuerpo del problema

- Hace fallar la prueba él mismo

Un status de error vuelve como un `*netman.Problem` en el error. Con `errors.As` lo lees, y tienes `Status`, `Type`, `Title`, `Detail` y `Errors`.Comprueba lo que aprendiste¿Qué hace `newmanReplace(t).TaskRepositoryAsTaskRepository(repo)`?

- Cambia el repositorio de la app para siempre

- Hasta que termina la prueba, `repo` reemplaza al módulo, y lo reciben los casos de uso y el controller, que dependen de él

- Crea un repositorio falso vacío

- Solo funciona con interfaces

El reemplazo dura lo que dura la prueba: al terminar, newman lo quita. Mientras tanto, los módulos que dependen del reemplazado reciben `repo`.

## Resumen

- `netman_gen_test.go` tiene `newNetmanClient()`, con un método por ruta que recibe su `In` y devuelve su `Out`.
- El cliente arma la petición como un cliente HTTP, sin los valores cero, y la sirve en memoria con el router y la configuración que usa `netman.Run()`.
- Un status de error vuelve como un `*netman.Problem`; `c.Header` va en cada petición.
- `newmanReplace(t)` reemplaza un módulo mientras dura la prueba: las pruebas con el cliente generado usan su propio repositorio y pasan en cualquier orden.
- Las cabeceras se prueban con `httptest` y `netmanHandler()`.

[Siguiente · paso 12OpenAPIopenapi.json desde tus tipos, comentarios y reglas.](https://docs.keltam.com/netman/docs/tutorial/12-openapi/)
