# MCP propio

Genera el servidor MCP y llama a una herramienta con la API apagada.

Continúa con la app de tareas del paso 13. Vas a publicar la lista de tareas pendientes como herramienta MCP. Mantén `cmd/server` apagado durante el recorrido.

**Archivos del proyecto`14-mcp-propio/`**

- **.github/**

  - **workflows/**

    - ci.ymlcambia
- **cmd/**

  - **mcp/**

    - demo_test.gonuevo
    - main.gonuevo
    - mcp.gonuevo
    - netman_gen.gonuevogenerado
    - netman_mcp_gen.gonuevogenerado
    - netman_scope_gen.gonuevogenerado
    - newman_gen.gonuevogenerado
  - **server/**

    - config.go
    - main_test.go
    - main.go
    - mcp_gen.gonuevogenerado
    - mcp.jsonnuevogenerado
    - netman_gen_test.gogenerado
    - netman_gen.gogenerado
    - netman_scope_gen.gogenerado
    - newman_gen.gogenerado
    - openapi.jsongenerado
- **internal/**

  - **health/**

    - **api/**

      - doc.go
      - health_controller.go
      - health_dto.go
      - newman_structs_gen.gogenerado
    - **data/**

      - **datasource/**

        - doc.go
      - doc.go
    - **domain/**

      - doc.go
    - **usecase/**

      - doc.go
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

Respecto de `13-produccion`: 9 nuevos, 2 cambian.generadolo escribe `go generate`: no se edita a mano.

1. **Crea el comando MCP** desde la raíz del módulo.

   ```sh
   netman mcp init ./cmd/mcp
   ```

   Marca el método `List` con `//netman:mcp` para registrar la herramienta `tasks_list`.

   **Cambios respecto de 13-produccion+1−0**

   **internal/tasks/api/tasks_controller.go**

   ```go
   // Con ?done=true devuelve las completadas. Cada ?tag deja solo las que
   // tienen esa etiqueta, y la cabecera X-Limit dice cuántas devolver, hasta 50.
   //
   //netman:mcp
   //netman:get /
   //netman:use AllowAnyOrigin
   func (c *TasksController) List(ctx context.Context, in ListTasksIn) ([]Task, error) {
   ```
2. **Configura el montaje.** Reemplaza el contenido de `cmd/mcp/mcp.go`. La directiva monta el protocolo en `/mcp`. El hook acepta un token de demo y autoriza únicamente `tasks_list`.

   **cmd/mcp/mcp.go**

   ```go
   //netman:mcp /mcp
   package main

   import (
     "context"
     "errors"
     "net/http"
     "os"

     "github.com/keltam-labs/netman"
     "github.com/keltam-labs/netman/mcp"
   )

   func NetmanConfig() netman.Config {
     port := os.Getenv("PORT")
     if port == "" {
       port = "8081"
     }
     return netman.Config{Addr: "127.0.0.1:" + port}
   }

   func NetmanMCP(cfg *mcp.Config) error {
     cfg.Authenticate = func(r *http.Request) (mcp.Principal, string, error) {
       if r.Header.Get("Authorization") != "Bearer tutorial-demo" {
         return mcp.Principal{}, "", errors.New("invalid demo token")
       }
       return mcp.Principal{Actor: "tutorial"}, "", nil
     }
     cfg.Authorize = func(_ context.Context, p mcp.Principal, op mcp.Operation) bool {
       return p.Actor == "tutorial" && op.Name == "tasks_list"
     }
     return nil
   }
   ```

   El token de ejemplo es público. Usa esta configuración solo para la demo local.
3. **Genera y arranca el MCP.** Desde la raíz del módulo del paso:

   ```sh
   go generate ./...
   go run ./cmd/mcp
   ```

   Cada directiva genera su destino. El MCP escucha en `127.0.0.1:8081`. Deja ese comando corriendo para la llamada.
4. **Llama a la herramienta** desde otra terminal.

   ```sh
   curl -sS http://127.0.0.1:8081/mcp \
     -H 'Authorization: Bearer tutorial-demo' \
     -H 'Content-Type: application/json' \
     -H 'Accept: application/json, text/event-stream' \
     -H 'MCP-Protocol-Version: 2025-03-26' \
     --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"tasks_list","arguments":{}}}'
   ```

   En `result.structuredContent.data` aparecen las dos tareas pendientes del repositorio inicial, «Escribir el primer controller» y «Comprar café». Sin el token, el montaje responde HTTP 401. Termina el proceso con Ctrl+C.

**Pruébalo**

Respuestas **reales**, grabadas de la app del paso `14-mcp-propio` con`npm run record`. Aquí no corre ningún servidor: para probar en vivo, arranca la app con `netman dev` y usa el `curl`.

Petición

POST`/mcp`

**Authorization:**

Bearer tutorial-demo

**Content-Type:**

application/json

**Accept:**

application/json, text/event-stream

**MCP-Protocol-Version:**

2025-03-26

```
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "tasks_list",
    "arguments": {}
  }
}
```

Respuesta grabada

200 OK

**cache-control:**

private, no-store

**content-type:**

application/json

```
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"data\":[{\"id\":2,\"title\":\"Escribir el primer controller\",\"done\":false,\"priority\":\"normal\",\"tags\":[\"netman\",\"go\"]},{\"id\":3,\"title\":\"Comprar café\",\"done\":false,\"priority\":\"low\",\"tags\":[\"casa\"]}]}"
      }
    ],
    "structuredContent": {
      "data": [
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
    }
  }
}
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/mcp' \
  -H 'Authorization: Bearer tutorial-demo' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-03-26' \
  --data-raw '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"tasks_list","arguments":{}}}'
```

Petición

POST`/mcp`

**Content-Type:**

application/json

**Accept:**

application/json, text/event-stream

**MCP-Protocol-Version:**

2025-03-26

```
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "tasks_list",
    "arguments": {}
  }
}
```

Respuesta grabada

401 Unauthorized

**cache-control:**

private, no-store

**content-type:**

text/plain; charset=utf-8

**www-authenticate:**

Bearer

**x-content-type-options:**

nosniff

```
authentication required
```

**Equivalente con curl**

```
curl -i \
  -X POST \
  'http://localhost:8080/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-03-26' \
  --data-raw '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"tasks_list","arguments":{}}}'
```
