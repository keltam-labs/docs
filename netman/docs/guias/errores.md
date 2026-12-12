# Errores y validación

Errores RFC 9457, *netman.Problem, WithCause y el log, el 422 de la validación, el JSON estricto, los panics y WriteError.

Con esta guía vas a responder errores que el cliente entiende y a esconder los que no debe ver. Verás los constructores de netman, cómo escribir un problema propio, a dónde va la causa de un error, y todos los errores que netman responde por su cuenta: parámetros, cuerpo JSON, validación y panics.

## La regla

Un handler devuelve `(Out, error)`. Con el error, netman decide qué ve el cliente:

| El handler devuelve | El cliente recibe | El log |
| --- | --- | --- |
| un `*netman.Problem` con `Status` de 400 a 599 | ese problema, con su status | `INFO` para un 4xx, `ERROR` para un 5xx |
| un `*netman.Problem` sin `Status` o con otro | un **500 sin detalles** | `ERROR`, con el error |
| cualquier otro error | un **500 sin detalles** | `ERROR`, con el error |

netman encuentra el `*netman.Problem` con `errors.As`, así que también vale uno envuelto en otro error.

Todos los errores salen como un problema de [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457), con `Content-Type: application/problem+json`:

```json
{"type":"about:blank","title":"Not Found","status":404,"detail":"user 7 does not exist"}
```

| Miembro | Qué es |
| --- | --- |
| `type` | un URI que identifica la clase de problema; `about:blank` cuando el status lo dice todo |
| `title` | el resumen de la clase de problema; por defecto, el texto del status |
| `status` | el status HTTP |
| `detail` | qué pasó en esta petición; no va si está vacío |
| `errors` | en un 400 o un 422, las partes de la petición que no valen; no va si no hay |

## Los constructores

Cada uno recibe un formato y sus argumentos, como `fmt.Sprintf`, que dan el `detail`:

| Constructor | Status | Cuándo |
| --- | --- | --- |
| `netman.BadRequest(...)` | 400 | la petición está mal formada |
| `netman.Unauthorized(...)` | 401 | no trae credenciales válidas |
| `netman.Forbidden(...)` | 403 | las credenciales no permiten la petición |
| `netman.NotFound(...)` | 404 | lo que la petición nombra no existe |
| `netman.Conflict(...)` | 409 | choca con el estado actual, como un duplicado |
| `netman.Unprocessable(...)` | 422 | está bien formada pero no vale, más allá de lo que revisan los tags `validate` |
| `netman.TooManyRequests(...)` | 429 | el cliente mandó demasiadas peticiones |

```go
return Task{}, netman.NotFound("task %d does not exist", in.ID)
```

**Pruébalo**

Respuestas **reales**, grabadas de la app del paso `06-errores` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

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

## Un `*netman.Problem` propio

Para otro status, o para que el cliente distinga un error de otros con el mismo status, escribe el `*netman.Problem` entero:

| Campo | Qué es | Si está vacío |
| --- | --- | --- |
| `Status` | el status, de 400 a 599 | la respuesta es un 500 |
| `Type` | un URI que identifica la clase de problema | `about:blank` |
| `Title` | el resumen de la clase de problema | el texto del status, como `Not Found` |
| `Detail` | qué pasó en esta petición, para el cliente | no va en la respuesta |
| `Errors` | las partes de la petición que no valen | no va en la respuesta |
| `Cause` | el error detrás del problema: va al log, nunca al cliente | — |

En el tutorial, solo se borra una tarea completada. Si no lo está, la respuesta es un 409 con su propio `Type` y `Title`:

El controller puede devolver este problema desde el mapper de errores de `internal/tasks/api/problems.go`:

**internal/tasks/api/problems.go**

```go
package api


import (
  "fmt"
  "net/http"


  "github.com/keltam-labs/netman"
)


func taskNotDone(id int64) *netman.Problem {
  return &netman.Problem{
    Status: http.StatusConflict,
    Type:   "https://example.com/problems/task-not-done",
    Title:  "Task not done",
    Detail: fmt.Sprintf("task %d is not done; complete it before deleting it", id),
  }
}
```

