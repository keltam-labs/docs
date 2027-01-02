# Layers and dependency injection

Register use cases, repositories and data sources in Koin.

See how a note moves from the repository through the use case to the view model in the
[Result example](https://docs.keltam.com/kore/guides/result/#from-the-repository-to-the-ui).

## Use cases

Kore registers each `@UseCase` class as a `factory`. Koin resolves its dependencies on construction.

Name the class `<Base>UC` and declare exactly one public `operator fun invoke`. Keep other
functions and properties private unless they override inherited members.

For `AddNoteUC`, `invoke` can take at most one parameter whose type belongs to the same package.
Name that type `AddNoteParams`. Kore also checks every type from that package in the return type,
including type arguments inside `Output` or `Flow`. Each must be named `AddNoteResult`.
These checks skip types nested inside the use case itself, so you can declare `Params` and
`Result` there. See the [use case naming diagnostic](https://docs.keltam.com/kore/reference/errors/#kore-e7c78b507995).

## Repositories and data sources

Annotate `NotesRepositoryImpl` with `@Repository` and implement `NotesRepository` directly.
Kore requires the names `<Base>RepositoryImpl` and `<Base>Repository`. It generates a Koin
`factory<NotesRepository>` that [queues](https://docs.keltam.com/kore/guides/coordination/) suspending calls by default,
except those returning `Flow` or a subtype. The domain interface can use [Output](https://docs.keltam.com/kore/guides/result/)
to declare both data and errors.

Use `@RemoteDS` for a remote data source and `@LocalDS` for a local one. End each class name
with the annotation name, as in `ProductRemoteDS`. Kore registers a factory for the concrete
class or, for an HTTP interface with `@RemoteDS`, for that interface. To define a custom annotation,
mark it with `@DataSource` and end its name in `DS`. Use its full name as the class suffix.

## Layerless definitions

Use `@Single` to share one instance or `@Factory` to create an instance for each request. Both
work on classes and top-level functions. On a class, `binds` adds registrations for supertypes.
On a function, the return type determines what Koin registers. Here `@Named` selects the
`"products"` registration for the remote data source.

```kotlin
class Request(
    val path: String,
)

@Factory(name = "products")
fun request(): Request = Request(path = "products")

@RemoteDS
class ProductRemoteDS(
    @Named(value = "products") private val request: Request,
)
```

The generated code passes named arguments. It looks up dependencies by type with `get()` or,
for nullable parameters, `getOrNull()`. `@Named` adds a qualifier to the lookup. Kore omits
arguments with defaults so Kotlin uses the declared values.

## All implementations of a type

Give each class a distinct name when both use the same `binds` entry. Leave `@Named` off
the `List<Exporter>` parameter to receive both implementations.

```kotlin
interface Exporter

@Single(name = "csv", binds = [Exporter::class])
class CsvExporter : Exporter

@Single(name = "json", binds = [Exporter::class])
class JsonExporter : Exporter

@Factory
class Report(val exporters: List<Exporter>)
```

In constructors and provider functions, Kore generates `getAll()` for an unnamed `List<X>`,
including type aliases. If nothing registers `X`, the list is empty. Order is not guaranteed.
With `@Named(value = "selected")`, Kore generates `get(named("selected"))` and looks up
a single list registered under that name.

Continue with [Networking](https://docs.keltam.com/kore/guides/networking/) to see how Kore registers `NotesRemoteDS`.
