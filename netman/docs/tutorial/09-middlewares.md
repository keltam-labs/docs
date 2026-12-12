# Middlewares

Agrega cabeceras a las respuestas con un middleware que es un módulo y otro que es una función, y aprende en qué orden corre cada pieza de una ruta.

Tu API ya protege las rutas que escriben con un guard. Ahora vas a hacer que todas sus respuestas digan que no se guardan en caché, y que las rutas que leen se puedan consultar desde cualquier sitio web. Eso es trabajo de un middleware.

En este paso vas a:

- escribir un middleware que es un **módulo de newman**, con un método `Wrap`;
- usar una **función** `func(http.Handler) http.Handler` como middleware;
- ponerlos en todas las rutas de un controller y en rutas sueltas con `//netman:use`;
- entender el **orden**: middlewares, guards, `In` y handler.

## Qué es un middleware

Un guard decide si una petición pasa o no. Un middleware **envuelve** la petición: corre código antes y después del handler, y puede cambiar la respuesta, por ejemplo agregándole cabeceras.

netman acepta dos formas, y las dos van en `//netman:use`, como los guards:

- **Un módulo con `Wrap(next http.Handler) http.Handler`** (`netman.Wrapper`): un struct con el sufijo `Middleware`. Como cualquier módulo de newman, puede depender de casos de uso.
- **Una función o variable de tipo `func(http.Handler) http.Handler`** (`netman.Middleware`). Así sirve cualquier middleware estándar de Go.

En este paso usas una de cada una:

| Middleware | Forma | Cabecera que pone | Dónde va |
| --- | --- | --- | --- |
| `NoStoreMiddleware` | módulo con `Wrap` | `Cache-Control: no-store` | todas las rutas de `TasksController` |
| `AllowAnyOrigin` | función | `Access-Control-Allow-Origin: *` | solo `List` y `Get` |