**El problema propio**

Respuestas **reales**, grabadas de la app del paso `06-errores` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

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

Un `*netman.Problem` sin `Status`, o con uno fuera de 400–599, no llega al cliente: es un 500 sin detalles, y el log dice qué status tenía.

## La causa: `WithCause`

`WithCause(err)` devuelve una copia del problema con una causa. La causa **no llega al cliente**: queda en la línea de log de la petición, en el atributo `err`. Así el cliente recibe un mensaje claro y tú conservas el error de verdad.

En `internal/tasks/api/problems.go`, el mapper puede devolver `netman.Conflict("a task titled %q already exists", title).WithCause(err)`. Conserva el error de dominio en el log y envía al cliente el problema HTTP.

El cliente recibe el 409 sin la causa:

```json
{"type":"about:blank","title":"Conflict","status":409,"detail":"a task titled \"Comprar café\" already exists"}
```

y el log tiene la causa entera. Real:

```plaintext
2026/12/06 10:44:35 INFO request method=POST path=/tasks status=409 duration=402.333µs bytes=113 id=ac28e7a161986c117a8c37aad8e2b005 err="409 Conflict: a task titled \"Comprar café\" already exists: task 3 has title \"Comprar café\": title taken"
```

`*netman.Problem` tiene `Unwrap`, que devuelve la causa: `errors.Is` y `errors.As` la encuentran a través del problema.

## Cualquier otro error: 500 sin detalles

Un error que no es un `*netman.Problem` (un `fmt.Errorf`, el error de una base de datos) es un **500 sin detalles**: el cliente no ve el mensaje, que puede tener datos internos. Real, con un `Get` que devuelve `errors.New("disk is on fire")`:

```plaintext
HTTP/1.1 500 Internal Server Error
Content-Type: application/problem+json
X-Content-Type-Options: nosniff
X-Request-Id: 261d7fbf9e23a3bafd1f95b75740b14e


{"type":"about:blank","title":"Internal Server Error","status":500}
```

```plaintext
2026/12/06 10:52:13 ERROR request method=GET path=/tasks/2 status=500 duration=303.75µs bytes=68 id=261d7fbf9e23a3bafd1f95b75740b14e err="disk is on fire"
```

El `id` del log es el `X-Request-Id` de la respuesta: con él encuentras la línea de un error que te reporta un cliente.

### Los errores en el log

| La respuesta | Nivel de la línea | El atributo `err` |
| --- | --- | --- |
| 2xx | `INFO` | no va (salvo un error al escribir la respuesta) |
| 4xx sin causa | `INFO` | no va |
| 4xx con causa | `INFO` | el error, hasta **1 KiB**: puede citar lo que mandó el cliente |
| un 5xx de netman (un error, un problema 5xx, un panic) | `ERROR` | el error entero |

Si la respuesta no se puede escribir (el cliente se fue, por ejemplo), el log lo anota sin cambiar el nivel de la línea.

Lo habitual es traducir los errores que el cliente debe ver con `errors.Is` o `errors.As`, y devolver tal cual los demás, que serán un 500. Los datos internos van en la causa, con `WithCause`, nunca en `Detail`.

## Validación: el 422

Los tags `validate` de `In` los convierte tagman en un método `Validate()`, que netman llama antes del handler. Si la petición no pasa, la respuesta es un **422** con un error por campo, y el handler no corre. tagman revisa todos los campos a la vez, así que el cliente ve todos los errores juntos.

```json
{"type":"about:blank","title":"Unprocessable Entity","status":422,
 "detail":"the request has invalid values",
 "errors":[{"in":"path","name":"id","rule":"min","params":["1"],"detail":"must be at least 1"},
           {"in":"body","pointer":"#/items/2/sku","rule":"required","detail":"is required"}]}
```

Cada error de `errors` dice dónde está y qué regla falló:

