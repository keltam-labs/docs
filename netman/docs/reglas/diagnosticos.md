# Diagnósticos

Los códigos NTxxx de netman: qué significa cada uno, su severidad, los de tagman y newman, y cómo consultarlos con -explain.

Cuando algo no está bien en tu código, netman lo informa como el compilador de Go, con un código estable. Aquí está cada código de netman, cómo leer un diagnóstico y qué hacer con los de tagman y newman.

## Cómo se lee

```plaintext
internal/hello/api/hello_dto.go:5:2: netman: field Name has no source; tag it with path, query, header or cookie, or name it Body for the JSON of the body (NT201)
```

| Parte | Qué es |
| --- | --- |
| `internal/hello/api/hello_dto.go:5:2` | archivo, línea y columna, relativos al directorio actual; no va si el problema no tiene posición |
| `netman` | la herramienta que lo informa: `netman`, `tagman` o `newman` |
| `warning:` | solo en un aviso |
| el mensaje | qué pasa y, muchas veces, cómo arreglarlo |
| `(NT201)` | el código |

Las líneas siguientes, con sangría, son los detalles: el porqué o la forma correcta. Salida real (paso 9 del tutorial, con un campo `r *http.Request` en un middleware):

```plaintext
tasks/tasks.go:19:1: netman: middleware NoStoreMiddleware is scoped, but netman builds it once, with the router (NT303)
  a middleware is a singleton: read what each request brings from the *http.Request in the handler that Wrap returns, not from fields
  with lifetime auto, it is scoped when it depends on a scoped module or on a value of the request (context.Context or *http.Request); newman -inspect shows why
```

