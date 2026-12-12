# Versiones y actualización

Qué es API en netman, cómo se versiona en 0.x, cómo actualizar netman, newman y tagman juntos.

Esta página te dice qué puede cambiar entre versiones de netman, dónde se anota y cómo actualizar tu app.

## Versionado semántico en 0.x

netman sigue el [versionado semántico](https://semver.org/lang/es/). Mientras la versión sea 0.x, **una versión menor puede traer cambios incompatibles**.

## Qué es API

**Es API**, y un cambio incompatible en ella se anota:

- el runtime (el paquete [`netman`](https://docs.keltam.com/netman/docs/referencia/runtime/), con `netman.Run` y la API que usa el código generado) y el paquete [`gen`](https://docs.keltam.com/netman/docs/referencia/gen/);
- el paquete [`netman/mcp`](https://docs.keltam.com/netman/docs/mcp/), incluidos los tipos del SDK de MCP que usa su API de prompts, recursos, plantillas y conexiones en memoria;
- las directivas `//netman:` y los nombres de las funciones generadas que usa tu aplicación: `netmanHandler()`, `newNetmanClient()` y `netmanConfig()`;
- la salida de `-json` e `-inspect`, que lleva [su propia versión](https://docs.keltam.com/netman/docs/referencia/json/#compatibilidad);
- el catálogo de operaciones que imprime `netman mcp inspect` como JSON v1;
- el formato JSONL y los IDs del [catálogo de código](https://docs.keltam.com/netman/docs/cli/#netman-catalog);
- los códigos de los [diagnósticos](https://docs.keltam.com/netman/docs/reglas/diagnosticos/): un código no cambia de significado ni se reutiliza. El texto de sus mensajes sí puede cambiar.

Al actualizar netman, vuelve a generar los archivos de tu aplicación con la nueva versión.

## Versiones publicadas

netman fija en su `go.mod` el newman y el tagman con los que se probó:

| netman | newman | tagman | Go |
| --- | --- | --- | --- |
| v0.1.0 | v0.11.0 | v0.4.0 | 1.26 |

## Actualizar

El generador y el runtime son el mismo módulo y van en la misma versión: el código que genera una versión es para el runtime de esa versión. netman fija además el newman y el tagman con los que se probó, y corre sus generadores con las versiones del `go.mod` de tu aplicación. Por eso los tres suben juntos, y después se genera.

1. Revisa los cambios de la versión que vas a instalar, en particular los incompatibles.
2. Sube netman. `go get` sube newman y tagman a los que requiere:

   **Terminal**

   ```
   $ go get github.com/keltam-labs/netman@latest
   ```
3. Vuelve a generar y prueba:

   **Terminal**

   ```
   $ go generate ./...
   $ go test ./...
   ```
4. Haz commit de `go.mod`, `go.sum` y los archivos generados que cambiaron, juntos, también los nuevos (como `netman_scope_gen.go`).

- **No subas newman ni tagman por su cuenta:** netman lee lo que generan, y solo se prueba con las versiones de su `go.mod`.
- **Los archivos generados que cambien van en el mismo commit que `go.mod`.**`netman -check ./...` en CI falla si quedó alguno sin regenerar.
- Después de cambiar la versión de netman en `go.mod`, siempre se vuelve a generar: `-check` falla si `netman_gen.go` no es el que genera esa versión.

### `-check` en CI

`main` compila sin los archivos generados, porque solo llama a `netman.Run()`: un build que no los tiene da un binario que sale con 1 al arrancar (`netman: no application is registered`). `-check` es lo que lo detecta antes. Con `main` en `cmd/app`, corre desde la raíz del módulo, y con dos aplicaciones en el mismo módulo, una vez por aplicación, nombrando sus paquetes (`netman -check ./cmd/api ./internal/...`); ver [El paquete de salida](https://docs.keltam.com/netman/docs/cli/#el-paquete-de-salida).

En el CI de tu aplicación, configura `GOPRIVATE` y el acceso de lectura a netman antes del primer comando de Go que descargue dependencias. Usa los secretos del CI para las credenciales. Consulta [la instalación](https://docs.keltam.com/netman/docs/tutorial/01-instalacion/#antes-de-empezar).

El CI de la app del tutorial corre `netman -check ./...` junto a `gofmt`, `go vet` y las pruebas:

**.github/workflows/ci.yml**

```yaml
# CI de la app: en su repositorio va en .github/workflows/ci.yml.
name: CI


on:
  push:
    branches: [main]
  pull_request:


permissions:
  contents: read


jobs:
  check:
    if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-latest
    env:
      GOPRIVATE: github.com/keltam-labs/netman
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-go@v6
        with:
          go-version-file: go.mod
      - name: Configurar acceso de lectura a netman
        env:
          NETMAN_READ_TOKEN: ${{ secrets.NETMAN_READ_TOKEN }}
        run: |
          if [ -z "$NETMAN_READ_TOKEN" ]; then
            echo "::error::Configura el secreto NETMAN_READ_TOKEN con acceso de lectura al repositorio de netman."
            exit 1
          fi
          umask 077
          printf 'machine github.com login x-access-token password %s\n' "$NETMAN_READ_TOKEN" > ~/.netrc
      - name: gofmt -l .
        run: test -z "$(gofmt -l . | tee /dev/stderr)"
      # Falla si un archivo generado (netman_gen.go, openapi.json...) no es
      # el que genera el código: alguien cambió una ruta y no corrió
      # go generate ./...
      - name: netman -check
        run: go run github.com/keltam-labs/netman/cmd/netman -check ./...
      - name: go vet ./...
        run: go vet ./...
      - name: go test ./...
        run: go test ./...
```

Con un archivo sin regenerar, termina con 1 (salida real):

```plaintext
netman: netman_gen.go is out-of-date; run go generate
netman: openapi.json is out-of-date; run go generate
netman: netman_gen_test.go is out-of-date; run go generate
```

## La herramienta del módulo

`netman init` declara el generador como herramienta del módulo (la línea `tool` de `go.mod`). Sin esa línea, `go mod tidy` quita de `go.sum` las dependencias del generador, porque ningún paquete de la aplicación las importa, y `go run github.com/keltam-labs/netman/cmd/netman` falla con `missing go.sum entry`.

Si falta esa línea, declara la herramienta con la versión de netman que `go.mod` ya requiere. Sustituye `VERSION` por la versión de `go.mod`:

**Terminal**

```
$ go get -tool github.com/keltam-labs/netman/cmd/netman@VERSION
```

Sin `@versión`, `go get` además sube netman a la última versión, y hay que volver a generar con `go generate ./...`.

## Ver también

[Tutorial: a producción](https://docs.keltam.com/netman/docs/tutorial/13-produccion/)CI con -check y cómo actualizar, en la app de tareas.

[En un módulo que ya existe](https://docs.keltam.com/netman/docs/guias/proyecto-existente/)netman en un módulo que ya tiene código.

[Salida JSON](https://docs.keltam.com/netman/docs/referencia/json/)La versión propia de -json e -inspect.
