# La petición: In

Cómo netman lee path, query, header, cookie y Body en el struct In: orígenes, tipos de parámetros, UnmarshalText y JSON estricto.

En esta guía aprendes a describir lo que recibe un handler: de dónde sale cada campo del struct `In`, qué tipos sabe leer netman, cómo se lee el cuerpo JSON y qué responde cuando la petición no se puede leer o no es válida.

## El struct In

Todo handler recibe un `In`: un struct con un campo por dato de la petición (`struct{}` si no lee nada). netman genera el código que llena cada campo antes de llamar al handler. **Cada campo lleva de dónde viene:**

| Origen | Tag o nombre | Ejemplo | Notas |
| --- | --- | --- | --- |
| path | `path:"id"` | `` ID int64 `path:"id"`  `` | el `{id}` de la ruta |
| query | `query:"limit"` | `` Tags []string `query:"tag"`  `` | admite slices: `?tag=a&tag=b` |
| header | `header:"X-Id"` | `` Limit int `header:"X-Limit"`  `` | admite slices |
| cookie | `cookie:"session"` | `` Session string `cookie:"session"`  `` |  |
| cuerpo | el campo `Body` | `Body CreateTaskBody` | siempre es el JSON del cuerpo; no va en `GET` ni `DELETE` |

### Una petición, campo por campo

