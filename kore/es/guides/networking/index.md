# Red

Configura clientes Ktor, declara fuentes remotas y maneja resultados HTTP.

Activa `kore { networking() }` en los módulos que declaran interfaces `@RemoteDS` o
funciones `@HttpClientInstance`. Configura un motor Ktor por plataforma y aplica el plugin
de serialización de Kotlin donde declares DTO con `@Serializable`.

## Clientes y contratos HTTP

Para registrar el cliente predeterminado en Koin, anota con `@HttpClientInstance` una función de
primer nivel que devuelva `HttpClient`. Si usas `@HttpClientInstance(name = "status")`, Kore registra
el cliente con el calificador `named(name = "status")`. Para elegirlo, anota la interfaz con
`@RemoteDS(client = "status")`. Al compilar la app, Kore comprueba que los módulos que carga la app
incluyan todos los clientes necesarios y que no haya registros duplicados.

```kotlin
@HttpClientInstance
fun notesClient(): HttpClient = HttpClient {
    defaultRequest { url(urlString = "https://notes.example/") }
    install(plugin = ContentNegotiation) { json() }
}
```

Dale a la interfaz un nombre que siga el patrón `<Base>RemoteDS`. Declara funciones abstractas `suspend`
que devuelvan `NetworkOutput<T>` u `Output<T, NetworkError>`. El resultado no puede ser nulo, pero `T` sí.
Usa una sola anotación de método HTTP por función y una sola [anotación HTTP por parámetro](https://docs.keltam.com/kore/es/reference/annotations/#red).
Escribe las rutas relativas a la URL base sin la barra inicial. Para usar una URL dinámica, deja la ruta
vacía y usa `@Url`.

Para la interfaz del ejemplo, Kore genera `NotesRemoteDSImpl` y registra una fábrica de `NotesRemoteDS` en Koin.

```kotlin
@RemoteDS
interface NotesRemoteDS {
    @Get(path = "notes")
    suspend fun notes(): NetworkOutput<List<Note>>

    @Post(path = "notes")
    suspend fun add(
        @Body draft: DraftNote,
    ): NetworkOutput<Note>
}

data class Note(
    val id: Int,
    val text: String,
)

data class DraftNote(
    val text: String,
)

@Serializable
data class NoteDto(
    val id: Int,
    val text: String,
)

@Serializable
data class DraftNoteDto(
    val text: String,
)

@DtoMapper
fun NoteDto.toNote(): Note = Note(
    id = id,
    text = text,
)

@DtoMapper
fun DraftNote.toDraftNoteDto(): DraftNoteDto = DraftNoteDto(text = text)
```

## Archivos y ajustes por petición

Usa `NetworkOutput<HttpResponse>` para consultar el estado, las cabeceras y el cuerpo de una
respuesta 2xx. Ktor lee todo el cuerpo en memoria antes de que Kore devuelva el resultado. Si falla
la lectura, recibes un `NetworkError`. Si el estado queda fuera de 2xx, recibes `NetworkError.Http`.
Para obtener los bytes, usa `remote.file(id = id).map { it.bodyAsBytes() }`. `NetworkOutput<ByteArray>`
sigue decodificando un arreglo JSON.

```kotlin
@RemoteDS
interface FilesRemoteDS {
    @Get(path = "files/{id}")
    suspend fun file(
        @Path
        id: String,
        @RequestConfig
        configure: (HttpRequestBuilder.() -> Unit)? = null,
    ): NetworkOutput<HttpResponse>

    @Post(path = "files")
    suspend fun upload(
        @Body
        parts: MultiPartFormDataContent,
    ): NetworkOutput<Unit>
}
```

Con el complemento `HttpTimeout` de Ktor instalado, puedes ajustar el tiempo de espera de una petición
con `remote.file(id = id) { timeout { requestTimeoutMillis = 5_000 } }`. Kore aplica como máximo un
`@RequestConfig` después de la ruta, la consulta, las cabeceras y el cuerpo. Puedes darle un valor
por defecto en la interfaz. Si vale `null`, Kore omite el bloque.

Para subir archivos, Kore pasa `OutgoingContent` y sus subtipos directamente a `setBody`. El contenido
multipart aporta su propio `Content-Type` con el delimitador. Tanto el contenido de Ktor como la
respuesta cruda se usan sin mapeador ni serialización.

## Mappers

Para JSON, Kore busca funciones de extensión con `@DtoMapper` en el módulo de la fuente de datos. Decláralas
como funciones de primer nivel, públicas o `internal`. Forma el nombre con `to` y el nombre simple del
tipo de retorno. Omite `suspend` y los parámetros de valor, de tipo y de contexto.

- **Respuesta.** Kore busca un mapeador cuyo tipo de retorno no anulable coincida con el tipo de dato.
  Decodifica el cuerpo con el tipo del receptor, que debe ser serializable y puede admitir nulos.
  Para una lista, busca primero un mapeador para la lista completa y luego uno para sus elementos.
  Si el tipo es `Unit`, Kore omite la decodificación del cuerpo.
- **Cuerpo.** Kore busca un mapeador cuyo receptor no anulable coincida con el tipo de `@Body` y envía
  el resultado como JSON. El tipo de retorno debe ser serializable y puede admitir nulos.
- **Genéricos y nulos.** En ambos casos, Kore conserva los argumentos de tipo, como `Note` en `Page<Note>`.
  Si el dato o el cuerpo admite nulos, Kore busca el tipo no anulable y aplica el mapeador con `?.let`.
  Si el cuerpo es nulo, envía el valor JSON `null`.

Si hay un mapeador compatible, Kore lo usa aunque el tipo de la firma sea serializable. Si no lo hay,
usa directamente ese tipo siempre que sea serializable. Si encuentra varios candidatos en la misma
búsqueda, el procesador emite un diagnóstico.

## Resultados y errores

`NetworkOutput<T>` es un alias de `Output<T, NetworkError>`. Una respuesta HTTP 2xx con un cuerpo
válido da como resultado `Success`. Si la operación falla, Kore devuelve `Failure`.

| Error | Contenido |
| --- | --- |
| `NetworkError.Http` | Estado fuera de 2xx, cuerpo de texto y cabeceras. `body` puede quedar vacío si falla la lectura. `decodeBody<T>()` intenta decodificar el JSON del backend. |
| `NetworkError.Connectivity` | Causa del fallo de conexión e indicador `isTimeout`. Incluye el rechazo de `fetch` en JS y Wasm. |
| `NetworkError.Serialization` | Causa del fallo de decodificación o del mapeador de DTO. |
| `NetworkError.Unexpected` | Otra excepción. |

Kore propaga la cancelación. En todas las plataformas, `safeApiCall` convierte un `Error` causado
directa o indirectamente por un fallo de red en `NetworkError.Connectivity`. Si se agota el tiempo,
`isTimeout` vale `true`. Si el fallo ocurre al leer el cuerpo de un error HTTP, Kore conserva el estado
y las cabeceras y devuelve el cuerpo vacío.

Kore relanza el fallo original si algún `Error` de la cadena no tiene una causa de red propia,
incluso si lo envuelve una `IOException`. En Web, el envoltorio de Ktor para un rechazo de `fetch`
también cuenta como fallo de red.

Para convertir los errores, usa `mapFailure` en el repositorio o registra un `NetworkErrorMapper` en Koin.
La fuente de datos generada llama al mapeador una vez por fallo. Si el mapeador lanza una excepción,
Kore la propaga.

En las llamadas manuales, usa `safeApiCall` y comprueba el estado con `requireSuccess()` antes de
decodificar la respuesta. Con `expectSuccess = false`, Ktor puede devolver una respuesta fuera del
rango 2xx sin lanzar una excepción.

```kotlin
suspend fun notes(client: HttpClient): NetworkOutput<List<NoteDto>> = safeApiCall {
    client.get(urlString = "notes").requireSuccess().body()
}
```

## Pruebas

Activa `testing()` y usa `fakeHttpClient` de `kore-test`. El cliente configura JSON y responde sin
conectarse a la red. En las pruebas del mismo módulo, pasa el cliente a la implementación generada.
Como segundo argumento, pasa el mapeador de errores o `null`.

```kotlin
@Test
fun readsNotes() = runTest {
    val client = fakeHttpClient { request ->
        assertEquals(
            expected = "/notes",
            actual = request.url.encodedPath,
        )
        respond(
            content = """[{"id":1,"text":"Buy bread"}]""",
            headers = headersOf(
                name = HttpHeaders.ContentType,
                value = "application/json",
            ),
        )
    }
    try {
        val remote = NotesRemoteDSImpl(
            client = client,
            errorMapper = null,
        )
        assertEquals(
            expected = Output.Success(
                data = listOf(
                    element = Note(
                        id = 1,
                        text = "Buy bread",
                    ),
                ),
            ),
            actual = remote.notes(),
        )
    } finally {
        client.close()
    }
}
```

Sigue el ejemplo completo en [Red en el tutorial](https://docs.keltam.com/kore/es/tutorial/12-networking/).
