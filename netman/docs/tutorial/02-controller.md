# Tu primer controller

Escribe un TasksController con su primera ruta, GET /tasks, y guarda las tareas en memoria.

Al terminar este paso, tu app responde `GET /tasks` con una lista de tareas que sale de tu propio controller.

**En este paso vas a:**

- crear la feature `tasks`;
- escribir un controller con su primera ruta;
- guardar las tareas en memoria, en un controller singleton;
- probar la ruta con el cliente generado.

## Qué es un controller

En netman, un **controller** es un struct cuyo nombre termina en `Controller`. La regla `*Controller` de `newman.yaml` lo registra como **módulo** de newman: newman le escribe un constructor y decide cuántas instancias crear. Cada campo del struct es una dependencia que newman le inyecta, salvo los que marcas con `newman:"-"`.

Una **ruta** es un método del controller con una directiva en su comentario, como `//netman:get /tasks`. No hay un archivo de rutas ni un `@Module`: el struct es el módulo y la ruta se declara junto a su handler. Más en [Módulos](https://docs.keltam.com/netman/docs/guias/modulos/) y [Directivas](https://docs.keltam.com/netman/docs/directivas/).

## Escribe el controller

**Archivos del proyecto`02-controller/`**

- **cmd/**

  - **mcp/**

    - main.gose quita
    - mcp.gose quita
    - netman_gen.gose quitagenerado
    - netman_mcp_gen.gose quitagenerado
    - netman_scope_gen.gose quitagenerado
    - newman_gen.gose quitagenerado
  - **server/**

    - main_test.gocambia
    - main.go
    - mcp_gen.gose quitagenerado
    - mcp.jsonse quitagenerado
    - netman_gen_test.gocambiagenerado
    - netman_gen.gocambiagenerado
    - netman_scope_gen.gogenerado
    - newman_gen.gocambiagenerado
    - openapi.jsoncambiagenerado
- **internal/**

  - **hello/**

    - **api/**

      - doc.gose quita
      - hello_controller.gose quita
      - hello_dto.gose quita
      - hello_mapper.gose quita
      - newman_structs_gen.gose quitagenerado
      - problems.gose quita
      - tagman_gen.gose quitagenerado
    - **data/**

      - **datasource/**

        - doc.gose quita
        - greeting_local_mapper.gose quita
        - greeting_local_row.gose quita
        - greeting_local.gose quita
        - newman_structs_gen.gose quitagenerado
      - doc.gose quita
      - greeting_repository.gose quita
      - newman_structs_gen.gose quitagenerado
    - **domain/**

      - doc.gose quita
      - errors.gose quita
      - greeting_repository.gose quita
      - greeting.gose quita
    - **usecase/**

      - doc.gose quita
      - greet.gose quita
      - newman_structs_gen.gose quitagenerado
  - **tasks/**

    - **api/**

      - doc.gonuevo
      - newman_structs_gen.gonuevogenerado
      - tasks_controller.gonuevo
      - tasks_dto.gonuevo
    - **data/**

      - **datasource/**

        - doc.gonuevo
      - doc.gonuevo
    - **domain/**

      - doc.gonuevo
    - **usecase/**

      - doc.gonuevo
- AGENTS.md
- go.modcambia
- go.sumgenerado
- newman.yamlcambia

Respecto de `01-instalacion`: 8 nuevos, 7 cambian, 30 se quitan.generadolo escribe `go generate`: no se edita a mano.

1. **Crea la feature y su controller.** Desde la raíz de la app, ejecuta:

   **Terminal**

   ```
   $ go tool netman new feature tasks
   $ go tool netman new controller tasks Tasks
   netman: created internal/tasks/api/doc.go
   netman: created internal/tasks/data/datasource/doc.go
   netman: created internal/tasks/data/doc.go
   netman: created internal/tasks/domain/doc.go
   netman: created internal/tasks/usecase/doc.go
   netman: created internal/tasks/api/problems.go
   netman: created internal/tasks/api/tasks_controller.go
   netman: created internal/tasks/api/tasks_dto.go
   netman: created internal/tasks/api/tasks_mapper.go
   netman: created internal/tasks/domain/errors.go
   netman: generated the code (5 files changed)
   ```

   Conserva los cinco `doc.go` de la feature y traduce sus comentarios. El controller devuelve DTOs directamente. Retira del esqueleto `internal/tasks/api/tasks_mapper.go`, `internal/tasks/api/problems.go` e `internal/tasks/domain/errors.go`.
2. **Completa el DTO y el controller.** Escribe los campos de `Task` en `internal/tasks/api/tasks_dto.go` y la ruta en el controller.

   **internal/tasks/api/tasks_dto.go**

   ```go
   package api

   // Task es una tarea de la lista.
   type Task struct {
     ID       int64    `json:"id"`
     Title    string   `json:"title"`
     Done     bool     `json:"done"`
     Priority string   `json:"priority"`
     Tags     []string `json:"tags,omitempty"`
   }
   ```

   **internal/tasks/api/tasks_controller.go**

   ```go
   package api

   import (
     "context"
     "maps"
     "slices"
     "sync"
   )

   // TasksController atiende las rutas de las tareas. Por ahora las guarda él
   // mismo, en memoria: newman lo crea una sola vez (es singleton), así que
   // todas las peticiones ven el mismo mapa, y el mutex lo protege.
   type TasksController struct {
     mu    sync.Mutex     `newman:"-"`
     tasks map[int64]Task `newman:"-"`
   }

   // Init corre una vez, después de que newman crea el controller: deja unas
   // tareas de ejemplo.
   func (c *TasksController) Init() {
     c.tasks = map[int64]Task{}
     for i, t := range []Task{
       {Title: "Instalar netman", Done: true, Priority: "high", Tags: []string{"netman"}},
       {Title: "Escribir el primer controller", Priority: "normal", Tags: []string{"netman", "go"}},
       {Title: "Comprar café", Priority: "low", Tags: []string{"casa"}},
     } {
       t.ID = int64(i + 1)
       c.tasks[t.ID] = t
     }
   }

   // List devuelve todas las tareas, ordenadas por id.
   //
   //netman:get /tasks
   func (c *TasksController) List(ctx context.Context, in struct{}) ([]Task, error) {
     c.mu.Lock()
     defer c.mu.Unlock()
     out := []Task{}
     for _, id := range slices.Sorted(maps.Keys(c.tasks)) {
       out = append(out, c.tasks[id])
     }
     return out, nil
   }
   ```

   Recórrelo por partes:

   - **`Task`** es el recurso de la API. Sus tags `json` dan los nombres de los campos en la respuesta; con `omitempty`, una tarea sin etiquetas no lleva `tags`.
   - **`TasksController`** es un módulo por su sufijo. No tiene dependencias todavía: sus dos campos llevan `newman:"-"`, que le dice a newman que no son dependencias y que no los toque.
   - **Es singleton.** Con `lifetime: auto` y sin nada que dependa de la petición, newman crea un solo `TasksController` para toda la app. Por eso el mapa `tasks` vive entre peticiones, y por eso lo protege un mutex: varias peticiones pueden llegar a la vez.
   - **`Init`** corre una vez, después de que newman crea el controller. Aquí deja las tres tareas de ejemplo, con los ids 1, 2 y 3.
   - **`//netman:get /tasks`** es la ruta: el verbo y un patrón de `net/http`. Va en el comentario del método, en su propia línea, sin nada detrás.
   - **`List`** es el handler. Todo handler es un método exportado con receptor puntero y la firma `(ctx context.Context, in In) (Out, error)`.
   - **`in struct{}`**: `In` es lo que la ruta lee de la petición. Esta no lee nada, así que es `struct{}`.
   - **`[]Task`** es `Out`, la respuesta, que netman escribe como JSON con status 200.
   - **`out := []Task{}`** y no `var out []Task`: un slice `nil` se escribe como `null` en JSON, y una lista vacía debe ser `[]`.
3. **Reescribe `main_test.go`.** La prueba de `hello` deja paso a una de las tareas:

   **Cambios respecto de 01-instalacion+7−29**

   **cmd/server/main_test.go**

   ```go
   package main

   import (
     "errors"
     "net/http"
     "testing"
   import "testing"

     "github.com/keltam-labs/netman"

     "example.com/tareas/internal/hello/api"
   )

   // TestGreet calls the route in memory with netmanClient, from
   // TestList llama a la ruta en memoria con netmanClient, de
   // netman_gen_test.go.
   func TestGreet(t *testing.T) {
     client := newNetmanClient()
     for _, c := range []struct {
       shout bool
       want  string
     }{
       {false, "Hello, Ada!"},
       {true, "HELLO, ADA!"},
     } {
       got, err := client.HelloControllerGreet(api.GreetIn{Name: "Ada", Shout: c.shout})
       if err != nil || got.Message != c.want {
         t.Errorf("shout=%t: got %+v, %v, want %q", c.shout, got, err, c.want)
       }
   func TestList(t *testing.T) {
     c := newNetmanClient()
     got, err := c.TasksControllerList(struct{}{})
     if err != nil || len(got) != 3 || got[0].Title != "Instalar netman" {
       t.Fatalf("got %+v, %v", got, err)
     }

     _, err := client.HelloControllerGreet(api.GreetIn{Name: "nobody"})
     var p *netman.Problem
     if !errors.As(err, &p) || p.Status != http.StatusNotFound || p.Detail != "nobody is not here" {
       t.Errorf("want a 404, got %v", err)
     }
   }
   ```

   El cliente generado tiene un método por ruta, con el nombre del controller y el del método: `TasksControllerList`. Recibe el `In` de la ruta (aquí, `struct{}{}`) y devuelve su `Out`, un `[]Task`.
4. **Retira el saludo de ejemplo y su MCP.** Borra `internal/hello` y `cmd/mcp`. Al retirar el comando también se retira su directiva `go:generate`. Borra también los dos archivos del montaje anterior de la API, `cmd/server/mcp_gen.go` y `cmd/server/mcp.json`. Deja en `newman.yaml` solo la regla `*Controller`. Las otras tres reglas cubrían las capas del saludo.

   **Terminal**

   ```
   $ rm -r internal/hello cmd/mcp
   $ rm -f cmd/server/mcp_gen.go cmd/server/mcp.json
   ```

   **Cambios respecto de 01-instalacion+0−9**

   **newman.yaml**

   ```yaml
   # yaml-language-server: $schema=https://raw.githubusercontent.com/keltam-labs/newman/main/newman.schema.json
   version: 1
   rules:
     - structs: "*Controller"
       packages: "example.com/tareas/internal/*/api"
       lifetime: auto
     - structs: "*UseCase"
       packages: "example.com/tareas/internal/*/usecase"
       lifetime: auto
     - structs: "*Repository"
       packages: "example.com/tareas/internal/*/data"
       lifetime: auto
     - structs: "*DataSource"
       packages: "example.com/tareas/internal/*/data/datasource"
       lifetime: singleton
   ```

## Genera y prueba

La ruta no existe hasta que generas. Desde la raíz del proyecto:

**Terminal**

```
$ go generate ./...
netman: written newman_gen.go
netman: written ./internal/tasks/api/newman_structs_gen.go
netman: written netman_gen.go
netman: written openapi.json
netman: written netman_gen_test.go
```

Si tienes `netman dev` corriendo, no hace falta: genera y reinicia solo al ver el cambio.

Después de generar, `GET /tasks` llama a `List`. El controller singleton conserva sus tareas entre peticiones.

Ordena `go.mod` y corre las pruebas:

**Terminal**

```
$ go mod tidy
$ go test ./...
ok  	example.com/tareas/cmd/server	0.314s
```

`go mod tidy` pasa tagman a `// indirect`: ya no hay tags `validate` en tu código, así que solo lo usa netman. Vuelve a ser directo en el [paso 5](https://docs.keltam.com/netman/docs/tutorial/05-validacion/), cuando agregues validación.

## Pruébalo

**Pruébalo**

Respuestas **reales**, grabadas de la app del paso `02-controller` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

GET`/tasks`

TasksController.List responde las tres tareas de ejemplo que deja Init.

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

Solo hay GET /tasks: el router de net/http responde 405 y dice qué métodos acepta.

Respuesta grabada

405 Method Not Allowed

**allow:**

GET, HEAD

**content-type:**

text/plain; charset=utf-8

**x-content-type-options:**

nosniff

```
Method Not Allowed
```

**Equivalente con curl**

```
curl -i -X POST 'http://localhost:8080/tasks'
```

Petición

GET`/hello/world`

Borramos el paquete hello que escribió netman init.

Respuesta grabada

404 Not Found

**content-type:**

text/plain; charset=utf-8

**x-content-type-options:**

nosniff

```
404 page not found
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/hello/world'
```

- **Listar las tareas**: las tres que dejó `Init`, ordenadas por id.
- **Un método que la ruta no tiene**: solo hay `GET /tasks`, así que un `POST /tasks` es un 405. Lo responde el router de `net/http`, con la cabecera `Allow: GET, HEAD`: un patrón `GET` también atiende `HEAD`.
- **La ruta de hello ya no está**: borraste el paquete, y con él su ruta. `GET /hello/world` es el 404 en texto plano del router.

Punto de control

- Retiraste `internal/hello/` y `cmd/mcp/` y tienes `internal/tasks/api/tasks_controller.go`.
- `go generate ./...` termina sin errores.
- `curl localhost:8080/tasks` responde las tres tareas de ejemplo.

`go test ./...`

## Errores frecuentes

### Un campo sin `newman:"-"`

Cada campo de un módulo es una dependencia, salvo los que llevan `newman:"-"`. Si olvidas el tag en `mu`, newman busca quién le dé un `sync.Mutex`, y no lo encuentra:

```txt
internal/tasks/api/tasks_controller.go:14:2: newman: no provider for sync.Mutex, required by parameter mu of api.NewTasksController (NM401)
  declare a constructor New<Name>Singleton, New<Name>Factory or New<Name>Scoped that returns sync.Mutex, or make it a module with a rule of newman.yaml
```

Ponle `newman:"-"` a los campos que el controller maneja él mismo. Las dependencias de verdad (un caso de uso, un repositorio) las verás en el [paso 7](https://docs.keltam.com/netman/docs/tutorial/07-servicios/).

### Un handler con otra firma

netman acepta una sola forma de handler. Con `List(ctx context.Context) ([]Task, error)`, sin `In`:

```txt
internal/tasks/api/tasks_controller.go:35:27: netman: handler List must take (ctx context.Context, in In) (NT104)
  a handler is func (c *Controller) Name(ctx context.Context, in In) (Out, error), with In a struct, struct{} if it reads nothing
```

Aunque la ruta no lea nada, recibe un `In`: `in struct{}`. Ver [NT104](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt104).

### La ruta nueva da 404

Si agregas o cambias una ruta y no generas, `netman_gen.go` no la tiene, y el router responde 404. Corre `go generate ./...`, o deja que lo haga `netman dev`.

## Comprueba lo que aprendiste

Comprueba lo que aprendiste¿Por qué `TasksController` protege el mapa con un mutex?

- Porque newman crea un controller nuevo por petición

- Porque es singleton: todas las peticiones, que pueden llegar a la vez, usan el mismo mapa

- Porque netman lo exige en todo controller

- Porque `Init` corre en otra goroutine

Con `lifetime: auto` y sin dependencias de la petición, el controller es **singleton**. Las peticiones se atienden en paralelo y comparten el mismo mapa, así que el acceso va con `sync.Mutex`.Comprueba lo que aprendiste¿Qué le dice `newman:"-"` a newman?

- Que el campo es opcional

- Que el campo no es una dependencia: newman no lo inyecta

- Que el campo no se escribe en el JSON

- Que el campo se crea uno por petición

Cada campo de un módulo es una dependencia que newman inyecta en su constructor. `newman:"-"` lo deja fuera: el controller lo maneja él mismo, como el mapa y el mutex.

## Resumen

- Un controller es un struct con sufijo `Controller`; la regla de `newman.yaml` lo hace un módulo de newman.
- Sus campos son dependencias, salvo los marcados con `newman:"-"`. `Init` corre una vez al crearlo.
- Sin dependencias de la petición es **singleton**: su estado vive entre peticiones.
- Una ruta es un método con `//netman:get` (o `post`, `put`, `patch`, `delete`) en su comentario y la firma `(ctx, In) (Out, error)`.
- Después de agregar una ruta, `go generate ./...`.

[Siguiente · paso 3Parámetros de la peticiónpath, query, header y cookie en el struct In.](https://docs.keltam.com/netman/docs/tutorial/03-parametros/)