Pasa el mouse (o Tab) por cada parte de la petición para ver a qué campo de `In` llega. Esta es la que manda la prueba del [paso 11](https://docs.keltam.com/netman/docs/tutorial/11-pruebas/) con `TasksControllerList(tasks.ListTasksIn{Tags: ..., Limit: 1})`:

Petición HTTP

```
GET /tasks?tag=netman&tag=go HTTP/1.1
Host: localhost:8080
X-Limit: 1
```

struct In

```
type ListTasksIn struct {
Done  bool     `query:"done"`
Tags  []string `query:"tag"`
Limit int      `header:"X-Limit" validate:"min=0,max=50"`
}
```

**Pasa el mouse o navega con Tab por las partes resaltadas para ver de dónde sale cada campo.**

Un slice en la query: cada `?tag=` agrega un elemento a `Tags`, en orden.La cabecera `X-Limit` llega a `Limit` como `int`. Con `validate:"min=0,max=50"`, `X-Limit: 500` es un 422.No vino: `Done` queda en `false`. Un `bool` de la query no distingue «no vino» de `false`.

Y esta, del [paso 8](https://docs.keltam.com/netman/docs/tutorial/08-guards/), junta un parámetro del path con el cuerpo:

Petición HTTP

```
PATCH /tasks/4 HTTP/1.1
Host: localhost:8080
Authorization: Bearer ana-token
Content-Type: application/json

{"done":true}
```

struct In y su Body

```
type UpdateTaskIn struct {
ID   int64 `path:"id" validate:"min=1"`
Body UpdateTaskBody
}

type UpdateTaskBody struct {
Title    *string `json:"title" validate:"min=1,max=100"`
Done     *bool   `json:"done"`
Priority *string `json:"priority" validate:"oneof=low normal high"`
}
```

**Pasa el mouse o navega con Tab por las partes resaltadas para ver de dónde sale cada campo.**

El segmento `{id}` de `//netman:patch /tasks/{id}` llega a `ID` por `path:"id"`.El campo `Body` es el JSON del cuerpo. El `Content-Type` tiene que ser JSON; sin la cabecera, el cuerpo también se lee como JSON.`"done"` llega a `Done` por su tag `json`. `Title` y `Priority` no vinieron: quedan en `nil` y sus reglas no se aplican.`Authorization` no está en `In`: la lee el guard `AuthGuard`, que corre antes de leer `In`.

## Reglas de los campos

- **Un origen por campo.** Un campo sin origen, con varios, con un tag vacío o embebido es NT201. Real, con `Search string` sin tag:

```plaintext
tasks/tasks.go:52:2: netman: field Search has no source; tag it with path, query, header or cookie, or name it Body for the JSON of the body (NT201)
```

- **`Body` no lleva tag**: el nombre ya dice que es el cuerpo. Con un tag de origen también es NT201.
- **Los campos se exportan**, porque los llena el código generado desde el paquete de `main` (NT205).
- **Cada `{nombre}` de la ruta tiene su campo `path:"nombre"`, y al revés** (NT202). Real, con `ID int64 query:"id"` en una ruta `/tasks/{id}`:

```plaintext
tasks/tasks.go:93:27: netman: route GET /tasks/{id} has {id}, and no field of tasks.GetTaskIn has path:"id" (NT202)
```

- **`Body` no va en `GET` ni `DELETE`** (NT204). Real:

```plaintext
tasks/tasks.go:172:2: netman: DELETE requests have no body; read the field from path, query or header (NT204)
```

## Tipos de parámetros

Un parámetro (path, query, header o cookie) es:

| Tipo | Ejemplo | Cómo se lee |
| --- | --- | --- |
| `string` | `Name string` | tal cual |
| `bool` | `Done bool` | `true` o `false` (también `1`, `0`, `t`, `f`, como `strconv.ParseBool`) |
| un entero | `ID int64`, `Page uint` | `int`, `int8`… `int64`, `uint`… `uint64` |
| un float | `Price float64` | `float32` o `float64` |
| un tipo con esos tipos de base | `type Priority string` | como su tipo de base |
| un tipo con `UnmarshalText([]byte) error` | `Since time.Time` | con su `UnmarshalText` ([abajo](https://docs.keltam.com/netman/docs/guias/peticion/#unmarshaltext-y-marshaltext)) |
| en query y header, un slice de ellos | `Tags []string` | un elemento por valor: `?tag=a&tag=b` |

Lo demás (punteros, maps, structs, un slice en el path o en una cookie) es NT203. Real, con un `*int` en la query y un `[]int64` en el path:

```plaintext
demo/demo.go:55:2: netman: netman cannot read field Limit, of type *int, from the query (NT203)
  a parameter is a string, bool, integer, float or a type with UnmarshalText([]byte) error; in query and header, also a slice of them
demo/demo.go:56:2: netman: netman cannot read field IDs, of type []int64, from the path (NT203)
  a parameter is a string, bool, integer, float or a type with UnmarshalText([]byte) error; in query and header, also a slice of them
```

netman no lee punteros como parámetros, así que un parámetro ausente queda en su valor cero: un `bool` ausente es `false`, un `int` ausente es `0`. En el tutorial, `GET /tasks` sin `?done` lista las pendientes, no todas: el handler no puede distinguir «no vino» de `false`.

### Un valor que no se puede leer: 400

Si un parámetro no se puede leer con su tipo, la respuesta es un **400** con el nombre del parámetro, y el handler no corre. Si se lee pero no pasa sus reglas `validate`, es un **422** ([más abajo](https://docs.keltam.com/netman/docs/guias/peticion/#validaci%C3%B3n)).

**400: no se puede leer**

Respuestas **reales**, grabadas de la app del paso `03-parametros` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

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

## UnmarshalText y MarshalText

Un tipo propio se lee como quieras con `UnmarshalText([]byte) error`, como `time.Time`. netman lo llama con el texto del parámetro. Un tipo con `UnmarshalText` lleva también `MarshalText`, con el que lo escribe el cliente de pruebas:

```go
// Level accepts low, normal, or high in the query.
type Level int


func (l *Level) UnmarshalText(b []byte) error {
  switch strings.ToLower(string(b)) {
  case "low":
    *l = 1
  case "high":
    *l = 3
  default:
    *l = 2
  }
  return nil
}


func (l Level) MarshalText() ([]byte, error) {
  switch l {
  case 1:
    return []byte("low"), nil
  case 3:
    return []byte("high"), nil
  }
  return []byte("normal"), nil
}


type SearchIn struct {
  Since time.Time `query:"since"` // time.Time expects RFC 3339.
  Level Level     `query:"level"`
}
```

Lo que hace netman según la forma del método:

| El tipo tiene… | netman… | Código |
| --- | --- | --- |
| `UnmarshalText([]byte) error` y `MarshalText() ([]byte, error)` | lo lee con `UnmarshalText`, y el cliente de pruebas lo escribe con `MarshalText` | — |
| `UnmarshalText([]byte) error` sin `MarshalText` | lo lee, y avisa: el cliente de pruebas lo escribe con `fmt.Sprint`, que la ruta puede no leer | NT206 (aviso) |
| un `UnmarshalText` de un argumento que devuelve solo `error` y no recibe un `[]byte` | no sabe leerlo: es un error | NT203 |
| un `UnmarshalText` de cualquier otra forma | no lo llama: lee el tipo de base y avisa | NT207 (aviso) |

Salidas reales de netman con tres tipos de parámetro así:

```go
type Mode string


func (m *Mode) UnmarshalText(b []byte) error { ... } // No MarshalText method.


type Odd string


func (o *Odd) UnmarshalText(b []byte, strict bool) error { ... } // dos argumentos


type Bad string


func (b *Bad) UnmarshalText(s string) error { ... } // The parameter must be []byte.
```

```plaintext
demo/demo.go:44:2: netman: warning: field Mode: type demo.Mode reads itself with UnmarshalText and has no MarshalText; the client of the tests writes it with fmt.Sprint, which the route may not read (NT206)
  declare MarshalText() ([]byte, error), which writes the text that UnmarshalText reads
demo/demo.go:45:2: netman: warning: field Odd: netman does not call the UnmarshalText of demo.Odd, func(b []byte, strict bool) error: it reads demo.Odd as its underlying type, string (NT207)
  netman reads a parameter with UnmarshalText(text []byte) error; give the method that signature, or another name
demo/demo.go:54:2: netman: netman cannot read field Bad, of type demo.Bad, from the query (NT203)
  the UnmarshalText of demo.Bad is func(s string) error; netman reads a parameter with UnmarshalText(text []byte) error
```

En `openapi.json`, un parámetro con `UnmarshalText` es un `string` (`time.Time`, con `format: date-time`), y entonces sus reglas solo dicen si es obligatorio. Ver [OpenAPI](https://docs.keltam.com/netman/docs/guias/openapi/).

## El cuerpo: Body

El campo `Body` es el JSON del cuerpo, decodificado en su tipo. El JSON es **estricto**:

| Si el cuerpo… | la respuesta es… |
| --- | --- |
| tiene otro `Content-Type` que JSON | **415**. Sin la cabecera, el cuerpo se lee como JSON |
| tiene más de un valor JSON | **400** |
| trae un campo que el tipo no tiene | **400**, con el JSON Pointer del campo |
| trae un valor del tipo equivocado | **400**, con el JSON Pointer del campo |
| supera el límite de tamaño (1 MiB por defecto) | **413** |

**El JSON estricto**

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

El límite se cambia con `MaxBodyBytes` en `NetmanConfig`. En el [paso 10](https://docs.keltam.com/netman/docs/tutorial/10-configuracion/) es de 1 KiB, y un cuerpo mayor es un 413 antes de validar:

**413**

Respuestas **reales**, grabadas de la app del paso `10-configuracion` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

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

Para distinguir «no vino» de un valor cero en el cuerpo, usa punteros: un campo que no viene en el JSON queda en `nil`. Las reglas `validate` de un puntero valen para lo que apunta, cuando viene. Es lo que hace `UpdateTaskBody` en el tutorial.

## Validación

Los tags `validate` los convierte tagman en `Validate()`, que netman llama antes del handler. Un error es un **422** con un error por campo, cada uno en su lugar: en el cuerpo con un JSON Pointer (`#/tags/1`), en los parámetros con `in` y `name`.

**internal/hello/api/hello_dto.go**

```go
package api


// GreetIn carries the parameters of a greeting request.
type GreetIn struct {
  Name  string `path:"name" validate:"max=40"`
  Shout bool   `query:"shout"`
}


// GreetingOut carries the greeting in the HTTP response.
type GreetingOut struct {
  Message string `json:"message"`
}
```

**422: no es válido**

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

La diferencia entre 400 y 422: `/tasks/abc` es un 400 (no se puede leer como entero); `/tasks/0` es un 422 (se lee, pero no pasa `min=1`). La forma del 422 y los errores están en [Errores y validación](https://docs.keltam.com/netman/docs/guias/errores/).

## El orden

Para cada petición, la función generada de la ruta:

1. abre el scope de la petición y corre los **guards**: sin token es 401 aunque el cuerpo sea inválido;
2. lee los **parámetros** (path, query, header, cookie): uno ilegible es un 400;
3. lee el **cuerpo** en `Body`: 415, 400 o 413;
4. llama a **`Validate()`**: un 422;
5. llama al **handler** con `In` lleno y válido.

## En las pruebas

El cliente generado tiene un método por ruta que recibe su `In`, y arma la petición como la mandaría un cliente HTTP: los campos van a su lugar (path, query, cabecera, cookie, cuerpo) y **los valores cero de los parámetros no se mandan**. Un tipo con `UnmarshalText` se escribe con su `MarshalText`. Ver [Pruebas](https://docs.keltam.com/netman/docs/guias/pruebas/).

Comprueba lo que aprendisteEl campo `ID int64` se lee de `path:"id"` y tiene `validate:"min=1"`. ¿Qué responde netman a `GET /tasks/abc` y a `GET /tasks/0`?

- 422 y 422

- 400 y 422

- 400 y 400

- 404 y 422

`abc` no se puede leer como `int64`: es un **400** con el parámetro. `0` se lee, pero no pasa `min=1`: es un **422** con la regla.

## Ver también

[Tutorial: parámetros de la petición](https://docs.keltam.com/netman/docs/tutorial/03-parametros/)path, query y header en el struct In.

[Tutorial: cuerpo JSON y status](https://docs.keltam.com/netman/docs/tutorial/04-cuerpo/)Body, //netman:status y el JSON estricto.

[Tutorial: validación con tagman](https://docs.keltam.com/netman/docs/tutorial/05-validacion/)Tags validate y el 422 con un error por campo.

[Diagnósticos](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt203)NT201 a NT207: los diagnósticos de In.