| Miembro | Qué es |
| --- | --- |
| `in` | `body`, `path`, `query`, `header` o `cookie` |
| `name` | el nombre del parámetro, fuera del cuerpo |
| `pointer` | en el cuerpo, un JSON Pointer al valor: `#/tags/1` |
| `rule` | la regla de tagman que falló, como `min` |
| `params` | los parámetros de la regla, como `["1"]` |
| `detail` | qué está mal en el valor |

**El 422**

Respuestas **reales**, grabadas de la app del paso `05-validacion` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

POST`/tasks`

tagman revisa todos los campos: el 422 trae un error por cada uno, con su JSON Pointer, la regla y sus parámetros.

**Content-Type:**

application/json

```
{
  "title": "",
  "priority": "urgent"
}
```

Respuesta grabada

422 Unprocessable Entity

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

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
  --data-raw '{"title":"","priority":"urgent"}'
```

Petición

POST`/tasks`

Con dive, las reglas que siguen valen para cada elemento: el pointer dice cuál falló.

**Content-Type:**

application/json

```
{
  "title": "Ordenar la casa",
  "tags": [
    "casa",
    ""
  ]
}
```

Respuesta grabada

422 Unprocessable Entity

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "the request has invalid values",
  "errors": [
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
  --data-raw '{"title":"Ordenar la casa","tags":["casa",""]}'
```

Petición

GET`/tasks/0`

"0" sí se puede leer como int64 (no es un 400), pero no pasa min=1: es un 422 del parámetro del path.

Respuesta grabada

422 Unprocessable Entity

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "the request has invalid values",
  "errors": [
    {
      "in": "path",
      "name": "id",
      "rule": "min",
      "params": [
        "1"
      ],
      "detail": "must be at least 1"
    }
  ]
}
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks/0'
```

Petición

GET`/tasks`

Las cabeceras también se validan: el error dice que está en el header X-Limit.

**X-Limit:**

500

Respuesta grabada

422 Unprocessable Entity

**content-type:**

application/problem+json

**x-content-type-options:**

nosniff

```
{
  "type": "about:blank",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "the request has invalid values",
  "errors": [
    {
      "in": "header",
      "name": "X-Limit",
      "rule": "max",
      "params": [
        "50"
      ],
      "detail": "must be at most 50"
    }
  ]
}
```

**Equivalente con curl**

```
curl -i 'http://localhost:8080/tasks' -H 'X-Limit: 500'
```

Las reglas y sus tags están en [La petición: In](https://docs.keltam.com/netman/docs/guias/peticion/). Para una regla que no cabe en un tag (por ejemplo, una que consulta la base de datos), devuelve `netman.Unprocessable(...)` desde el handler o el service.

## Lo que netman responde solo

Antes de llamar al handler, netman lee la petición. Si no puede, responde él:

Un parámetro que no se puede leer en su tipo es un **400** con su nombre. El handler no corre.

```json
{"type":"about:blank","title":"Bad Request","status":400,"detail":"the request has a malformed path parameter","errors":[{"in":"path","name":"id","detail":"must be an integer"}]}
```

Un 400 es que no se puede leer; un 422, que se lee pero no vale. `GET /tasks/abc` es un 400 y `GET /tasks/0`, con `min=1`, un 422.

El cuerpo es **JSON estricto**:

| Status | Cuándo | `detail` |
| --- | --- | --- |
| 415 | el `Content-Type` no es JSON (`application/json` o `+json`) | `the body must be JSON, with Content-Type application/json` |
| 400 | el cuerpo está vacío | `the body is empty; it must be JSON` |
| 400 | el JSON está cortado | `the body ends before its JSON value does` |
| 400 | no es JSON válido | `the body is not valid JSON at byte N` |
| 400 | un valor tiene el tipo equivocado | `the body has a value of the wrong type`, con el campo |
| 400 | trae un campo que `Body` no tiene | `the body has a field that the request does not take`, con el campo |
| 400 | trae más de un valor JSON | `the body must hold one JSON value` |
| 400 | no se pudo leer (la conexión se cortó, venció un timeout) | `the body could not be read`, con el error en el log |
| 400 | un tipo con `UnmarshalJSON` o `UnmarshalText` no lo puede leer | `the body has a value that cannot be read` |
| 413 | es mayor que `MaxBodyBytes` | `the body is larger than N bytes` |

Sin la cabecera `Content-Type`, el cuerpo se lee como JSON.

En los 400 de un campo, `pointer` es el que permite `encoding/json`: sin el índice de un array ni la clave de un map (`#/items/sku`, no `#/items/2/sku`), y para un campo desconocido, solo su nombre.

