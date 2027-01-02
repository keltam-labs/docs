# Networking

Configure Ktor clients, declare remote data sources and handle HTTP results.

Enable `kore { networking() }` in modules that declare `@RemoteDS` interfaces or
`@HttpClientInstance` functions. Configure a Ktor engine for each platform and apply the Kotlin
serialization plugin wherever you declare DTOs with `@Serializable`.

## HTTP clients and contracts

Annotate a top-level function that returns `HttpClient` with `@HttpClientInstance` to register
the default client in Koin. To register a named client, use `@HttpClientInstance(name = "status")`.
Kore uses the Koin qualifier `named(name = "status")`. Select that client with `@RemoteDS(client = "status")`.
When compiling the app, Kore checks that each requested client exists and that registrations are unique
across the modules the app loads.

```kotlin
@HttpClientInstance
fun notesClient(): HttpClient = HttpClient {
    defaultRequest { url(urlString = "https://notes.example/") }
    install(plugin = ContentNegotiation) { json() }
}
```

Name the interface `<Base>RemoteDS`. Declare abstract `suspend` functions that return
`NetworkOutput<T>` or `Output<T, NetworkError>`. The wrapper must be non-nullable, but `T` can be
nullable. Give each function exactly one HTTP method annotation and each parameter exactly one
[HTTP parameter annotation](https://docs.keltam.com/kore/reference/annotations/#networking). Write paths relative to the base
URL without a leading slash. For a dynamic URL, leave the path empty and use `@Url`.

For this interface, Kore generates `NotesRemoteDSImpl` and registers a `NotesRemoteDS` factory in Koin.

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

## Files and per-request settings

Use `NetworkOutput<HttpResponse>` to inspect the status, headers and body of a 2xx response.
Ktor reads the whole body into memory before Kore returns success. A read failure produces a
`NetworkError` and a non-2xx status produces `NetworkError.Http`. For bytes, use
`remote.file(id = id).map { it.bodyAsBytes() }`. `NetworkOutput<ByteArray>` still decodes a JSON array.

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

For a single request, call `remote.file(id = id) { timeout { requestTimeoutMillis = 5_000 } }`
with Ktor’s `HttpTimeout` plugin installed. Kore applies at most one `@RequestConfig` after the
path, query, headers and body. You can set a default in the interface. A null block does nothing.

For uploads, Kore passes `OutgoingContent` and its subtypes directly to `setBody`. Multipart content
supplies its own `Content-Type` and boundary. Neither Ktor content nor raw responses need a DTO mapper
or serialization.

## Mappers

For JSON, Kore looks for `@DtoMapper` extensions in the data source module. Declare them as public or `internal`
top-level functions named `to` followed by the simple name of the return type. Omit value, type and
context parameters and the `suspend` modifier.

- **Response.** Kore matches the data type against the mapper’s non-nullable return type and decodes
  its serializable receiver, which can be nullable. For a list, it first looks for a list mapper and
  then an element mapper. For `Unit`, it skips decoding the body.
- **Body.** Kore matches the `@Body` type against the mapper’s non-nullable receiver and sends its
  serializable return value as JSON. The return type can be nullable.
- **Generics and nulls.** Both searches preserve type arguments, such as `Note` in
  `Page<Note>`. For nullable data or bodies, Kore looks up the non-nullable type and
  applies the mapper with `?.let`. A null body goes out as JSON `null`.

A compatible mapper takes precedence even if the type in the signature is serializable.
Without a mapper, Kore uses that type directly if it’s serializable. Multiple candidates
in one search produce a diagnostic.

## Results and errors

`NetworkOutput<T>` is an alias for `Output<T, NetworkError>`. An HTTP 2xx response with a valid body
produces `Success`. Errors produce `Failure`.

| Error | Contents |
| --- | --- |
| `NetworkError.Http` | Non-2xx status, text body and headers. `body` can be empty if reading fails. `decodeBody<T>()` tries to decode the backend JSON. |
| `NetworkError.Connectivity` | Connectivity failure cause and `isTimeout` flag. Includes `fetch` rejection on JS and Wasm. |
| `NetworkError.Serialization` | Cause of a decoding or DTO mapper failure. |
| `NetworkError.Unexpected` | Another exception. |

Kore propagates cancellation. On every platform, `safeApiCall` maps an `Error` caused directly or
indirectly by a network failure to `NetworkError.Connectivity`. A timeout sets `isTimeout` to `true`.
If this happens while reading an HTTP error body, Kore keeps the status and headers and returns an empty body.

Kore rethrows the original failure if any `Error` in the chain has no network cause of its own,
even when an `IOException` wraps it. On Web, Ktor’s wrapper for a rejected `fetch` also counts as a network failure.

Use `mapFailure` in the repository to translate errors, or register a `NetworkErrorMapper` in Koin.
The generated data source calls that mapper once per failure. Exceptions from the mapper propagate.

For manual calls, use `safeApiCall` and check the status with `requireSuccess()` before decoding
the response. With `expectSuccess = false`, Ktor can return a non-2xx response without throwing.

```kotlin
suspend fun notes(client: HttpClient): NetworkOutput<List<NoteDto>> = safeApiCall {
    client.get(urlString = "notes").requireSuccess().body()
}
```

## Testing

Enable `testing()` and use `fakeHttpClient` from `kore-test`. The client configures JSON and
handles the request without network access. Pass it to the generated implementation from tests
in the same module. Pass the error mapper as the second argument, or pass `null`.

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

Follow the full example in the [networking tutorial](https://docs.keltam.com/kore/tutorial/12-networking/).
