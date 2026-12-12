# Configuración: NetmanConfig y prefijos

Quita la repetición de /tasks con un prefijo de controller y configura el servidor desde el entorno con NetmanConfig: límite del cuerpo y middlewares globales.

Hasta ahora el servidor usa los valores por defecto de netman, y cada ruta repite `/tasks`. En este paso ordenas las dos cosas: las rutas del controller cuelgan de un prefijo, y la app configura su servidor con lo que lee del entorno.

En este paso vas a:

- quitar la repetición de `/tasks` con `//netman:prefix`;
- declarar `NetmanConfig` para configurar el servidor, con un módulo que lee el entorno;
- limitar el tamaño del cuerpo y ver el **413**;
- agregar un **middleware global**, que envuelve todas las rutas.

## Dos lugares para configurar

netman separa lo que describe las rutas de lo que configura el servidor:

- **Lo que vale para todas las rutas de un controller** va en directivas sobre su tipo: `//netman:use`, que ya usaste, y `//netman:prefix`. Están todas en [Directivas](https://docs.keltam.com/netman/docs/directivas/).
- **Lo que configura el servidor** (dirección, límite del cuerpo, timeouts, logger, middlewares globales) va en un `netman.Config` que devuelve `NetmanConfig`, una función del paquete de `main`. Sin ella, el servidor usa los valores por defecto. Más en [Servidor y NetmanConfig](https://docs.keltam.com/netman/docs/guias/configuracion/).

**Archivos del proyecto`10-configuracion/`**

- **cmd/**

  - **server/**

    - config.gonuevo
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
      - middleware.go
      - newman_structs_gen.gogenerado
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
- newman.yaml

Respecto de `09-middlewares`: 1 nuevo, 4 cambian.generadolo escribe `go generate`: no se edita a mano.

## Escribe la configuración

1. **Pon un prefijo a `TasksController` en `internal/tasks/api/tasks_controller.go`.**

   **Cambios respecto de 09-middlewares+6−5**

   **internal/tasks/api/tasks_controller.go**

   ```go
   //
   //netman:prefix /tasks
   //netman:use NoStoreMiddleware
   //
   //netman:get /tasks
   //netman:get /
   //netman:use AllowAnyOrigin
   //
   //netman:get /tasks/{id}
   //netman:get /{id}
   //netman:use AllowAnyOrigin
   //
   //netman:post /tasks
   //netman:post /
   //netman:status 201
   //
   //netman:patch /tasks/{id}
   //netman:patch /{id}
   //netman:use AuthGuard
   //
   //netman:delete /tasks/{id}
   //netman:delete /{id}
   //netman:status 204
   ```

   - `//netman:prefix /tasks` va en el comentario del **tipo**, junto a su `//netman:use`. Se antepone a la ruta de cada handler del controller.
   - `//netman:get /` es ahora `GET /tasks`, y `//netman:get /{id}` es `GET /tasks/{id}`. Lo mismo para `POST`, `PATCH` y `DELETE`.
   - La API no cambia: las rutas completas son las mismas, y `openapi.json` queda igual.
   - El prefijo empieza con `/` y no termina con `/`. Puede tener wildcards, como `/orgs/{org}`, que los `In` de sus rutas leen con `path:"org"`.
2. **Crea `cmd/server/config.go` en el paquete de `main`, junto a `cmd/server/main.go`.**

   **cmd/server/config.go**

   ```go
   package main

   import (
     "fmt"
     "net/http"
     "os"
     "strconv"

     "github.com/keltam-labs/netman"
   )

   // Settings es la configuración de la app, del entorno.
   type Settings struct {
     MaxBodyBytes int64 // TAREAS_MAX_BODY_BYTES; 1 KiB si no está
   }

   // NewSettingsSingleton lee la configuración. El sufijo Singleton la hace un
   // módulo de newman que se crea una sola vez; si devuelve un error, la app no
   // arranca.
   func NewSettingsSingleton() (*Settings, error) {
     s := &Settings{MaxBodyBytes: 1 << 10}
     if v := os.Getenv("TAREAS_MAX_BODY_BYTES"); v != "" {
       n, err := strconv.ParseInt(v, 10, 64)
       if err != nil {
         return nil, fmt.Errorf("TAREAS_MAX_BODY_BYTES: %w", err)
       }
       s.MaxBodyBytes = n
     }
     return s, nil
   }

   // NetmanConfig configura el servidor. Sus parámetros son módulos de newman,
   // singletons, y netman.Run() la llama una vez, antes de la primera petición. Lo que
   // no pone queda con el valor por defecto de netman.Config: el puerto sale de
   // $PORT, o es :8080.
   func NetmanConfig(s *Settings) netman.Config {
     return netman.Config{
       MaxBodyBytes: s.MaxBodyBytes,
       Middlewares:  []netman.Middleware{securityHeaders},
     }
   }

   // securityHeaders va en todas las rutas, por fuera de los middlewares de
   // cada controller y de cada ruta.
   func securityHeaders(next http.Handler) http.Handler {
     return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
       w.Header().Set("X-Content-Type-Options", "nosniff")
       w.Header().Set("X-Frame-Options", "DENY")
       next.ServeHTTP(w, r)
     })
   }
   ```

   - `Settings` guarda lo que la app lee del entorno. Aquí solo es el límite del cuerpo, `TAREAS_MAX_BODY_BYTES`, con 1 KiB si no está.
   - `NewSettingsSingleton` es un constructor de newman: el sufijo `Singleton` lo hace un módulo que se crea una sola vez, sin ninguna regla en `newman.yaml`. Si devuelve un error, la app no arranca.
   - `NetmanConfig` recibe sus parámetros como un constructor: son **módulos de newman**, y tienen que ser **singletons**, porque el servidor se configura una sola vez. Devuelve `netman.Config`, o `(netman.Config, error)` si puede fallar.
   - Lo que no pones queda con su valor por defecto: `Addr` sale de `$PORT`, o es `:8080`; los timeouts y el apagado ordenado de 10 s siguen igual. El cuerpo, que por defecto admite 1 MiB, aquí admite lo que diga `Settings`.
   - `Middlewares` son los **middlewares globales**: envuelven todas las rutas. `securityHeaders` es una función `netman.Middleware`, como `AllowAnyOrigin`. Un módulo con `Wrap` también entra aquí, como su método: `m.Wrap`.
3. **Prueba la configuración en `cmd/server/main_test.go`.**

   **Cambios respecto de 09-middlewares+24−0**

   **cmd/server/main_test.go**

   ```go
   }

   // TestConfig revisa NetmanConfig: newNetmanClient usa la misma
   // configuración, así que ve el límite del cuerpo y el middleware global.
   func TestConfig(t *testing.T) {
     c := newNetmanClient()
     c.Header.Set("Authorization", "Bearer ana-token")
     big := api.CreateTaskBody{Title: strings.Repeat("x", 2<<10)}
     _, err := c.TasksControllerCreate(api.CreateTaskIn{Body: big})
     var p *netman.Problem
     if !errors.As(err, &p) || p.Status != http.StatusRequestEntityTooLarge {
       t.Errorf("a body over 1 KiB: want a 413, got %v", err)
     }

     cfg, err := netmanConfig()
     if err != nil {
       t.Fatal(err)
     }
     handler := netman.Handler(cfg, netmanHandler())
     resp := httptest.NewRecorder()
     handler.ServeHTTP(resp, httptest.NewRequest(http.MethodGet, "/tasks", nil))
     if got := resp.Header().Get("X-Frame-Options"); got != "DENY" {
       t.Errorf("X-Frame-Options %q", got)
     }
   }
   ```

   - `newNetmanClient()` usa la misma configuración que el servidor, salvo el logger: ve el límite del cuerpo, y un título de 2 KiB es un 413.
   - `netmanConfig()` es una función generada que llama a tu `NetmanConfig` con sus módulos. Con ella, la prueba sirve la app con `httptest` tal como la sirve `netman.Run()`, y comprueba la cabecera del middleware global.

## Dónde va el middleware global

Los middlewares de `NetmanConfig` van **por fuera** de los de cada controller y cada ruta, dentro del log y del recover de netman:

```text
request ID, log, recover y límite del cuerpo (netman)
└─ securityHeaders           NetmanConfig.Middlewares
   └─ router                 elige la ruta, o responde 404
      └─ NoStoreMiddleware   del controller
         └─ AllowAnyOrigin   de la ruta
            └─ guards → In → handler
```

Como envuelven el router entero, también envuelven sus 404. Los middlewares de un controller, en cambio, solo envuelven sus rutas.

## Genera y prueba

**Terminal**

```
$ go generate ./...
$ go test ./...
netman: written newman_gen.go
netman: written netman_gen.go
ok  	example.com/tareas/cmd/server	0.359s
```

Al arrancar, netman aplica tu `NetmanConfig` con los módulos singleton que recibe. El prefijo del controller conserva las mismas rutas completas.

Si el entorno trae un valor que no es un número, `NewSettingsSingleton` devuelve un error y la app no arranca:

**Terminal**

```
$ TAREAS_MAX_BODY_BYTES=mucho go run ./cmd/server
2026/12/07 01:00:14 ERROR netman: configuring the server err="newman: main.NewSettingsSingleton: TAREAS_MAX_BODY_BYTES: strconv.ParseInt: parsing \"mucho\": invalid syntax"
exit status 1
```

`netman.Run()` no arranca el servidor, cierra los singletons y sale con 1, con el motivo en el log: `netman: configuring the server` y el error. Consulta cómo [probar el arranque](https://docs.keltam.com/netman/docs/guias/pruebas/#el-arranque-main-en-un-proceso-hijo).

`netman dev` abre el socket él mismo (con `-addr`, o `:$PORT`, o `:8080`) y se lo pasa a la app: con `netman dev`, el `Addr` de `NetmanConfig` no se usa.

## Pruébalo

**Pruébalo**

Respuestas **reales**, grabadas de la app del paso `10-configuracion` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

GET`/tasks`

Con //netman:prefix /tasks, //netman:get / es GET /tasks: las rutas no cambian. El middleware de NetmanConfig agrega sus cabeceras a todas.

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

GET`/tasks/2`

//netman:get /{id} bajo el prefijo es GET /tasks/{id}.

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
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks/2'
```

Petición

POST`/tasks`

MaxBodyBytes, de Settings, limita el cuerpo: netman responde 413 antes de validar.

**Content-Type:**

application/json

**Authorization:**

Bearer ana-token

```
{
  "title": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

Respuesta grabada

413 Request Entity Too Large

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
  "title": "Request Entity Too Large",
  "status": 413,
  "detail": "the body is larger than 1024 bytes"
}
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/tasks' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer ana-token' \
  --data-raw '{"title":"xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"}'
```

Petición

POST`/tasks`

**Content-Type:**

application/json

**Authorization:**

Bearer ana-token

```
{
  "title": "Configurar el servidor",
  "tags": [
    "netman"
  ]
}
```

Respuesta grabada

201 Created

**cache-control:**

no-store

**content-type:**

application/json

**x-content-type-options:**

nosniff

**x-frame-options:**

DENY

```
{
  "id": 4,
  "title": "Configurar el servidor",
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
  -H 'Authorization: Bearer ana-token' \
  --data-raw '{"title":"Configurar el servidor","tags":["netman"]}'
```

Petición

GET`/projects`

Los middlewares de NetmanConfig envuelven el router entero, también sus 404.

Respuesta grabada

404 Not Found

**content-type:**

text/plain; charset=utf-8

**x-content-type-options:**

nosniff

**x-frame-options:**

DENY

```
404 page not found
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/projects'
```

- **Listar las tareas** y **Obtener una tarea** responden igual que antes: con el prefijo, las rutas son las mismas. Ahora traen además `x-content-type-options: nosniff` y `x-frame-options: DENY`, del middleware global.
- **Un cuerpo de más de 1 KiB** es un 413, `the body is larger than 1024 bytes`: netman corta la lectura del cuerpo antes de validarlo.
- **Una ruta que no existe** es el 404 del router, y trae las cabeceras del middleware global, pero no `cache-control`: el middleware del controller no envuelve el 404.

Punto de control

- Las rutas de `TasksController` son relativas a `//netman:prefix /tasks`.
- `curl -i localhost:8080/tasks` trae `X-Frame-Options: DENY`.
- Un cuerpo de más de 1 KiB es un 413.
- `TAREAS_MAX_BODY_BYTES=mucho` no deja arrancar la app.

`go test ./...`

## Errores frecuentes

### Un prefijo mal escrito

El prefijo empieza con `/` y no termina con `/`. Con `//netman:prefix tasks`:

```text
internal/tasks/api/tasks_controller.go:14:1: netman: //netman:prefix takes one path that starts with / and does not end with /, as in //netman:prefix /users (NT101)
```

**Cómo se arregla:** `//netman:prefix /tasks`. Más en [NT101](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt101).

### Perder un wildcard al hacer relativas las rutas

Si `Get` queda en `//netman:get /` en lugar de `//netman:get /{id}`, su ruta es `GET /tasks`, sin `{id}`, y su campo `path:"id"` no tiene de dónde salir:

```text
internal/tasks/api/tasks_dto.go:22:2: netman: field ID has path:"id", and route GET /tasks has no {id} (NT202)
```

**Cómo se arregla:** cada `{nombre}` de la ruta completa tiene su campo `path:"nombre"`, y al revés. Más en [NT202](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt202).

### `NetmanConfig` con otra forma

`NetmanConfig` devuelve un `netman.Config`, no un puntero. Devolviendo `*netman.Config`:

```text
cmd/server/config.go:36:6: netman: NetmanConfig returns (*netman.Config); declare func NetmanConfig(modules...) netman.Config, or (netman.Config, error), whose parameters are singletons of newman (NT007)
```

**Cómo se arregla:** devuelve `netman.Config` o `(netman.Config, error)`. Más en [NT007](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt007).

## Comprueba lo que aprendiste

Comprueba lo que aprendiste`TasksController` tiene `//netman:prefix /tasks`. ¿Qué ruta es `//netman:get /{id}`?

- `GET /{id}`

- `GET /tasks/{id}`

- `GET /tasks//{id}`

- Un error: con prefijo, las rutas no empiezan con `/`

El prefijo se antepone a la ruta de cada handler: `/tasks` + `/{id}` es `GET /tasks/{id}`, y `//netman:get /` es `GET /tasks`.Comprueba lo que aprendisteUna petición a `GET /projects`, que no es ninguna ruta, ¿qué middlewares atraviesa?

- Ninguno: el 404 lo responde el router

- Solo los de `NetmanConfig.Middlewares`, que envuelven el router entero

- Los de `NetmanConfig` y los del controller

- Todos los de la app

Los middlewares globales van **por fuera** del router, así que envuelven también sus 404. Los de un controller y los de una ruta solo envuelven esas rutas.

## Resumen

- `//netman:prefix` va sobre el tipo del controller y se antepone a cada una de sus rutas; `-inspect` da cada ruta completa.
- `NetmanConfig`, en el paquete de `main`, devuelve el `netman.Config` del servidor. Sus parámetros son módulos de newman singletons.
- Lo que no pones queda con su valor por defecto: `Addr` de `$PORT` o `:8080`, 1 MiB de cuerpo, timeouts y apagado ordenado.
- `Middlewares` envuelve todas las rutas, por fuera de los middlewares de cada controller y de cada ruta, y también los 404 del router.
- `newNetmanClient()` usa la misma configuración, salvo el logger.

[Siguiente · paso 11Pruebas con netmanClientEl cliente generado, *netman.Problem y newmanReplace.](https://docs.keltam.com/netman/docs/tutorial/11-pruebas/)
