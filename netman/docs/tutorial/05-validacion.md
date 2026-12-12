# Validación con tagman

Declara con tags validate qué valores acepta tu API, y responde un 422 con un error por campo.

Tu API ya crea, cambia y borra tareas, pero acepta cualquier valor: un título vacío, la prioridad `"urgent"`, el id 0 o un límite de 500. En este paso le dices qué valores son válidos, con un tag en cada campo, y netman rechaza los demás antes de llamar a tu handler.

En este paso vas a:

- Poner reglas `validate` en los parámetros y en el cuerpo de las peticiones.
- Ver cómo tagman convierte esas reglas en código al generar.
- Leer el 422: un error por campo, ubicado con un JSON Pointer o con el nombre del parámetro.
- Distinguir un 400 (el valor no se puede leer) de un 422 (se lee, pero no vale).

## Cómo valida netman

Escribe las reglas en el tag `validate` de cada campo. [tagman](https://github.com/keltam-labs/tagman) genera los métodos `Validate()`. Una petición inválida recibe **422** antes de llegar al handler.

tagman revisa todos los campos a la vez: si fallan dos, el 422 trae los dos. La validación completa está en la guía [Errores y validación](https://docs.keltam.com/netman/docs/guias/errores/), y de dónde sale cada campo de `In`, en [La petición: In](https://docs.keltam.com/netman/docs/guias/peticion/).

### Las reglas que vas a usar

Las reglas de un campo se separan con comas y se revisan en orden: en cuanto una falla, las demás de ese campo ya no se revisan.

| Regla | Qué comprueba | Dónde la usas |
| --- | --- | --- |
| `required` | que el valor no sea el cero de su tipo: un string no vacío, un número distinto de 0 | `Title` de `CreateTaskBody` y cada etiqueta |
| `min=N`, `max=N` | en un número, el valor; en un string, cuántos caracteres tiene; en un slice, cuántos elementos | `ID` (`min=1`), `X-Limit` (`min=0,max=50`), `Title` (`max=100`), `Tags` (`max=5`) |
| `oneof=a b c` | que el valor sea una de las opciones, separadas por espacios | `Priority` |
| `omitempty` | si el valor es el cero (`""`), no revisa las reglas que siguen | `Priority` de `CreateTaskBody` |
| `dive` | las reglas que siguen valen para cada elemento del slice | `Tags` |

En un campo puntero, las reglas valen para el valor al que apunta, y solo si el puntero no es `nil`. La excepción es `required`, que exige que el puntero no sea `nil`: que el campo venga.

**Archivos del proyecto`05-validacion/`**

- **cmd/**

  - **server/**

    - main_test.gocambia
    - main.go
    - netman_gen_test.gogenerado
    - netman_gen.gocambiagenerado
    - netman_scope_gen.gogenerado
    - newman_gen.gogenerado
    - openapi.jsoncambiagenerado
- **internal/**

  - **tasks/**

    - **api/**

      - doc.go
      - newman_structs_gen.gogenerado
      - tagman_gen.gonuevogenerado
      - tasks_controller.go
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
- go.modcambia
- go.sumgenerado
- newman.yaml

Respecto de `04-cuerpo`: 1 nuevo, 5 cambian.generadolo escribe `go generate`: no se edita a mano.

## Agrega las reglas

Todo el paso son tags en `internal/tasks/api/tasks_dto.go` y una prueba nueva en `cmd/server/main_test.go`. No cambia ningún handler.

1. **Valida los parámetros.** En `internal/tasks/api/tasks_dto.go`, agrega `validate` al `Limit` de `ListTasksIn` y al `ID` de `GetTaskIn`:

   **internal/tasks/api/tasks_dto.go**

   ```go
   // ListTasksIn son los filtros de List: cada campo dice de dónde sale y, con
   // validate, qué valores acepta.
   type ListTasksIn struct {
     Done  bool     `query:"done"`                             // ?done=true: las completadas; sin él, las pendientes
     Tags  []string `query:"tag"`                              // ?tag=a&tag=b: las que tienen todas esas etiquetas
     Limit int      `header:"X-Limit" validate:"min=0,max=50"` // cuántas como máximo; 0 es todas
   }

   // GetTaskIn lee el id del path: el campo con path:"id" es el {id} de la ruta.
   type GetTaskIn struct {
     ID int64 `path:"id" validate:"min=1"`
   }
   ```

   - `validate:"min=0,max=50"` en `Limit`: la cabecera `X-Limit` acepta de 0 (sin límite) a 50. Un parámetro se valida igual que un campo del cuerpo, venga del path, de la query o de una cabecera.
   - `validate:"min=1"` en `ID`: los ids empiezan en 1, así que `/tasks/0` no es una tarea que no existe, sino una petición inválida.

   Pon también `validate:"min=1"` en el `ID` de `UpdateTaskIn` y de `DeleteTaskIn`; el de `UpdateTaskIn` está en el punto 3.
2. **Valida el cuerpo de `Create`.** Las reglas del cuerpo van en los campos de `CreateTaskBody`, junto a su tag `json`:

   **internal/tasks/api/tasks_dto.go**

   ```go
   // CreateTaskIn es la petición de Create: el campo Body siempre es el JSON
   // del cuerpo.
   type CreateTaskIn struct {
     Body CreateTaskBody
   }

   // CreateTaskBody es la tarea nueva.
   type CreateTaskBody struct {
     Title    string   `json:"title" validate:"required,max=100"`
     Priority string   `json:"priority" validate:"omitempty,oneof=low normal high"` // "normal" si no viene
     Tags     []string `json:"tags" validate:"max=5,dive,required,max=20"`          // dive: lo que sigue vale para cada etiqueta
   }
   ```

   - `Title`: `required` (no puede venir vacío) y `max=100` (100 caracteres como mucho).
   - `Priority`: `omitempty,oneof=low normal high`. Sin `omitempty`, un cuerpo sin `priority` fallaría, porque `""` no es una de las opciones. Con él, la prioridad vacía pasa y `Create` le pone `"normal"`, como en el paso anterior.
   - `Tags`: `max=5,dive,required,max=20`. Lo que va antes de `dive` vale para el slice (5 etiquetas como mucho); lo que va después, para cada etiqueta (no vacía y de 20 caracteres como mucho).

   No hace falta nada en `CreateTaskIn`: tagman valida también los structs que contiene, así que las reglas de `Body` se revisan solas.
3. **Valida el cuerpo del `PATCH`.** `UpdateTaskBody` usa punteros para distinguir un campo que no vino de un valor cero. Las reglas van igual:

   **internal/tasks/api/tasks_dto.go**

   ```go
   // UpdateTaskIn junta el id del path y el cuerpo.
   type UpdateTaskIn struct {
     ID   int64 `path:"id" validate:"min=1"`
     Body UpdateTaskBody
   }

   // UpdateTaskBody tiene punteros: un campo que no viene en el JSON queda en
   // nil, y la tarea lo conserva. Las reglas valen para lo que apuntan, cuando
   // viene.
   type UpdateTaskBody struct {
     Title    *string `json:"title" validate:"min=1,max=100"`
     Done     *bool   `json:"done"`
     Priority *string `json:"priority" validate:"oneof=low normal high"`
   }
   ```

   - `Title`: `min=1,max=100`. Si viene, no puede quedar vacío; si no viene (`nil`), no se revisa.
   - `Priority`: `oneof=low normal high`, sin `omitempty`: si viene, tiene que ser una de las tres. Si no viene, el puntero es `nil` y la regla no corre.
   - `Done` no lleva reglas: `true` y `false` valen los dos.
4. **Comprueba tus cambios.** Estos son todos los cambios de `internal/tasks/api/tasks_dto.go` respecto del paso anterior: solo tags y tres comentarios.

   **Cambios respecto de 04-cuerpo+15−13**

   **internal/tasks/api/tasks_dto.go**

   ```go

   // ListTasksIn son los filtros de List: cada campo dice de dónde sale.
   // ListTasksIn son los filtros de List: cada campo dice de dónde sale y, con
   // validate, qué valores acepta.
   type ListTasksIn struct {
     Done  bool     `query:"done"`     // ?done=true: las completadas; sin él, las pendientes
     Tags  []string `query:"tag"`      // ?tag=a&tag=b: las que tienen todas esas etiquetas
     Limit int      `header:"X-Limit"` // cuántas como máximo; 0 es todas
     Done  bool     `query:"done"`                             // ?done=true: las completadas; sin él, las pendientes
     Tags  []string `query:"tag"`                              // ?tag=a&tag=b: las que tienen todas esas etiquetas
     Limit int      `header:"X-Limit" validate:"min=0,max=50"` // cuántas como máximo; 0 es todas
   }

   // GetTaskIn lee el id del path: el campo con path:"id" es el {id} de la ruta.
   type GetTaskIn struct {
     ID int64 `path:"id"`
     ID int64 `path:"id" validate:"min=1"`
   }
   type CreateTaskBody struct {
     Title    string   `json:"title"`
     Priority string   `json:"priority"` // "normal" si no viene
     Tags     []string `json:"tags"`
     Title    string   `json:"title" validate:"required,max=100"`
     Priority string   `json:"priority" validate:"omitempty,oneof=low normal high"` // "normal" si no viene
     Tags     []string `json:"tags" validate:"max=5,dive,required,max=20"`          // dive: lo que sigue vale para cada etiqueta
   }

   // UpdateTaskIn junta el id del path y el cuerpo.
   type UpdateTaskIn struct {
     ID   int64 `path:"id"`
     ID   int64 `path:"id" validate:"min=1"`
     Body UpdateTaskBody
   }

   // UpdateTaskBody tiene punteros: un campo que no viene en el JSON queda en
   // nil, y la tarea lo conserva.
   // nil, y la tarea lo conserva. Las reglas valen para lo que apuntan, cuando
   // viene.
   type UpdateTaskBody struct {
     Title    *string `json:"title"`
     Title    *string `json:"title" validate:"min=1,max=100"`
     Done     *bool   `json:"done"`
     Priority *string `json:"priority"`
     Priority *string `json:"priority" validate:"oneof=low normal high"`
   }

   // DeleteTaskIn es la petición de Delete: DELETE no lleva cuerpo.
   type DeleteTaskIn struct {
     ID int64 `path:"id"`
     ID int64 `path:"id" validate:"min=1"`
   }
   ```
5. **Prueba la validación.** En `cmd/server/main_test.go`, agrega `TestValidation`:

   **Cambios respecto de 04-cuerpo+12−0**

   **cmd/server/main_test.go**

   ```go
     }
   }

   func TestValidation(t *testing.T) {
     c := newNetmanClient()
     _, err := c.TasksControllerCreate(api.CreateTaskIn{Body: api.CreateTaskBody{Priority: "urgent", Tags: []string{"casa", ""}}})
     var p *netman.Problem
     if !errors.As(err, &p) || p.Status != http.StatusUnprocessableEntity || len(p.Errors) != 3 {
       t.Fatalf("want a 422 with 3 errors, got %v", err)
     }
     if e := p.Errors[2]; e.Pointer != "#/tags/1" || e.Rule != "required" {
       t.Errorf("third error: %+v", e)
     }
   }
   ```

   El cuerpo no trae título, trae una prioridad que no existe y una etiqueta vacía: son tres errores en una sola respuesta. El cliente de pruebas devuelve el 422 como un `*netman.Problem`, con los errores en `p.Errors`; el tercero apunta a `#/tags/1`, la segunda etiqueta.

## Genera y prueba

Vuelve a generar desde el directorio de `main`. Si tienes `netman dev` corriendo, lo hace solo al guardar, porque cambiaste tags.

**Terminal**

```
$ go generate ./...
netman: written ./internal/tasks/api/tagman_gen.go
netman: written netman_gen.go
netman: written openapi.json
```

`tagman_gen.go` contiene los métodos `Validate()`. Las reglas se aplican después de leer la petición y antes de llamar al handler. Si alguna regla falla, la respuesta **422** indica la ubicación de cada error. `openapi.json` refleja reglas como `maxLength`, `enum` y `minimum` (ver [OpenAPI](https://docs.keltam.com/netman/docs/tutorial/12-openapi/)).

Después ordena `go.mod` y corre las pruebas:

**Terminal**

```
$ go mod tidy
$ go test ./...
ok   example.com/tareas/cmd/server 0.300s
```

`go mod tidy` deja a tagman como dependencia directa en `go.mod`: ahora tu paquete `tasks` importa su runtime a través de `tagman_gen.go`.

## Pruébalo

### Errores en el cuerpo

**Pruébalo: el cuerpo**

Respuestas **reales**, grabadas de la app del paso `05-validacion` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

POST`/tasks`

**Content-Type:**

application/json

```
{
  "title": "Validar con tagman",
  "priority": "high",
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
  "title": "Validar con tagman",
  "done": false,
  "priority": "high",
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
  --data-raw '{"title":"Validar con tagman","priority":"high","tags":["netman"]}'
```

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

PATCH`/tasks/2`

En un puntero, la regla vale para el valor cuando viene.

**Content-Type:**

application/json

```
{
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
  -X PATCH \
  'http://localhost:8080/tasks/2' \
  -H 'Content-Type: application/json' \
  --data-raw '{"priority":"urgent"}'
```

Petición

PATCH`/tasks/2`

Sin title ni priority, sus punteros quedan en nil y sus reglas no se revisan.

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
  "id": 2,
  "title": "Escribir el primer controller",
  "done": true,
  "priority": "normal",
  "tags": [
    "netman",
    "go"
  ]
}
```

**Equivalente con curl**

```
curl -i \
  -X PATCH \
  'http://localhost:8080/tasks/2' \
  -H 'Content-Type: application/json' \
  --data-raw '{"done":true}'
```

- **Crear una tarea válida:** pasa todas las reglas y responde 201, como antes.
- **Sin título y con una prioridad que no existe:** dos errores en la misma respuesta, uno por campo.
- **Una etiqueta vacía:** el error está en `#/tags/1`, la segunda etiqueta. Es `dive` el que pone el índice.
- **Cambiar a una prioridad que no existe:** en un puntero, la regla vale para el valor que vino.
- **Completar sin tocar lo demás:** `title` y `priority` no vienen, sus punteros quedan en `nil` y sus reglas no corren: 200.

### Errores en los parámetros

**Pruébalo: los parámetros**

Respuestas **reales**, grabadas de la app del paso `05-validacion` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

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

- **El id 0:** `"0"` se puede leer como `int64`, así que no es un 400; pero no pasa `min=1`, y es un 422 del parámetro `id` del path.
- **Un límite de más:** las cabeceras también se validan. El error dice que está en la cabecera `X-Limit`.

### Cómo se lee un 422

Esta es la respuesta de «Sin título y con una prioridad que no existe», formateada:

```json
{
  "type": "about:blank",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "the request has invalid values",
  "errors": [
    { "in": "body", "pointer": "#/title", "rule": "required", "detail": "is required" },
    {
      "in": "body",
      "pointer": "#/priority",
      "rule": "oneof",
      "params": ["low", "normal", "high"],
      "detail": "must be one of: low, normal, high"
    }
  ]
}
```

Es un problema de RFC 9457 (`application/problem+json`), como los 404 que ya viste, con un miembro más: `errors`, uno por cada campo que falló. Cada error dice:

| Miembro | Qué dice |
| --- | --- |
| `in` | dónde está el valor: `body`, `path`, `query`, `header` o `cookie` |
| `pointer` | en el cuerpo, un JSON Pointer al campo: `#/title`, `#/tags/1`. Usa los nombres del JSON, no los de Go |
| `name` | en un parámetro, su nombre en la petición: `id`, `X-Limit` |
| `rule` | la regla de tagman que falló: `required`, `min`, `oneof`… |
| `params` | los parámetros de la regla, si tiene: `["1"]` en `min=1`, las opciones en `oneof` |
| `detail` | el error en texto, para una persona |

Un error del cuerpo lleva `pointer` y uno de un parámetro lleva `name`. Con `in`, `rule` y `params`, un cliente puede mostrar el error junto al campo de su formulario, en su propio idioma, sin leer `detail`.

Un **400** es una petición que netman no puede leer: `/tasks/abc` (no es un número), un campo que `Body` no tiene, o `"done": "yes"`. Un **422** es una petición que se lee bien pero cuyos valores no pasan sus reglas: `/tasks/0`, un título vacío. Los dos son `application/problem+json` y nombran el campo en `errors`; solo el 422 trae `rule`.

Punto de control

- `go generate ./...` escribe `internal/tasks/api/tagman_gen.go` y termina sin errores.
- `curl -i localhost:8080/tasks/0` responde 422 con el error en `"in":"path","name":"id"`.
- `curl -i localhost:8080/tasks -H 'Content-Type: application/json' -d '{"title":""}'` responde 422 con `"pointer":"#/title"`.
- `TestValidation` pasa.

`go test ./...`

## Errores frecuentes

### Una regla mal escrita

tagman conoce sus reglas, y una que no existe es un error al generar, no una regla que se ignora. Con `validate:"requird,max=100"`:

```text
internal/tasks/api/tasks_dto.go:33:2: tagman: field Title of CreateTaskBody: unknown rule requird (TM201)
  did you mean required?
```

Corrige el nombre y vuelve a generar. Los códigos `TMxxx` son de tagman, y netman los muestra en la misma lista que los suyos.

### `dive` al final

`dive` dice que lo que sigue vale para cada elemento, así que necesita reglas detrás. Con `validate:"max=5,required,max=20,dive"`:

```text
internal/tasks/api/tasks_dto.go:35:2: tagman: field Tags of CreateTaskBody: invalid tag validate:"max=5,required,max=20,dive": dive must be followed by the rules of the elements (TM205)
```

Pon antes de `dive` las reglas del slice y después las de cada elemento: `max=5,dive,required,max=20`.

### `required` en un `bool` o en un número

Para tagman, `required` es «distinto del valor cero», no «que venga en el JSON». En un `bool`, `required` rechaza `false`; en un número, rechaza el 0. Si quieres saber si un campo vino, usa un puntero, como en `UpdateTaskBody`: con un puntero, `required` sí significa que el campo venga.

## Repaso

Comprueba lo que aprendiste¿Qué responden `GET /tasks/abc` y `GET /tasks/0`, con `ID int64` y `validate:"min=1"`?

- Los dos un 404

- Los dos un 422

- `/tasks/abc` un 400 y `/tasks/0` un 422

- `/tasks/abc` un 422 y `/tasks/0` un 404

`abc` no se puede leer como `int64`: es un **400** con el nombre del parámetro. `0` sí se lee, pero no pasa `min=1`: es un **422**, y el handler no corre.Comprueba lo que aprendisteCon `validate:"max=5,dive,required,max=20"` en `Tags []string`, ¿qué limita `max=20`?

- El número de etiquetas

- Los caracteres de cada etiqueta

- Los caracteres de todas las etiquetas juntas

Lo que va antes de `dive` vale para el slice (`max=5`: 5 etiquetas como mucho); lo que va después, para cada elemento: cada etiqueta, no vacía y de 20 caracteres como mucho.

## Resumen

- Las reglas van en el tag `validate` de cada campo, en los parámetros y en el cuerpo.
- tagman las convierte en métodos `Validate()` al generar (`tagman_gen.go`), que se aplican antes del handler.
- Una petición que no pasa sus reglas es un **422** con un error por campo: `pointer` en el cuerpo, `name` en un parámetro, y siempre `in`, `rule` y `detail`.
- `omitempty` salta las reglas de un valor vacío, `dive` aplica las reglas a cada elemento, y en un puntero las reglas solo corren si vino (salvo `required`, que exige que venga).
- Un valor que no se puede leer es un 400; uno que se lee pero no vale, un 422.

[Siguiente · paso 6Errores con RFC 9457netman.NotFound y compañía, *netman.Problem y WithCause.](https://docs.keltam.com/netman/docs/tutorial/06-errores/)