Con `-json`, cada diagnóstico es un objeto con `file`, `line`, `column`, `severity`, `code`, `message`, `details` y `doc`: ver [Salida JSON](https://docs.keltam.com/netman/docs/referencia/json/#diagnostics).

## Errores y avisos

| Severidad | Qué hace netman | Código de salida | Códigos de netman |
| --- | --- | --- | --- |
| error | no escribe **ningún** archivo | 1 | los demás códigos en uso |
| aviso (`warning`) | lo informa y genera igual | 0 | NT006, NT008, NT107, NT108, NT206, NT207, NT401, NT402 y NT505 |

```plaintext
netman: warning: no method has a //netman:get, post, put, patch or delete directive; the application answers 404 to every request (NT006)
```

Un aviso informa, por ejemplo, rutas omitidas (NT008), una operación que queda fuera de `openapi.json` (NT107) o un parámetro que el cliente de pruebas no sabe escribir (NT206). NT003 está retirado.

NT401 y NT402 comprueban los límites de las capas cuando el módulo tiene un paquete de producción `internal/<feature>/usecase`. Aparecen al generar, con `-check` y en el registro de `netman dev`.

## Los prefijos

| Prefijo | Herramienta | Cómo consultarlo |
| --- | --- | --- |
| `NTxxx` | netman | `netman -explain NT201`, y esta página |
| `TMxxx` | [tagman](https://github.com/keltam-labs/tagman), la validación | `tagman -explain`, o el `doc` del diagnóstico en `-json` |
| `NMxxx` | [newman](https://github.com/keltam-labs/newman), la inyección de dependencias | `newman -explain`, o el `doc` del diagnóstico en `-json` |

`go generate` corre los tres, y sus diagnósticos salen en la misma lista, con la misma forma. Los de netman se agrupan por centenas:

| Centena | Grupo |
| --- | --- |
| `NT0xx` | el programa: paquetes, el paquete de salida, `netman.Run`, `NewmanScope`, `NetmanConfig`, `openapi.json` |
| `NT1xx` | rutas y handlers: directivas, rutas, firmas, status |
| `NT2xx` | la petición: los campos de `In` |
| `NT3xx` | guards y middlewares: `//netman:use` |
| `NT4xx` | arquitectura: imports de las capas y tags de dominio |
| `NT5xx` | exposición y generación MCP |
| `NT9xx` | errores internos de netman |

Reporta el NT901 al [soporte de netman](https://docs.keltam.com/netman/docs/referencia/licencia/).

## `-explain`

**tareas**

```
$ go run github.com/keltam-labs/netman/cmd/netman -explain NT201
NT201 (error): Campo de In sin origen, con varios o mal escrito
```

- `netman -explain NT201` muestra el título, la severidad y la referencia de documentación de un código. Arriba se muestra la primera línea.
- `netman -explain all` imprime la tabla entera, en Markdown.
- Con un código que no es de netman, termina con 2 y dice dónde buscar:

```plaintext
netman: unknown code NT999; netman -explain all lists them (TMxxx are of tagman and NMxxx of newman: use tagman -explain or newman -explain)
```

## Estabilidad

Los códigos son API: un código no cambia de significado ni se reutiliza. El texto de sus mensajes sí puede cambiar, así que un programa que lee los diagnósticos se guía por `code`, no por `message`. Ver [Versiones](https://docs.keltam.com/netman/docs/referencia/versiones/).

## Todos los códigos

Busca por código o por texto, y filtra por severidad o por grupo. Cada código tiene su ancla, como [`#nt201`](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt201).

- [NT001](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt001) · error · El código no compila
  
  Corrige el error de Go indicado en el archivo y la línea del diagnóstico, y vuelve a comprobar.
- [NT002](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt002) · error · Ningún paquete coincide con los patrones
  
  Ejecuta el generador desde el módulo y usa un patrón que incluya sus paquetes, como ./...
- [NT003](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt003) · retirado · El `NewmanScope` de la aplicación no tiene los parámetros `(ctx context.Context, r *http.Request)`
  
  En la versión actual, elimina el `NewmanScope` propio y deja que netman lo genere.
- [NT004](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt004) · error · Una app de netman no declara `NewmanApplication`: su entrada es `netman.Run()`
  
  Quita `NewmanApplication` y llama a `netman.Run()` desde main.
- [NT005](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt005) · error · El paquete de salida declara un identificador reservado para netman
  
  Renombra o elimina la declaración de la aplicación que usa el identificador reservado.
- [NT006](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt006) · aviso · Ningún método tiene una directiva de ruta
  
  Agrega una directiva de método HTTP al handler o incluye el paquete que ya contiene las rutas.
- [NT007](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt007) · error · `NetmanConfig` no tiene la forma `func NetmanConfig(módulos...) (netman.Config, error)`
  
  Declara `NetmanConfig` con los módulos que recibe y los retornos (netman.Config, error).
- [NT008](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt008) · aviso · Un paquete con directivas `//netman`, que los analizados importan o que está bajo el directorio, quedó fuera de los patrones: sus rutas no se sirven
  
  Incluye el paquete indicado en los patrones de generación.
- [NT009](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt009) · error · Donde va `openapi.json` hay un archivo que netman no generó
  
  Mueve el `openapi.json` de la aplicación antes de regenerar.
- [NT010](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt010) · error · La aplicación declara `NewmanScope`, que declara netman: sobra
  
  Elimina el `NewmanScope` declarado por la aplicación y regenera.
- [NT011](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt011) · error · El código llama a `serve()`: main llama a `netman.Run()`
  
  Sustituye la llamada a `serve()` por `netman.Run()`.
- [NT012](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt012) · error · No se sabe en qué paquete generar la aplicación: ningún paquete main de los analizados llama a `netman.Run`, o lo llaman varios
  
  Selecciona paquetes con un único main que llame a `netman.Run()`.
- [NT013](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt013) · error · La aplicación declara `NewmanScope` en un paquete que no es el de main
  
  Elimina el `NewmanScope` propio y deja que netman lo genere en el paquete de main.
- [NT014](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt014) · error · La aplicación registra su propia aplicación: `netman_gen.go` la registra
  
  Quita el registro manual y deja que `netman_gen.go` registre la aplicación.
- [NT101](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt101) · error · Directiva `//netman` mal escrita o fuera de lugar
  
  Usa la sintaxis y la ubicación de la directiva en la tabla de Directivas del README.
- [NT102](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt102) · error · Ruta inválida
  
  Corrige el patrón indicado en el diagnóstico y comprueba el prefijo y los parámetros de la ruta.
- [NT103](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt103) · error · Dos rutas coinciden con las mismas peticiones
  
  Cambia el método o los patrones para que las rutas no coincidan con las mismas peticiones.
- [NT104](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt104) · error · El handler no tiene la firma `func (c *T) M(ctx context.Context, in In) (Out, error)`
  
  Ajusta el receptor, los parámetros y los retornos a la firma de handler que indica el diagnóstico.
- [NT105](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt105) · error · El controller no es un módulo de newman
  
  Agrega o corrige la regla de newman.yaml que reconoce al controller como módulo.
- [NT106](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt106) · error · Status inválido para la respuesta
  
  Elige un status válido para el tipo de respuesta del handler.
- [NT107](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt107) · aviso · Dos rutas son la misma operación en OpenAPI, que no tiene `{name...}` ni `{$}`: `openapi.json` describe solo la última
  
  Diferencia el método o el patrón de las rutas de manera que sus operaciones OpenAPI también difieran.
- [NT108](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt108) · aviso · Dos controllers dan descripciones distintas al mismo tag de OpenAPI
  
  Unifica la descripción del tag de OpenAPI en los controllers que lo comparten.
- [NT201](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt201) · error · Campo de In sin origen, con varios o mal escrito
  
  Indica exactamente un origen válido por campo de In y corrige el tag en la posición indicada.
- [NT202](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt202) · error · Los parámetros de la ruta no coinciden con los campos path de In
  
  Haz coincidir los nombres de los parámetros del patrón con los tags path de In.
- [NT203](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt203) · error · Tipo de parámetro que netman no sabe leer
  
  Usa uno de los tipos admitidos para ese origen o implementa encoding.TextUnmarshaler cuando corresponda.
- [NT204](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt204) · error · Body en un método que no lleva cuerpo
  
  Quita body del tipo de entrada o cambia la ruta a un método que admita cuerpo.
- [NT205](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt205) · error · El código generado no puede nombrar el tipo o el campo
  
  Exporta el tipo, campo o función que el código generado necesita referenciar.
- [NT206](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt206) · aviso · Un parámetro con `UnmarshalText` no tiene `MarshalText`: el cliente de pruebas no sabe escribirlo
  
  Implementa `MarshalText` en el tipo para que el cliente de pruebas pueda escribir el parámetro.
- [NT207](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt207) · aviso · Un parámetro tiene un `UnmarshalText` con otra firma: netman no lo llama, y lee el parámetro por su tipo de base
  
  Implementa `UnmarshalText` con la firma de encoding.TextUnmarshaler para que netman lo invoque.
- [NT301](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt301) · error · Nombre desconocido en `//netman:use`
  
  Corrige el nombre en `//netman:use` y comprueba que apunta a una declaración reconocida.
- [NT302](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt302) · error · Lo de `//netman:use` no es un guard ni un middleware
  
  Apunta `//netman:use` a un guard o middleware con la firma documentada.
- [NT303](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt303) · error · Un middleware se construye con el router: no puede ser scoped
  
  Haz que el middleware y sus dependencias se puedan construir sin el scope de una petición.
- [NT401](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt401) · aviso · Una capa importa un paquete fuera de sus límites
  
  Mueve la dependencia al dominio o conecta las implementaciones en la capa permitida.
- [NT402](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt402) · aviso · Un modelo de dominio declara un tag de transporte o persistencia
  
  Coloca los tags de transporte o persistencia en un tipo de API o de datos y mapea al dominio.
- [NT501](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt501) · error · Directiva MCP inválida o fuera de lugar
  
  Ajusta la directiva a la forma admitida en un paquete, controller o handler, según su ubicación.
- [NT502](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt502) · error · El montaje MCP entra en conflicto con una ruta HTTP
  
  Elige otra ruta de montaje MCP o mueve la ruta HTTP que se superpone.
- [NT503](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt503) · error · Nombre de herramienta MCP inválido o repetido
  
  Renombra el controller o el método para que el nombre derivado sea válido y único.
- [NT504](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt504) · error · Parámetro sin binding MCP compatible
  
  Usa un origen y un tipo compatibles con MCP o quita la selección MCP de esa ruta.
- [NT505](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt505) · aviso · Una ruta MCP carece de comentario
  
  Agrega un comentario Go al handler que describa qué hace la herramienta.
- [NT506](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt506) · error · La extensión NetmanMCP falta o tiene una firma inválida
  
  Declara NetmanMCP en el paquete de salida con la firma que indica el diagnóstico.
- [NT507](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt507) · error · Un destino MCP está ocupado por un archivo ajeno
  
  Mueve el archivo ajeno que ocupa el destino de MCP antes de regenerar.
- [NT508](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt508) · error · Receptor MCP inválido
  
  Declara la operación en un método exportado con receptor puntero de un struct MCP exportado en internal/<feature>/api.
- [NT509](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt509) · error · Firma o DTO de MCP inválido
  
  Ajusta la firma y el DTO al contrato de la directiva.
- [NT510](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt510) · error · URI de recurso MCP inválida o solapada
  
  Usa una URI absoluta o una plantilla de segmentos sin solapamientos.
- [NT511](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt511) · error · Falta un destino MCP válido
  
  Declara `//netman`:mcp /mcp y un hook NetmanMCP válido en la API o en un comando propio que llame a `netman.Run`MCP.
- [NT512](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt512) · error · Dependencia de una operación MCP no disponible en el proceso
  
  Sigue la cadena del diagnóstico para configurar el módulo en este proceso o quitar la dependencia de la petición HTTP.
- [NT513](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt513) · error · Falta la regla de Newman para el receptor MCP
  
  Añade una regla de struct para el receptor en newman.yaml con lifetime: auto.
- [NT901](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt901) · error · Error interno de netman
  
  Conserva el diagnóstico y un ejemplo mínimo que reproduzca el fallo para reportarlo al proyecto.

## `netman.Run()` y `NewmanScope`: NT010 a NT014

`main` es `func main() { netman.Run() }`, netman genera en el paquete `main` que llama a `netman.Run` (el [paquete de salida](https://docs.keltam.com/netman/docs/cli/#el-paquete-de-salida)) y declara ahí `NewmanScope`, en `netman_scope_gen.go`. Estos códigos dicen qué no encaja con eso. Las salidas son reales, de la app del [paso 1](https://docs.keltam.com/netman/docs/tutorial/01-instalacion/).

| Código | Severidad | Qué lo provoca | Qué hacer |
| --- | --- | --- | --- |
| [NT010](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt010) | error | la app declara `NewmanScope` en el paquete de salida | bórralo |
| [NT011](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt011) | error | el código usa el antiguo `serve()` en el paquete de salida o en sus pruebas | `main` llama a `netman.Run()`; las pruebas usan `newNetmanClient()` o `netmanHandler()` |
| [NT012](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt012) | error | ningún paquete `main` de los analizados llama a `netman.Run`, o lo llaman varios | escribe `func main() { netman.Run() }`; corre netman desde el directorio de `main` o desde la raíz del módulo; con dos aplicaciones, nombra los paquetes de una |
| [NT013](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt013) | error | la app declara `NewmanScope` en un paquete que no es el de `main`: newman vería dos | bórralo |
| [NT014](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt014) | error | la app usa `netman.Register` o `netman.App`, del código generado: un segundo registro haría `panic` | bórralo: `netman_gen.go` ya registra la aplicación |

Al correr netman en `hello/`, donde `./...` no llega a `main`, no sabe dónde generar:

```plaintext
netman: no package main among the analyzed packages calls netman.Run; netman generates the application in the one that does (NT012)
  write main as: func main() { netman.Run() }
  if main calls os.Exit(serve()), replace it with netman.Run()
  netman ./... analyzes the packages below the current directory: run it from the directory of main or from the root of the module
```

Con `NewmanScope` en el paquete `hello`:

```plaintext
hello/hello.go:41:6: netman: NewmanScope is declared in example.com/tareas/hello, but netman.Run is called in example.com/tareas, where netman declares it; delete this one (NT013)
  if AGENTS.md says to keep NewmanScope, replace that rule: netman declares NewmanScope in netman_scope_gen.go
```

Con `netman.Register(netman.App{})` en `main`:

```plaintext
main.go:9:2: netman: netman.Register is for code generated by netman; delete this use (NT014)
  netman_gen.go registers the application; main calls netman.Run()
main.go:9:18: netman: netman.App is for code generated by netman; delete this use (NT014)
  netman_gen.go registers the application; main calls netman.Run()
```

En una prueba, NT011 indica cómo probar las rutas y el arranque.

Si ejecutas el generador desde `internal/hello/api`, el patrón `./...` queda dentro de esa capa y netman emite NT012. Corre `go tool netman ./...` desde la raíz para analizar `cmd/server` y las features.

## MCP

| Código | Severidad | Qué corregir |
| --- | --- | --- |
| [NT501](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt501) | error | Usa un montaje literal en el paquete, una selección en el controller o una selección o exclusión en el método. Deja una directiva por lugar. |
| [NT502](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt502) | error | Cambia el montaje para que se pueda registrar junto con las rutas HTTP y OpenAPI. |
| [NT503](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt503) | error | Renombra el controller o el método para obtener un nombre de herramienta válido y único. |
| [NT504](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt504) | error | Usa bindings de path, query, cabeceras funcionales o JSON, o excluye la ruta. |
| [NT505](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt505) | aviso | Añade un comentario de Go al handler que explique su operación. |
| [NT506](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt506) | error | Declara `func NetmanMCP(m *mcp.Config, deps...) error` con dependencias singleton. |
| [NT507](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt507) | error | Mueve el archivo de la aplicación que ocupa el destino generado. |
| [NT508](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt508) | error | Usa un método exportado con receptor puntero de un struct MCP exportado en `internal/<feature>/api`. |
| [NT509](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt509) | error | Ajusta la firma y los tipos del DTO al contrato de la directiva. |
| [NT510](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt510) | error | Usa una URI absoluta y evita solapamientos entre recursos y plantillas. |
| [NT511](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt511) | error | Monta el servidor MCP en el paquete de salida y configura `NetmanMCP`. |
| [NT512](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt512) | error | Sigue la cadena del diagnóstico y quita la dependencia de la petición HTTP. |
| [NT513](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt513) | error | Añade al `newman.yaml` la regla de struct del receptor con `lifetime: auto`. |

## Avisos de arquitectura

La [guía Estructura](https://docs.keltam.com/netman/docs/guias/estructura/#imports-permitidos) detalla la señal que activa los avisos, la tabla de imports y las conversiones entre capas.

### NT401

El detalle del aviso lista los imports permitidos para la capa. Usa un paquete `domain` para compartir contratos entre features y coloca los detalles de infraestructura en `data/datasource` o `internal/platform` según corresponda.

### NT402

Mueve los tags `json` a tipos de `api` y los tags `db` a tipos de `data/datasource`. Convierte los valores al pasar entre el dominio y esos tipos.

## En el tutorial

Diagnósticos reales que aparecen en los errores frecuentes de cada paso:

| Código | Qué lo provoca | Paso |
| --- | --- | --- |
| [NT012](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt012) | correr netman en `hello/` | [1](https://docs.keltam.com/netman/docs/tutorial/01-instalacion/) |
| [NT010](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt010) | declarar `NewmanScope` en el paquete de salida | [1](https://docs.keltam.com/netman/docs/tutorial/01-instalacion/) |
| [NT104](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt104) | un handler sin `in In` | [2](https://docs.keltam.com/netman/docs/tutorial/02-controller/) |
| [NT201](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt201), [NT202](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt202) | un campo sin origen; `{id}` sin `path:"id"` | [3](https://docs.keltam.com/netman/docs/tutorial/03-parametros/) |
| [NT204](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt204), [NT106](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt106) | `Body` en un `DELETE`; un 204 con cuerpo, o un status de error | [4](https://docs.keltam.com/netman/docs/tutorial/04-cuerpo/) |
| [NT301](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt301), [NT302](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt302) | un nombre mal escrito en `//netman:use`; un guard sin su regla o con otra firma | [8](https://docs.keltam.com/netman/docs/tutorial/08-guards/) |
| [NT303](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt303), [NT205](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt205) | un middleware scoped; una función sin exportar | [9](https://docs.keltam.com/netman/docs/tutorial/09-middlewares/) |
| [NT101](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt101), [NT007](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt007) | un prefijo sin `/`; `NetmanConfig` que devuelve un puntero | [10](https://docs.keltam.com/netman/docs/tutorial/10-configuracion/) |
| [NT005](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt005) | un nombre reservado en una prueba | [11](https://docs.keltam.com/netman/docs/tutorial/11-pruebas/) |
| [NT103](https://docs.keltam.com/netman/docs/reglas/diagnosticos/#nt103) | `//netman:openapi` en una ruta que ya existe | [12](https://docs.keltam.com/netman/docs/tutorial/12-openapi/) |
| TM201, TM205 | una regla mal escrita; `dive` al final | [5](https://docs.keltam.com/netman/docs/tutorial/05-validacion/) |
| NM401, NM603, NM405 | un tipo sin su regla; una regla sin tipos; una dependencia circular | [2](https://docs.keltam.com/netman/docs/tutorial/02-controller/), [7](https://docs.keltam.com/netman/docs/tutorial/07-servicios/) |

Netman omite NM603 para la [regla compartida de MCP](https://docs.keltam.com/netman/docs/guias/modulos/#diagn%C3%B3sticos) del `newman.yaml` de la raíz del módulo.

## Ver también

[CLI](https://docs.keltam.com/netman/docs/cli/)-explain, -json y los códigos de salida.

[Salida JSON](https://docs.keltam.com/netman/docs/referencia/json/)La forma de cada diagnóstico en -json.

[Para agentes](https://docs.keltam.com/netman/docs/referencia/agentes/)Cómo usa un agente los códigos y -explain.

[Límites](https://docs.keltam.com/netman/docs/referencia/limites/)Restricciones conocidas, con sus códigos.