La guía [Guards y middlewares](https://docs.keltam.com/netman/docs/guias/guards-middlewares/) cuenta todo sobre los dos.

**Archivos del proyecto`09-middlewares/`**

- **cmd/**

  - **server/**

    - main_test.gocambia
    - main.go
    - netman_gen_test.gogenerado
    - netman_gen.gocambiagenerado
    - netman_scope_gen.gogenerado
    - newman_gen.gocambiagenerado
    - openapi.jsongenerado
- **internal/**

  - **tasks/**

    - **api/**

      - doc.go
      - guard.go
      - middleware.gonuevo
      - newman_structs_gen.gocambiagenerado
      - problems.go
      - tagman_gen.gogenerado
      - tasks_controller.gocambia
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
- newman.yamlcambia

Respecto de `08-guards`: 1 nuevo, 6 cambian.generadolo escribe `go generate`: no se edita a mano.

## Escribe los middlewares

1. **Activa la regla de los middlewares en `newman.yaml`.**

   Añade `*Middleware` con `lifetime: singleton` para los paquetes `internal/*/api`.

   **Cambios respecto de 08-guards+3−0**

   **newman.yaml**

   ```yaml
       packages: "example.com/tareas/internal/*/api"
       lifetime: auto
     - structs: "*Middleware"
       packages: "example.com/tareas/internal/*/api"
       lifetime: singleton
   ```

   Con esta regla, newman registra como módulo cada struct cuyo nombre termina en `Middleware`. Sin ella, netman no sabe qué es `NoStoreMiddleware` y lo rechaza (lo verás en [Errores frecuentes](https://docs.keltam.com/netman/docs/tutorial/09-middlewares/#errores-frecuentes)).
2. **Crea `internal/tasks/api/middleware.go` con los dos middlewares.**

   **internal/tasks/api/middleware.go**

   ```go
   package api

   import "net/http"

   // NoStoreMiddleware les dice a los clientes que no guarden en caché las
   // respuestas. Es un módulo de newman con Wrap (netman.Wrapper): netman lo
   // construye una sola vez, al armar el router, así que tiene que ser
   // singleton.
   type NoStoreMiddleware struct{}

   // Wrap envuelve el handler de la ruta.
   func (m *NoStoreMiddleware) Wrap(next http.Handler) http.Handler {
     return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
       w.Header().Set("Cache-Control", "no-store")
       next.ServeHTTP(w, r)
     })
   }

   // AllowAnyOrigin deja que cualquier sitio lea la respuesta desde el
   // navegador (CORS). Es un middleware que es una función
   // (netman.Middleware): así sirve cualquier middleware estándar de Go.
   func AllowAnyOrigin(next http.Handler) http.Handler {
     return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
       w.Header().Set("Access-Control-Allow-Origin", "*")
       next.ServeHTTP(w, r)
     })
   }
   ```

   - `NoStoreMiddleware` es un struct vacío: no tiene dependencias, así que newman lo crea una sola vez (singleton).
   - `Wrap` recibe `next`, lo que viene después (otro middleware, o la ruta), y devuelve el handler que lo envuelve. Ese handler pone la cabecera y llama a `next.ServeHTTP`. La cabecera va **antes** de llamar a `next`, porque las cabeceras se envían cuando el handler empieza a escribir la respuesta.
   - `AllowAnyOrigin` es una función con la misma forma que `Wrap`, pero sin receptor: es un `netman.Middleware`. No hace falta ninguna regla de `newman.yaml` para usarla, porque no es un módulo.
   - Está **exportada**: el código generado vive en el paquete de `main` y tiene que poder nombrarla.
3. **Úsalos en `internal/tasks/api/tasks_controller.go`.**

   **Cambios respecto de 08-guards+4−0**

   **internal/tasks/api/tasks_controller.go**

   ```go
   )

   // TasksController atiende las rutas de las tareas.
   //
   //netman:use NoStoreMiddleware
   type TasksController struct {
     tasks  domain.TaskRepository
     create *usecase.CreateTaskUseCase
   // ordenadas por id.
   //
   //netman:get /tasks
   //netman:use AllowAnyOrigin
   func (c *TasksController) List(ctx context.Context, in ListTasksIn) ([]Task, error) {
     out := []Task{}
     for _, task := range c.tasks.List(ctx) {
   // Get devuelve una tarea.
   //
   //netman:get /tasks/{id}
   //netman:use AllowAnyOrigin
   func (c *TasksController) Get(ctx context.Context, in GetTaskIn) (Task, error) {
     task, err := c.tasks.Find(ctx, in.ID)
     return toOut(task), problem(err)
   ```

   - `//netman:use NoStoreMiddleware` va en el comentario del **tipo**`TasksController`: vale para todas sus rutas.
   - `//netman:use AllowAnyOrigin` va en el comentario de `List` y de `Get`: vale solo para esas dos. Las rutas que escriben no lo llevan.
   - El nombre es uno del paquete del controller, como aquí, o `pkg.Nombre` para uno de otro paquete.

## En qué orden corre cada pieza

Una ruta de netman pasa siempre por sus piezas en el mismo orden:

```text
GET /tasks
└─ NoStoreMiddleware      middleware del controller (por fuera)
   └─ AllowAnyOrigin      middleware de la ruta (por dentro)
      └─ guards           en el scope de la petición
         └─ In            se lee y se valida
            └─ List       el handler
```

Hay dos reglas:

- **Los middlewares del controller van por fuera de los de la ruta.** `GET /tasks` pasa primero por `NoStoreMiddleware`, después por `AllowAnyOrigin` y después por el handler.
- **Un middleware envuelve la petición entera, antes de los guards.** Si el guard responde un 401, la respuesta también pasa por los middlewares, y lleva `Cache-Control: no-store`.

Un módulo middleware debe ser singleton (NT303). Si falla su creación, `netman.Run()` sale con 1 y registra `netman: building the router`.

Usa un **guard** para decidir si la petición sigue: corre dentro del scope de la petición, antes de leer `In`, y devuelve `nil` o el error con el que responder. Usa un **middleware** para lo que rodea a la petición, como las cabeceras de la respuesta. Un middleware lee lo de cada petición del `*http.Request`, dentro del handler que devuelve `Wrap`, no de sus campos.

## Genera y prueba

Genera el código y corre las pruebas (con `netman dev` en marcha, la generación es automática):

**Terminal**

```
$ go generate ./...
$ go test ./...
netman: written newman_gen.go
netman: written ./internal/tasks/api/newman_structs_gen.go
netman: written netman_gen.go
ok  	example.com/tareas/cmd/server	0.353s
```

Qué cambia en los archivos generados:

- `internal/tasks/api/newman_structs_gen.go` tiene un constructor nuevo, `NewNoStoreMiddleware()`.
- `newman_gen.go` registra el módulo `NoStoreMiddleware` como singleton.
- `netman_gen.go` construye el middleware y envuelve cada ruta, como viste arriba.
- `openapi.json` y `netman_gen_test.go` no cambian: los middlewares no cambian lo que la API recibe ni lo que responde.

### Una prueba para las cabeceras

El cliente de pruebas devuelve el `Out` de la ruta o el problema, pero no las cabeceras. Para verlas, sirve el router en memoria, como lo sirve `netman.Run()`. Agrega `TestMiddlewares` a `cmd/server/main_test.go`:

**Cambios respecto de 08-guards+27−0**

**cmd/server/main_test.go**

```go
  "errors"
  "net/http"
  "net/http/httptest"
  "strings"
  "testing"


  }
}


// TestMiddlewares ejecuta el router en memoria para comprobar las cabeceras que ponen los middlewares.
func TestMiddlewares(t *testing.T) {
  handler := netman.Handler(netman.Config{}, netmanHandler())
  for _, path := range []string{"/tasks", "/tasks/1"} {
    resp := httptest.NewRecorder()
    handler.ServeHTTP(resp, httptest.NewRequest(http.MethodGet, path, nil))
    if got := resp.Header().Get("Cache-Control"); got != "no-store" {
      t.Errorf("%s: Cache-Control %q", path, got)
    }
    if got := resp.Header().Get("Access-Control-Allow-Origin"); got != "*" {
      t.Errorf("%s: Access-Control-Allow-Origin %q", path, got)
    }
  }
  // El middleware del controller envuelve también a los guards, y el de
  // las rutas que leen no está en POST.
  req := httptest.NewRequest(http.MethodPost, "/tasks", strings.NewReader(`{"title":"x"}`))
  req.Header.Set("Content-Type", "application/json")
  resp := httptest.NewRecorder()
  handler.ServeHTTP(resp, req)
  if resp.Code != http.StatusUnauthorized || resp.Header().Get("Cache-Control") != "no-store" ||
    resp.Header().Get("Access-Control-Allow-Origin") != "" {
    t.Errorf("POST without a token: %d %v", resp.Code, resp.Header())
  }
}
```

- `netman.Handler(netman.Config{}, netmanHandler())` envuelve el router con lo que agrega netman a cada petición (request ID, log, recover, límite del cuerpo), igual que en producción.
- La última parte comprueba las dos reglas del orden: el 401 del guard lleva `Cache-Control`, y `POST` no lleva la cabecera de `AllowAnyOrigin`.

## Pruébalo

Estas son las respuestas reales de la app de este paso. Mira las cabeceras de cada una:

**Pruébalo**

Respuestas **reales**, grabadas de la app del paso `09-middlewares` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

GET`/tasks`

Pasa por NoStoreMiddleware, del controller, y por AllowAnyOrigin, de la ruta: la respuesta trae las dos cabeceras.

Respuesta grabada

200 OK

**access-control-allow-origin:**

*

**cache-control:**

no-store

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

GET`/tasks/1`

Respuesta grabada

200 OK

**access-control-allow-origin:**

*

**cache-control:**

no-store

**content-type:**

application/json

```
{
  "id": 1,
  "title": "Instalar netman",
  "done": true,
  "priority": "high",
  "tags": [
    "netman"
  ]
}
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks/1'
```

Petición

POST`/tasks`

Un middleware envuelve la petición entera, antes de los guards: el 401 también lleva Cache-Control.

**Content-Type:**

application/json

```
{
  "title": "Agregar middlewares"
}
```

Respuesta grabada

401 Unauthorized

**cache-control:**

no-store

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Unauthorized",
  "status": 401,
  "detail": "send a valid token in the Authorization header"
}
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/tasks' \
  -H 'Content-Type: application/json' \
  --data-raw '{"title":"Agregar middlewares"}'
```

Petición

POST`/tasks`

POST no usa AllowAnyOrigin: solo trae la cabecera del middleware del controller.

**Content-Type:**

application/json

**Authorization:**

Bearer ana-token

```
{
  "title": "Agregar middlewares"
}
```

Respuesta grabada

201 Created

**cache-control:**

no-store

**content-type:**

application/json

```
{
  "id": 4,
  "title": "Agregar middlewares",
  "done": false,
  "priority": "normal"
}
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/tasks' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer ana-token' \
  --data-raw '{"title":"Agregar middlewares"}'
```

Petición

GET`/projects`

Los middlewares de un controller solo envuelven sus rutas.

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
curl -i 'http://localhost:8080/projects'
```

- **Listar las tareas** y **Obtener una tarea** traen las dos cabeceras: `cache-control: no-store`, del controller, y `access-control-allow-origin: *`, de la ruta.
- **Crear sin token** es un 401 del guard, y aun así trae `cache-control`: el middleware corre antes que el guard y envuelve también su respuesta.
- **Crear con token** solo trae `cache-control`: `POST /tasks` no usa `AllowAnyOrigin`.
- **Una ruta que no existe** no trae ninguna de las dos: los middlewares de un controller solo envuelven sus rutas, no el 404 del router.

Punto de control

- `newman.yaml` tiene activa la regla `*Middleware`.
- `curl -i localhost:8080/tasks` trae `Cache-Control: no-store` y `Access-Control-Allow-Origin: *`.
- Un `POST /tasks` sin token es un 401 con `Cache-Control: no-store`.
- `TestMiddlewares` pasa.

`go test ./...`

## Errores frecuentes

### Un middleware que depende de la petición

Un módulo middleware se construye una sola vez, con el router. Si le pones un campo que es de cada petición, como `r *http.Request`, newman lo haría uno por petición, y netman lo rechaza:

```text
internal/tasks/api/tasks_controller.go:14:1: netman: middleware NoStoreMiddleware is scoped, but netman builds it once, with the router (NT303)
  a middleware is a singleton: read what each request brings from the *http.Request in the handler that Wrap returns, not from fields
  with lifetime auto, it is scoped when it depends on a scoped module or on a value of the request (context.Context or *http.Request); newman -inspect shows why
```

**Cómo se arregla:** quita el campo y lee la petición del `r` que recibe el handler que devuelve `Wrap`. Más en [NT303](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt303).

### Una función middleware sin exportar

El código generado está en el paquete de `main` y no puede nombrar una función sin exportar de `api`. Con `allowAnyOrigin`, sale una línea por cada ruta que la usa (`List` y `Get`):

```text
internal/tasks/api/tasks_controller.go:26:1: netman: the generated code cannot name allowAnyOrigin, which is not exported (NT205)
internal/tasks/api/tasks_controller.go:44:1: netman: the generated code cannot name allowAnyOrigin, which is not exported (NT205)
```

**Cómo se arregla:** expórtala (`AllowAnyOrigin`). Más en [NT205](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt205).

### Olvidar la regla de `newman.yaml`

Sin la regla `*Middleware`, `NoStoreMiddleware` no es un módulo de newman, y netman no sabe usarlo:

```text
internal/tasks/api/tasks_controller.go:14:1: netman: NoStoreMiddleware is not a module of newman (NT302)
  add a rule to newman.yaml, such as: structs: "*Guard", lifetime: auto (or "*Middleware")
```

**Cómo se arregla:** agrega la regla, como en el primer subpaso. Más en [NT302](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt302).

## Comprueba lo que aprendiste

Comprueba lo que aprendiste`TasksController` lleva `//netman:use NoStoreMiddleware` y `List` lleva `//netman:use AllowAnyOrigin`. ¿En qué orden pasa `GET /tasks`?

- `AllowAnyOrigin`, `NoStoreMiddleware`, guards, handler

- `NoStoreMiddleware`, `AllowAnyOrigin`, guards, handler

- guards, `NoStoreMiddleware`, `AllowAnyOrigin`, handler

- Depende del orden en que se declaran en el archivo

El middleware del controller va **por fuera** del de la ruta, y los dos van antes de los guards. Por eso un 401 del guard también lleva las cabeceras de los middlewares.Comprueba lo que aprendiste¿Por qué netman rechaza un `NoStoreMiddleware` con un campo `r *http.Request`?

- Porque un middleware no puede tener campos

- Porque netman lo construye una sola vez, al armar el router, y un módulo que depende de la petición sería uno por petición

- Porque `*http.Request` no es un módulo de newman

- Porque los middlewares solo pueden ser funciones

Un módulo middleware tiene que ser **singleton** (NT303). Puede tener campos que sean singletons, como un caso de uso. Los datos de cada petición se leen del `r` que recibe el handler que devuelve `Wrap`.

## Resumen

- Un middleware es un módulo con `Wrap(next http.Handler) http.Handler` o una función `func(http.Handler) http.Handler`; cualquier middleware estándar de Go sirve.
- `//netman:use` en el tipo del controller vale para todas sus rutas; en un método, solo para esa ruta.
- Orden: middlewares del controller, middlewares de la ruta, guards, `In` (binding y validación) y handler.
- Un módulo middleware se construye una vez, con el router: tiene que ser singleton (NT303).
- Para ver cabeceras en una prueba, sirve `netmanHandler()` con `httptest`.

[Siguiente · paso 10Configuración: NetmanConfig y prefijos//netman:prefix, NetmanConfig y middlewares globales.](https://docs.keltam.com/netman/docs/tutorial/10-configuracion/)