El límite del cuerpo es de 1 MiB por defecto; se cambia en [NetmanConfig](https://docs.keltam.com/netman/docs/guias/configuracion/).

Una ruta que no existe es el **404** del router de `net/http`, y un método que la ruta no tiene, su **405** con la cabecera `Allow`. Son texto plano, no problemas:

```plaintext
404 page not found
```

**JSON estricto**

Respuestas **reales**, grabadas de la app del paso `04-cuerpo` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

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

## Panics

Un panic en un handler, un guard, un service o un middleware no tumba el servidor:

- Si la respuesta todavía no empezó, el cliente recibe un **500 sin detalles**, y el log, el panic con su stack, como `ERROR`.
- Si la respuesta ya había empezado (se escribió el status o parte del cuerpo), ya no puede ser un 500: el panic queda en el log, como `ERROR` con el status que se mandó, y **la conexión se corta**, para que el cliente no tome por completa una respuesta a medias.

También es un 500 sin detalles si `Out` no se puede codificar como JSON, con el error en el log.

## `WriteError` en un middleware

Un handler o un guard devuelven el error y netman lo escribe. Un middleware no devuelve nada: escribe la respuesta él mismo. Para que use el mismo formato que el resto de la API, llama a `netman.WriteError(w, r, err)`, la misma función que usa el código generado:

```go
func ShortQueries(next http.Handler) http.Handler {
  return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    if len(r.URL.RawQuery) > 2048 {
      netman.WriteError(w, r, netman.BadRequest("the query is longer than 2048 bytes"))
      return
    }
    next.ServeHTTP(w, r)
  })
}
```

`WriteError` sigue la regla de esta página: un `*netman.Problem` con su status, cualquier otro error como un 500 sin detalles, y la causa o el error en la línea de log de la petición.

Comprueba lo que aprendisteUn service devuelve `fmt.Errorf("user %d not found", id)` y el handler lo devuelve tal cual. ¿Qué recibe el cliente?

- Un 404 con `user 7 not found` en `detail`

- Un 500 con `user 7 not found` en `detail`

- Un 500 sin detalles; el mensaje queda en el log

- Un 400, porque el error menciona al usuario

Solo un `*netman.Problem` llega al cliente. Cualquier otro error es un **500 sin detalles**, con el error en el log como `ERROR`. Para un 404, devuelve `netman.NotFound(...)`.

## Ver también

- Tutorial: [paso 6, Errores con RFC 9457](https://docs.keltam.com/netman/docs/tutorial/06-errores/), [paso 5, Validación](https://docs.keltam.com/netman/docs/tutorial/05-validacion/) y [paso 4, Cuerpo JSON y status](https://docs.keltam.com/netman/docs/tutorial/04-cuerpo/).
- [La petición: In](https://docs.keltam.com/netman/docs/guias/peticion/): parámetros, `Body` y tags `validate`.
- [Servidor y NetmanConfig](https://docs.keltam.com/netman/docs/guias/configuracion/): el límite del cuerpo, el request ID y los logs.
- [Pruebas](https://docs.keltam.com/netman/docs/guias/pruebas/): los errores llegan a las pruebas como `*netman.Problem`.
- [Runtime](https://docs.keltam.com/netman/docs/referencia/runtime/): el paquete `netman`.
