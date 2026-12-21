# Errores del procesador

Busca los mensajes de compilación de Kore y qué corregir en cada caso.

Kore antepone `[Kore]` a los diagnósticos. Los valores entre ángulos, como `<X>`, representan datos que el
procesador incorpora al mensaje. Si KSP encuentra errores, los reporta y omite la generación.

El catálogo incluye los errores y avisos de [E3 y de compatibilidad de Kotlin](https://docs.keltam.com/kore/es/reference/plugin/#argumentos-nombrados-y-formato).

Busca por anotación, por ejemplo `@QueueKey`, `@RemoteDS` o `@DtoMapper`, o pega una línea del build.
KSP emite los mensajes en inglés. El buscador también reconoce los mensajes anteriores en español.

En `@Single`, `@Factory`, `@HttpClientInstance` y `@Named`, un nombre formado solo por espacios produce
un error de compilación. Para usar el registro sin nombre, omite `name` en el proveedor y `@Named`
en el parámetro. La cadena vacía (`""`) también indica que no hay calificador.

Buscar por mensajeGrupoTodosEstilo de KotlinMocksOpciones y descubrimientoDesign systemViewModelsAccionesNavegaciónIntents serializablesRestricciones de camposClientes HTTP de KtorFuentes remotas HTTPMappers DTOCasos de usoRepositoriosFuentes de datosCalificadores de Koin@Single y @FactoryClases que Kore crea por constructorConflictos y duplicadosSeveridadTodasErroresAvisos

## Estilo de Kotlin

- Error · Estilo de Kotlin

  \[Kore\] E3: name the argument: `<name> = …`

  **Qué hacer** · Escribe el nombre del parámetro o ejecuta `koreNameArguments` y luego `spotlessApply`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0001)
- Error · Estilo de Kotlin

  \[Kore\] The koreNameArguments migration requires Kotlin 2.5.x. Current version: \<version\>.

  **Qué hacer** · Ejecuta la migración con Kotlin 2.5.x.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0002)
- Aviso · Estilo de Kotlin

  \[Kore\] E3 disabled: requires Kotlin 2.5.x, but the project uses \<version\>.

  **Qué hacer** · Usa Kotlin 2.5.x para activar E3 o silencia el aviso con `kore { namedArguments = false }`.

  **Cuándo sale** · Una vez por build si un módulo solicita E3 con otra versión de Kotlin, incluido el integrado de AGP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0003)

## Mocks

- Aviso · Mocks

  \[Kore\] Mokkery disabled: requires Kotlin 2.5.x, but the project uses \<version\>.

  **Qué hacer** · Usa Kotlin 2.5.x o desactiva los mocks con `kore { mocks = false }`.

  **Cuándo sale** · Una vez por build si se solicitan mocks con otra versión de Kotlin.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0004)

## Opciones y descubrimiento

- Error · Opciones y descubrimiento

  \[Kore\] kore.app=false does not allow an @Kore entry point

  **Qué hacer** · Declarar la entrada en la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0005)
- Error · Opciones y descubrimiento

  \[Kore\] kore.app=true does not allow an @KoreModule entry point

  **Qué hacer** · Reservar `@KoreModule` para una feature.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0006)
- Error · Opciones y descubrimiento

  \[Kore\] kore.app only accepts true or false

  **Qué hacer** · Usar uno de esos valores.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0007)
- Error · Opciones y descubrimiento

  \[Kore\] kore.start only accepts true or false

  **Qué hacer** · Usar uno de esos valores.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0008)
- Error · Opciones y descubrimiento

  \[Kore\] An app without @Kore needs kore.package to generate koreModules

  **Qué hacer** · Configurar `packageName` en el plugin o pasar `kore.package` a KSP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0009)
- Error · Opciones y descubrimiento

  \[Kore\] This Gradle module uses Kore but has no entry point. Pass kore.moduleId (the com.keltam.kore plugin does this) or declare @KoreModule

  **Qué hacer** · Aplicar el plugin o pasar el id a KSP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0010)
- Error · Opciones y descubrimiento

  \[Kore\] kore.moduleId cannot be empty

  **Qué hacer** · Pasar un id único con algún carácter distinto de un espacio en blanco.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0011)
- Error · Opciones y descubrimiento

  \[Kore\] Multiple hints have the same id '`<id>`': `<classes>`

  **Qué hacer** · Corregir ids repetidos entre dependencias.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0012)
- Error · Opciones y descubrimiento

  \[Kore\] Multiple hints have the same class name `<class>`: `<ids>`

  **Qué hacer** · Resolver la colisión entre clases generadas de las dependencias.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0013)
- Error · Opciones y descubrimiento

  \[Kore\] kore.moduleId '`<id>`' conflicts with the hint for '`<other id>`' (`<class>`)

  **Qué hacer** · Comprobar si el id o la clase generada se repiten, o si una dependencia ya incluye ese id.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0014)
- Error · Opciones y descubrimiento

  \[Kore\] kore.exclude lists `<id>`, but its hint was not found

  **Qué hacer** · Corregir el id o revisar qué dependencias son visibles.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0015)
- Error · Opciones y descubrimiento

  \[Kore\] kore.exclude cannot remove `<id>` while `<ids>` remain included: each of these hints includes `<id>`

  **Qué hacer** · Excluir también las pistas que lo incluyen o recompilarlas sin esa inclusión.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0016)

## Design system

- Error · Design system

  \[Kore\] @KoreTheme requires a @Composable function

  **Qué hacer** · Agregar `@Composable` a la función.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0017)
- Error · Design system

  \[Kore\] @KoreTheme requires a top-level function

  **Qué hacer** · Declarar la función fuera de clases y objetos.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0018)
- Error · Design system

  \[Kore\] @KoreTheme requires a public function

  **Qué hacer** · Hacer pública la función para que otros módulos puedan llamarla.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0019)
- Error · Design system

  \[Kore\] @KoreTheme does not allow a receiver

  **Qué hacer** · Quitar el receptor de extensión.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0020)
- Error · Design system

  \[Kore\] @KoreTheme does not allow type parameters

  **Qué hacer** · Quitar los parámetros de tipo del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0021)
- Error · Design system

  \[Kore\] @KoreTheme does not support context parameters

  **Qué hacer** · Quitar los parámetros de contexto del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0022)
- Error · Design system

  \[Kore\] @KoreTheme is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Qué hacer** · Darle al tema un nombre único en el paquete, aunque las otras funciones no tengan `@KoreTheme`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0023)
- Error · Design system

  \[Kore\] @KoreTheme requires content: @Composable () -\> Unit as the last parameter

  **Qué hacer** · Terminar la firma con `content: @Composable () -> Unit`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0024)
- Error · Design system

  \[Kore\] @KoreTheme requires default values before content

  **Qué hacer** · Dar un valor por defecto a cada parámetro anterior a `content`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0025)
- Error · Design system

  \[Kore\] Only one @KoreTheme is allowed per module

  **Qué hacer** · Conservar la anotación solo en el tema de la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0026)
- Error · Design system

  \[Kore\] `<file>`:N Reading `MaterialTheme.colorScheme` directly uses the Material theme. Read colors from the design system's theme object.

  **Qué hacer** · Leer `colors` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0027)
- Error · Design system

  \[Kore\] `<file>`:N Reading `MaterialTheme.typography` directly uses the Material theme. Read typography from the design system's theme object.

  **Qué hacer** · Leer `typography` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0028)
- Error · Design system

  \[Kore\] `<file>`:N Reading `MaterialTheme.shapes` directly uses the Material theme. Read shapes from the design system's theme object.

  **Qué hacer** · Leer `shapes` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0029)
- Error · Design system

  \[Kore\] `<file>`:N Color(...) hardcodes a color. Use a color role from `<Prefix>Theme.colors`.

  **Qué hacer** · Elegir un color semántico del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0030)
- Error · Design system

  \[Kore\] `<file>`:N Color.`<color>` hardcodes a color. Use a color role from `<Prefix>Theme.colors`.

  **Qué hacer** · Elegir un color semántico del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0031)
- Error · Design system

  \[Kore\] `<file>`:N isSystemInDarkTheme() queries the system. Read `<Prefix>Theme.isDark`.

  **Qué hacer** · Consultar el modo efectivo del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0032)
- Error · Design system

  \[Kore\] `<file>`:N `<property>` hardcodes a typography property. Use a role from `<Prefix>Theme.typography`.

  **Qué hacer** · Elegir un rol tipográfico de la marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0033)
- Error · Design system

  \[Kore\] `<file>`:N `<shape>`(...) hardcodes a dimension. Use a shape from `<Prefix>Theme.shapes`.

  **Qué hacer** · Elegir una forma con nombre para la pieza.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0034)
- Error · Design system

  \[Kore\] `<file>`:N copy(alpha = …) hardcodes opacity. Use a named Alpha value.

  **Qué hacer** · Mover la transparencia a un valor de `Alpha`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0035)
- Error · Design system

  \[Kore\] `<file>`:N @OutsideTheme requires a nonblank reason. Explain why this element is outside the theme.

  **Qué hacer** · Añadir el motivo a la excepción.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0036)
- Error · Design system

  \[Kore\] `<file>`:N `<class>` requires @Immutable. Annotate the component's color class.

  **Qué hacer** · Añadir `@Immutable` a la clase.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0037)
- Error · Design system

  \[Kore\] `<file>`:N `<class>` requires object `<object>` with fun colors returning `<class>`. Declare the component's color factory.

  **Qué hacer** · Declarar la fábrica con su tipo de retorno exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0038)
- Error · Design system

  \[Kore\] `<file>`:N `<X>` takes `<colors>`. Use the component's own colors, `<class>`.

  **Qué hacer** · Usar la clase de colores del componente.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0039)

## ViewModels

- Error · ViewModels

  \[Kore\] @KoreModel must annotate a class

  **Qué hacer** · Ponerla sobre la clase del ViewModel

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0040)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` must be a concrete class

  **Qué hacer** · No puede ser `abstract`, `sealed`, una interfaz ni un `object`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0041)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` cannot be generic or inner because Koin calls its constructor

  **Qué hacer** · Sacarle los parámetros de tipo, o moverla al primer nivel

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0042)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` must be public or internal because the generated Koin module instantiates it

  **Qué hacer** · Hacer públicos o `internal` el ViewModel y todos sus contenedores.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0043)
- Error · ViewModels

  \[Kore\] @KoreModel classes `<classes>` generate the same file `<file>`.kt

  **Qué hacer** · Renombrar una clase o cambiarla de paquete para distinguir los nombres concatenados.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0044)
- Error · ViewModels

  \[Kore\] `<X>` has both @KoreModel and @KoinViewModel, which would register it twice in Koin. Remove @KoinViewModel

  **Qué hacer** · Dejar solo `@KoreModel`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0045)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` must extend KoreViewModel

  **Qué hacer** · Extender `KoreViewModel<S, I, E>`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0046)
- Error · ViewModels

  \[Kore\] Could not read the intent (second type argument of KoreViewModel) of `<X>`

  **Qué hacer** · El tipo `I` no resuelve: suele ser un import que falta

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0047)
- Error · ViewModels

  \[Kore\] Intent `<I>` of `<X>` must be sealed

  **Qué hacer** · Declararlo `sealed interface` (o `sealed class`)

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0048)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` needs a primary constructor for Koin to instantiate it

  **Qué hacer** · Declarar uno

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0049)
- Error · ViewModels

  \[Kore\] The constructor of @KoreModel `<X>` must be public or internal because the generated Koin module calls it

  **Qué hacer** · Quitar `private` del constructor

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0050)

## Acciones

- Error · Acciones

  \[Kore\] @Action `<X>` is outside a class annotated with @KoreModel and would never be called

  **Qué hacer** · Moverla al ViewModel, o anotarlo con `@KoreModel`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0051)
- Error · Acciones

  \[Kore\] @Action `<X>` must be public (neither internal nor private) because generated code calls it

  **Qué hacer** · Quitar el modificador

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0052)
- Error · Acciones

  \[Kore\] @Action `<X>` does not support context parameters

  **Qué hacer** · Inyectar las dependencias en el constructor del ViewModel.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0053)
- Error · Acciones

  \[Kore\] @Action `<X>` cannot be an extension or generic

  **Qué hacer** · Hacerla una función miembro común

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0054)
- Error · Acciones

  \[Kore\] @Action `<X>` does not specify an intent

  **Qué hacer** · `@Action(Intent::class)`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0055)
- Error · Acciones

  \[Kore\] `<I>` in @Action `<X>` is not an intent of `<Root>`

  **Qué hacer** · Nombrar intents del sealed del ViewModel

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0056)
- Error · Acciones

  \[Kore\] The parameter of @Action `<X>` must be `<T>`

  **Qué hacer** · El tipo del intent, o un supertipo común si atiende varios

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0057)
- Error · Acciones

  \[Kore\] Intent `<I>` has multiple @Action handlers in `<X>`

  **Qué hacer** · Dejar una

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0058)
- Error · Acciones

  \[Kore\] Missing @Action for intent `<I>` in `<X>`

  **Qué hacer** · Agregarla, o cubrirlo con la `@Action` de un sealed que lo contenga

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0059)
- Error · Acciones

  \[Kore\] The @Action for `<I>` would never be called because an @Action on an enclosing sealed type already handles it

  **Qué hacer** · Quitar una de las dos

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0060)

## Navegación

- Error · Navegación

  \[Kore\] @KoreScreen requires a @Composable function

  **Qué hacer** · Agregar `@Composable` a la función que registra el destino.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0061)
- Error · Navegación

  \[Kore\] @KoreScreen does not support context parameters

  **Qué hacer** · Obtener el contexto dentro del composable.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0062)
- Error · Navegación

  \[Kore\] @KoreScreen requires an accessible top-level composable without a receiver or type parameters

  **Qué hacer** · Declarar una función de nivel superior pública o internal, sin receptor ni genéricos.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0063)
- Error · Navegación

  \[Kore\] @KoreScreen is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Qué hacer** · Darle a la pantalla un nombre único en el paquete y conservar el sufijo `Screen`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0064)
- Error · Navegación

  \[Kore\] @KoreScreen requires a name of the form `<X>Screen` with a nonempty base

  **Qué hacer** · Usar, por ejemplo, `NotesScreen` para cualquier tipo de destino.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0065)
- Error · Navegación

  \[Kore\] @KoreScreen does not accept KoreViewModel parameters. Kore resolves the ViewModel by name

  **Qué hacer** · Quitar el parámetro y usar `Stateful<XViewModel> { … }`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0066)
- Error · Navegación

  \[Kore\] Could not find `<VM>`. Declare the ViewModel in the same package as `<screen>`

  **Qué hacer** · Declarar `<X>ViewModel` en el paquete de `<X>Screen`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0067)
- Error · Navegación

  \[Kore\] ViewModel `<VM>` must be accessible from the generated registry

  **Qué hacer** · Usar una clase pública o interna del módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0068)
- Error · Navegación

  \[Kore\] `<VM>` must be a concrete, non-generic class extending KoreViewModel

  **Qué hacer** · Declarar una subclase concreta sin parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0069)
- Error · Navegación

  \[Kore\] Missing @KoreModel on `<VM>`

  **Qué hacer** · Anotar el ViewModel con `@KoreModel`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0070)
- Error · Navegación

  \[Kore\] @KoreScreen parameter `<P>` needs a default value

  **Qué hacer** · Agregar un valor por defecto al parámetro.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0071)
- Error · Navegación

  \[Kore\] The @KoreScreen route must be accessible from the generated registry

  **Qué hacer** · Declarar un tipo que el registro pueda referenciar.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0072)
- Error · Navegación

  \[Kore\] @KoreScreen route `<R>` must be @Serializable

  **Qué hacer** · Anotar la ruta y activar la serialización de Kotlin.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0073)
- Error · Navegación

  \[Kore\] @KoreScreen route `<R>` must be a concrete, non-generic class or an object

  **Qué hacer** · Usar una clase concreta sin parámetros de tipo ni modificador `inner`, o un objeto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0074)
- Error · Navegación

  \[Kore\] The @KoreScreen graph must be an accessible KoreGraph object

  **Qué hacer** · Declarar un objeto que extienda `KoreGraph`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0075)
- Error · Navegación

  \[Kore\] Missing deepLink on @KoreScreen. Use deepLink = "\<pattern\>" or KoreScreen.NO\_LINK

  **Qué hacer** · Declarar el patrón sugerido, adaptarlo o excluir la pantalla con `KoreScreen.NO_LINK`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0076)
- Error · Navegación

  \[Kore\] Invalid deepLink pattern: '\<pattern\>'

  **Qué hacer** · Usar segmentos literales o `{campo}` separados por `/`, sin esquema, host, query ni barra inicial y sin repetir campos.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0077)
- Error · Navegación

  \[Kore\] deepLink field '\<field\>' does not exist on the route

  **Qué hacer** · Usar el nombre serial de un campo de la ruta.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0078)
- Error · Navegación

  \[Kore\] The required deepLink field needs a valid serial name for a placeholder

  **Qué hacer** · Usar un nombre serial que se pueda escribir como `{campo}` en el camino.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0079)
- Error · Navegación

  \[Kore\] Missing required fields in the deepLink path: \<fields\>. Use deepLink = "\<pattern\>"

  **Qué hacer** · Agregar cada campo sin valor por defecto al camino como `{campo}`. La query admite los campos con valor por defecto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0080)
- Error · Navegación

  \[Kore\] @WithTransition is only allowed on Screen destinations

  **Qué hacer** · Aplicar la transición a una pantalla.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0081)
- Error · Navegación

  \[Kore\] @InShell and @NoShell cannot be used on the same screen

  **Qué hacer** · Elegir una de las dos anotaciones.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0082)
- Error · Navegación

  \[Kore\] @Guarded needs an accessible guard key declared as an object

  **Qué hacer** · Declarar un objeto accesible que implemente `KoreGuardKey`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0083)
- Error · Navegación

  \[Kore\] @Guarded repeats key `<X>` on the same screen

  **Qué hacer** · Declarar esa clave una vez.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0084)
- Error · Navegación

  \[Kore\] @`<Annotation>` needs an accessible navigation key declared as an object

  **Qué hacer** · Declarar una clave visible del tipo que requiere la anotación.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0085)
- Error · Navegación

  \[Kore\] @KoreGuard requires a class that implements Guard

  **Qué hacer** · Implementar `Guard` en una clase que Koin pueda construir.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0086)
- Error · Navegación

  \[Kore\] @KoreShell does not support context parameters

  **Qué hacer** · Obtener el contexto dentro del composable.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0087)
- Error · Navegación

  \[Kore\] @KoreShell requires a top-level @Composable function with content: @Composable () -\> Unit and defaults for all other parameters

  **Qué hacer** · Ajustar la firma del composable de la Shell.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0088)
- Error · Navegación

  \[Kore\] @KoreTransition requires an accessible object that implements NavTransition

  **Qué hacer** · Declarar la implementación como objeto visible.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0089)
- Error · Navegación

  \[Kore\] Navigation key `<X>` has multiple implementations: `<implementations>`

  **Qué hacer** · Conservar una implementación por clave y reservar las claves incorporadas.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0090)
- Error · Navegación

  \[Kore\] Missing implementation for navigation key `<X>`

  **Qué hacer** · Registrar su implementación e incluir el módulo en la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0091)
- Error · Navegación

  \[Kore\] Route `<R>` is registered more than once: `<modules>`

  **Qué hacer** · Conservar un destino por clase de ruta.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0092)
- Error · Navegación

  \[Kore\] Route serial name '`<X>`' is ambiguous: `<routes>`

  **Qué hacer** · Asignar nombres seriales distintos con `@SerialName`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0093)
- Error · Navegación

  \[Kore\] @Action `<X>` allows only one Navigator

  **Qué hacer** · Declarar un único parámetro `Navigator`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0094)
- Error · Navegación

  \[Kore\] The Navigator of @Action `<X>` cannot be nullable

  **Qué hacer** · Declarar `Navigator` sin `?`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0095)
- Error · Navegación

  \[Kore\] The Navigator of @Action `<X>` cannot be vararg

  **Qué hacer** · Quitar `vararg`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0096)
- Error · Navegación

  \[Kore\] The Navigator of @Action `<X>` must follow the intent

  **Qué hacer** · Colocarlo al final de la firma.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0097)
- Error · Navegación

  \[Kore\] @Action `<X>` takes the intent or no argument, with an optional trailing Navigator

  **Qué hacer** · Ajustar la firma de la acción a esos parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0098)
- Error · Navegación

  \[Kore\] Type `<T>` for `<argument>` in @Action `<X>` must be accessible from the generated dispatch code

  **Qué hacer** · Hacer visible el tipo declarado en `navigatesTo` o `returnsResult`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0099)
- Error · Navegación

  \[Kore\] Route `<R>` in navigatesTo on @Action `<X>` must be @Serializable

  **Qué hacer** · Anotar la clase de ruta con `@Serializable`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0100)
- Error · Navegación

  \[Kore\] Generating the shell, transition and guard registry requires kore-navigation

  **Qué hacer** · Agregar `kore-navigation` al módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0101)
- Aviso · Navegación

  \[Kore\] Missing kore-navigation. @KoreScreen appears in the spec without generated destinations.

  **Qué hacer** · Agregar `kore-navigation` al módulo para generar destinos.

  **Cuándo sale** · El módulo declara pantallas y carece del artefacto de navegación.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0102)
- Aviso · Navegación

  \[Kore\] The screen's UiState is missing @Serializable. The driver only publishes its shape.

  **Qué hacer** · Anotar el estado con `@Serializable` si se necesitan sus valores en el driver.

  **Cuándo sale** · El módulo tiene `kore-driver` y la pantalla expuesta usa un estado sin serializer.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0103)
- Aviso · Navegación

  \[Kore\] The UiEffect is missing @Serializable. The driver only publishes its type.

  **Qué hacer** · Anotar el efecto y sus variantes con `@Serializable`.

  **Cuándo sale** · El módulo incluye `kore-driver` y falta la anotación en la raíz o en una variante del efecto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0216)
- Aviso · Navegación

  \[Kore\] UiEffect type `<type>` `<reason>`. The driver only publishes its type.

  **Qué hacer** · Usar clases finales u objetos sin parámetros de tipo, públicos o internal del mismo módulo. Revisar también sus contenedores.

  **Cuándo sale** · La raíz o una hoja es genérica, inaccesible o permite subclases fuera de una jerarquía sellada.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0217)

## Intents serializables

- Aviso · Intents serializables

  \[Kore\] Missing kotlinx-serialization-json in the module of `<root>`. Dispatch by type and JSON is disabled.

  **Qué hacer** · Agregar `kotlinx-serialization-json` al módulo.

  **Cuándo sale** · La raíz y las variantes concretas son serializables, pero falta la dependencia JSON.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0104)
- Aviso · Intents serializables

  \[Kore\] Intent hierarchy `<root>` is partially serializable. Missing @Serializable on `<types>`. Dispatch by type and JSON is disabled.

  **Qué hacer** · Anotar la raíz sellada y todas las variantes concretas con `@Serializable`.

  **Cuándo sale** · Solo una parte de la jerarquía requerida está anotada.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0105)
- Aviso · Intents serializables

  \[Kore\] Open polymorphism for `<type>` does not validate the constraints on `<subclass>`

  **Qué hacer** · Usar una jerarquía sellada serializable para validar las variantes.

  **Cuándo sale** · KSP ve una subclase con restricciones en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0106)

## Restricciones de campos

- Error · Restricciones de campos

  \[Kore\] `<field>`: cannot resolve the type of the constrained field

  **Qué hacer** · Corregir el tipo o sus imports.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0107)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @`<Min or Max>` requires a signed integer

  **Qué hacer** · Usar `Byte`, `Short`, `Int` o `Long`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0108)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @Min must be less than or equal to @Max

  **Qué hacer** · Ordenar los límites.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0109)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @`<DecimalMin or DecimalMax>` requires a Float or Double

  **Qué hacer** · Usar `Float` o `Double`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0110)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @`<DecimalMin or DecimalMax>` requires a finite bound

  **Qué hacer** · Usar un valor finito.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0111)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @DecimalMin must be less than or equal to @DecimalMax

  **Qué hacer** · Ordenar los límites.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0112)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @`<Length, Pattern or NotBlank>` requires a String

  **Qué hacer** · Aplicar la anotación a un `String`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0113)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @Size requires a list or set

  **Qué hacer** · Aplicar la anotación a una lista o un set.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0114)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @`<Length or Size>` requires nonnegative bounds and min ≤ max

  **Qué hacer** · Usar límites no negativos y ordenados.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0115)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @Pattern requires @Length(max = …) on the same field, for example @Length(max = 100)

  **Qué hacer** · Agregar un máximo explícito.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0116)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @Pattern contains an invalid regex or one outside the common subset of Kotlin Regex and ECMA-262

  **Qué hacer** · Corregir la sintaxis y usar el subconjunto admitido.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0117)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @Pattern contains a regex at risk of catastrophic backtracking: a quantified group with nested quantifiers or potentially overlapping alternatives

  **Qué hacer** · Acotar la repetición externa o simplificar el grupo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0118)

## Clientes HTTP de Ktor

- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance must annotate a function that returns HttpClient

  **Qué hacer** · Anotar la función que crea el cliente

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0119)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` must be a top-level function

  **Qué hacer** · Moverla fuera de la clase o del objeto

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0120)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` must be public or internal because the generated Koin module calls it

  **Qué hacer** · Darle visibilidad pública o interna

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0121)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` does not support context parameters

  **Qué hacer** · Declarar las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0122)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` cannot be an extension or generic

  **Qué hacer** · Quitar el receptor y los parámetros de tipo

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0123)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` cannot be suspend because Koin calls it from a non-suspending block

  **Qué hacer** · Crear el cliente desde una función sin suspensión

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0124)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` must return HttpClient

  **Qué hacer** · Devolver el tipo de Ktor sin nulabilidad

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0125)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Qué hacer** · Darle un nombre único en el paquete

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0126)
- Error · Clientes HTTP de Ktor

  \[Kore\] The default HttpClient is declared more than once: …

  **Qué hacer** · Dar un nombre a los demás clientes

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0127)
- Error · Clientes HTTP de Ktor

  \[Kore\] The HttpClient named "`<n>`" is declared more than once: …

  **Qué hacer** · Cambiar uno de los nombres que enumera el diagnóstico

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0128)

## Fuentes remotas HTTP

- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` needs kore-networking. Enable networking() in the Kore plugin

  **Qué hacer** · Activar `networking()`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0129)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` must be named \<Base\>RemoteDS

  **Qué hacer** · Dar el sufijo `RemoteDS` a la interfaz.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0130)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires an accessible public or internal interface without type parameters

  **Qué hacer** · Declarar una interfaz accesible sin parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0131)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` does not support properties

  **Qué hacer** · Declarar operaciones mediante funciones.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0132)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` only supports client on an interface

  **Qué hacer** · Quitar `client` de la clase.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0133)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` must be suspend

  **Qué hacer** · Declarar la función con `suspend`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0134)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires an accessible function without a receiver, type parameters or context parameters

  **Qué hacer** · Ajustar la firma del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0135)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires exactly one HTTP method annotation

  **Qué hacer** · Elegir un método HTTP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0136)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` must return NetworkOutput\<T\>

  **Qué hacer** · Usar `NetworkOutput<T>` o `Output<T, NetworkError>`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0137)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires named parameters

  **Qué hacer** · Declarar los nombres de los parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0138)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` parameter `<p>` requires exactly one HTTP parameter annotation

  **Qué hacer** · Elegir una entre `@Path`, `@Query`, `@Header`, `@Body` y `@Url`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0139)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` cannot resolve the type of `<p>`

  **Qué hacer** · Resolver el tipo del parámetro en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0140)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` parameter `<p>` cannot be vararg

  **Qué hacer** · Usar un parámetro regular. Para `@Query` se admite un `Iterable`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0141)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Path requires a non-null parameter

  **Qué hacer** · Quitar la nulabilidad del segmento.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0142)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Url requires a non-null String or Url

  **Qué hacer** · Usar uno de esos tipos para la URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0143)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Header has an invalid name: `<name>`

  **Qué hacer** · Usar un nombre de cabecera HTTP válido.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0144)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` allows only one @Url

  **Qué hacer** · Conservar un parámetro de URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0145)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Url requires an empty path

  **Qué hacer** · Omitir la ruta del método HTTP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0146)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` an empty path requires @Url

  **Qué hacer** · Declarar una ruta relativa o una URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0147)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires a path relative to the base URL without a leading /

  **Qué hacer** · Usar una ruta como `notes/{id}`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0148)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires a relative HTTP path with {name} placeholders

  **Qué hacer** · Mover la URL completa a `@Url` y los parámetros de consulta a `@Query`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0149)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` repeats a @Path name

  **Qué hacer** · Usar un parámetro por marcador.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0150)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` has placeholders without @Path: …

  **Qué hacer** · Añadir el parámetro que reemplaza cada marcador.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0151)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` has @Path parameters without placeholders: …

  **Qué hacer** · Añadir los marcadores a la ruta o ajustar los parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0152)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` allows only one @Body

  **Qué hacer** · Agrupar los campos del cuerpo en un DTO.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0153)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Get does not support @Body

  **Qué hacer** · Usar parámetros de consulta o un método que admita cuerpo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0154)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Delete does not support @Body

  **Qué hacer** · Usar parámetros de ruta o un método que admita cuerpo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0155)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` has a malformed @Headers entry: `<header>`. Use "Name: value"

  **Qué hacer** · Ajustar el formato y el nombre de la cabecera fija.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0156)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires a serializable @Body. Declare @DtoMapper fun … with a serializable return type

  **Qué hacer** · Usar un tipo serializable o convertir el cuerpo con un mapper.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0157)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires a serializable response. Declare @DtoMapper fun … with a serializable receiver

  **Qué hacer** · Usar un tipo serializable o convertir la respuesta con un mapper.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0158)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` has an ambiguous response @DtoMapper: …

  **Qué hacer** · Conservar un mapper para ese retorno exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0159)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` has an ambiguous request body @DtoMapper: …

  **Qué hacer** · Conservar un mapper para ese receptor exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0160)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requests the default HttpClient (from `<id>`), but neither the app nor its features declare it with @HttpClientInstance

  **Qué hacer** · Registrar el cliente por defecto o seleccionar un cliente con nombre.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0161)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requests the HttpClient named "`<n>`" (from `<id>`), but neither the app nor its features declare it with @HttpClientInstance

  **Qué hacer** · Registrar el cliente solicitado en un módulo que cargue la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0162)

## Mappers DTO

- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` must be a public or internal top-level extension without parameters, type parameters or suspend

  **Qué hacer** · Ajustar la función a la firma de mapper.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0163)
- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` requires resolved receiver and return types

  **Qué hacer** · Resolver ambos tipos en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0164)
- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` must be named `<name>`

  **Qué hacer** · Usar `to` seguido del nombre simple del retorno.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0165)

## Casos de uso

- Error · Casos de uso

  \[Kore\] @UseCase `<X>` must be named \<Base\>UC

  **Qué hacer** · Darle una base y el sufijo `UC`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0166)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` must declare exactly one public operator fun invoke

  **Qué hacer** · Declarar un solo `invoke` público y operador

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0167)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` must declare member `<member>` as private

  **Qué hacer** · Hacer privado el miembro o moverlo fuera del caso de uso

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0168)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` allows at most one invoke parameter whose class is in the same package

  **Qué hacer** · Agrupar los datos propios en un parámetro

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0169)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>`: parameter class `<type>` must be named `<expected name>`

  **Qué hacer** · Usar `<Base>Params` para la clase del mismo paquete

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0170)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>`: result class `<type>` must be named `<expected name>`

  **Qué hacer** · Usar `<Base>Result` también dentro de envoltorios como `Result`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0171)

## Repositorios

- Error · Repositorios

  \[Kore\] @Repository `<X>` must be named \<Base\>RepositoryImpl

  **Qué hacer** · Darle una base y el sufijo `RepositoryImpl`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0172)
- Error · Repositorios

  \[Kore\] @Repository `<X>` must directly implement exactly one `<expected name>` interface

  **Qué hacer** · Implementar directamente una interfaz con el nombre de la clase sin `Impl`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0173)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` belongs on a @Repository implementation

  **Qué hacer** · Mover la anotación a la implementación del repositorio o su función.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0174)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` belongs on a @Repository implementation

  **Qué hacer** · Aplicar la anotación a un parámetro de una sobrescritura del repositorio.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0175)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` belongs on a @Repository implementation

  **Qué hacer** · Aplicar la anotación a una sobrescritura del repositorio.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0176)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` must override a function of `<repository>`

  **Qué hacer** · Aplicar la anotación a una sobrescritura del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0177)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` must override a function of `<repository>`

  **Qué hacer** · Aplicar la anotación a una sobrescritura del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0178)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` must override a function of `<repository>`

  **Qué hacer** · Aplicar la anotación a una sobrescritura del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0179)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` is redundant. The function already bypasses the queue

  **Qué hacer** · Quitar la anotación redundante.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0180)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` requires a queued function

  **Qué hacer** · Usar la anotación en un parámetro de una función en cola.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0181)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` requires a queued function

  **Qué hacer** · Usar la anotación en una función en cola.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0182)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>`(`<p>`) requires a type with structural equality

  **Qué hacer** · Usar un tipo admitido y conservar su igualdad y hash durante la llamada.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0183)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` needs a marker class with a fully qualified name

  **Qué hacer** · Declarar un tipo marcador con nombre calificado.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0184)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>`: functions with `<marker>` share a queue only if they use the same @QueueKey parameters (same count and types in the same order) or none

  **Qué hacer** · Alinear la cantidad y los tipos de las claves en orden.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0185)
- Error · Repositorios

  \[Kore\] @Repository `<X>` needs kore-sync. Apply the Kore plugin or add kore-sync to the classpath. @Concurrent bypasses the queue

  **Qué hacer** · Aplicar el plugin o agregar el artefacto al classpath.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0186)
- Error · Repositorios

  \[Kore\] @Repository `<X>` has a signature Kore cannot reproduce: mark the function with @Concurrent

  **Qué hacer** · Marcar la función con `@Concurrent`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0187)
- Error · Repositorios

  \[Kore\] @Repository `<X>` cannot generate `<type>`: …

  **Qué hacer** · Resolver el conflicto con el nombre del envoltorio generado.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0188)

## Fuentes de datos

- Error · Fuentes de datos

  \[Kore\] The @DataSource annotation `<X>` must end in DS

  **Qué hacer** · Darle a la anotación el sufijo `DS`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0189)
- Error · Fuentes de datos

  \[Kore\] `<X>` has multiple data source annotations: `<annotations>`

  **Qué hacer** · Dejar una

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0190)
- Error · Fuentes de datos

  \[Kore\] Data source `<X>` must end in `<suffix>`

  **Qué hacer** · Terminar el nombre de la clase con el nombre de la anotación

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0191)

## Calificadores de Koin

- Error · Calificadores de Koin

  \[Kore\] @Single: the name cannot be blank. Omit it for an unnamed registration

  **Qué hacer** · Omitir `name` o indicar un nombre con al menos un carácter distinto de un espacio.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0192)
- Error · Calificadores de Koin

  \[Kore\] @Factory: the name cannot be blank. Omit it for an unnamed registration

  **Qué hacer** · Omitir `name` o indicar un nombre con al menos un carácter distinto de un espacio.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0193)
- Error · Calificadores de Koin

  \[Kore\] @HttpClientInstance: the name cannot be blank. Omit it for an unnamed registration

  **Qué hacer** · Omitir `name` para el cliente por defecto o indicar un nombre válido.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0194)
- Error · Calificadores de Koin

  \[Kore\] @Named: the name cannot be blank. Omit it for an unnamed registration

  **Qué hacer** · Quitar `@Named` para pedir la dependencia sin nombre o indicar el nombre del registro.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0195)

## @Single y @Factory

- Error · @Single y @Factory

  \[Kore\] `<registration>`: `<type>` in binds must be a supertype of the class

  **Qué hacer** · Dejar solo supertipos de la clase en `binds`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0196)
- Error · @Single y @Factory

  \[Kore\] `<registration>` must be a top-level function

  **Qué hacer** · Moverla al primer nivel del archivo

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0197)
- Error · @Single y @Factory

  \[Kore\] `<registration>` must be public or internal because the generated Koin module calls it

  **Qué hacer** · Quitar `private`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0198)
- Error · @Single y @Factory

  \[Kore\] @Single `<X>` does not support context parameters

  **Qué hacer** · Declarar las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0199)
- Error · @Single y @Factory

  \[Kore\] @Factory `<X>` does not support context parameters

  **Qué hacer** · Declarar las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0200)
- Error · @Single y @Factory

  \[Kore\] `<registration>` cannot be an extension or generic

  **Qué hacer** · Usar una función común sin parámetros de tipo

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0201)
- Error · @Single y @Factory

  \[Kore\] `<registration>` cannot be suspend because Koin calls it from a non-suspending block

  **Qué hacer** · Quitar `suspend` y hacer el trabajo suspendido después de crear la dependencia

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0202)
- Error · @Single y @Factory

  \[Kore\] `<registration>` does not support binds on a function

  **Qué hacer** · Quitar `binds` y devolver el tipo que se quiere registrar

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0203)
- Error · @Single y @Factory

  \[Kore\] `<registration>` must return a resolved, non-null type other than Unit or Nothing

  **Qué hacer** · Corregir el tipo de retorno

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0204)
- Error · @Single y @Factory

  \[Kore\] `<registration>` is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Qué hacer** · Darle un nombre propio en el paquete

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0205)

## Clases que Kore crea por constructor

- Error · Clases que Kore crea por constructor

  \[Kore\] `<registration>` must be a concrete class

  **Qué hacer** · Declarar una clase que se pueda instanciar

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0206)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registration>` cannot be generic or inner because Koin calls its constructor

  **Qué hacer** · Quitar los parámetros de tipo o mover la clase fuera de la instancia que la contiene

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0207)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registration>` must be public or internal because the generated Koin module instantiates it

  **Qué hacer** · Hacer visibles la clase y las declaraciones que la contienen

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0208)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registration>` needs a primary constructor for Koin to instantiate it

  **Qué hacer** · Declarar un constructor primario

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0209)
- Error · Clases que Kore crea por constructor

  \[Kore\] The constructor of `<registration>` must be public or internal because the generated Koin module calls it

  **Qué hacer** · Darle visibilidad pública o `internal`

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0210)

## Conflictos y duplicados

- Error · Conflictos y duplicados

  \[Kore\] `<X>` has multiple Kore registration annotations: `<annotations>`

  **Qué hacer** · Dejar una anotación de registro

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0211)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` has Kore's `<annotations>` and Koin Annotations' @Single, which would register it twice in Koin

  **Qué hacer** · Quitar el @Single de Koin Annotations

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0212)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` has Kore's `<annotations>` and Koin Annotations' @Factory, which would register it twice in Koin

  **Qué hacer** · Quitar el @Factory de Koin Annotations

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0213)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` has Kore's `<annotations>` and Koin Annotations' @KoinViewModel, which would register it twice in Koin

  **Qué hacer** · Quitar @KoinViewModel. Con @KoreModel se usa el mensaje de la tabla de ViewModels

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0214)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` and `<other declarations>` register `<type>` (`<qualifier>`) in Koin. Only one registration would remain

  **Qué hacer** · Dejar un solo registro o distinguirlos con nombres donde la anotación lo permita

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0215)

## Navegación al arrancar

Al construir el registro, Kore comprueba las claves declaradas directamente en los objetos
`KoreGraph` y las entradas que recibe de los módulos. Revisa estas condiciones si falla el arranque.

| Diagnóstico | Qué hacer |
| --- | --- |
| Falta la implementación de Shell o transición, o una ruta o grafo requiere un guard sin implementación. | Incluye en la app el módulo que registra la clave con `@KoreShell`, `@KoreTransition` o `@KoreGuard`. |
| Hay implementaciones duplicadas de Shell, transición o guard. | Conserva una implementación por clave. Las claves de transición incorporadas ya tienen implementación. |
| Hay rutas o nombres seriales de ruta duplicados. | Registra cada clase de ruta una vez y usa un nombre serial único para cada una. |
| El destino inicial no pertenece al host. | Usa un destino registrado cuyo grafo apunte al host y que esté en la selección de `graphs`, si se indica. |
| Ya hay un controlador montado para el host en este ámbito. | Asigna claves distintas a los hosts hermanos o sepáralos en ámbitos. |

Si el guard del destino inicial lanza una excepción, Kore la reporta a
`UncaughtIntentErrors` y monta el inicio solicitado. Los ciclos de redirects y los redirects
que exceden el límite también se reportan como fallos.

Si una acción usa una ruta o un tipo de resultado fuera de su contrato, `Navigator` lanza
`UndeclaredNavigationException` e identifica la acción y el parámetro de la anotación.

## Plugin de Gradle

| Mensaje | Qué hacer |
| --- | --- |
| Kore (`<project>`) requires Gradle 9.6.0 or later. | Actualizar el wrapper. |
| Kore (`<project>`): the application plugin does not match layer `<layer>`. Declare `kore { app() }` or move the module to `:apps:<name>`. | Declarar `app()` o usar la ruta de una app. |
| Kore (`<project>`): feature(…) requires layer(…) if the path does not identify a layer. | Declarar `layer(...)` o usar una ruta reconocida. |
| Kore (`<project>`): the design system requires KSP. Apply the com.google.devtools.ksp plugin. | Dejar KSP disponible para el launcher Android. |
| The Kore feature name cannot be blank. | Pasar un nombre a `feature(...)`. |

Los diagnósticos de `koreCheckModules` comienzan con `Kore (<project>): <configuration> → <dependency>.`
y añaden una regla y su corrección.

| Regla | Qué hacer |
| --- | --- |
| fixture is only allowed in test configurations. | Mover la dependencia a un source set de test. |
| core cannot depend on feature modules. / navigation cannot depend on feature modules. | Mover el contrato compartido a `core`. |
| fixture can only depend on its own feature’s domain. | Usar el contrato de su propio `domain`. |
| A feature cannot depend on ui or data from another feature. | Depender de su `domain`. |
| domain can only depend on the domain of other features. | Extraer el contrato a un `domain`. |
| data can only depend on domain and core. | Usar un contrato en `domain` o un módulo de `core`. |
| ui can only depend on domain, core, navigation and design. | Declarar el contrato en `domain` y conectarlo en `app`. |
| design can only depend on core and design. | Mover el contrato a `core` o declarar la capa del destino. |
| `<layer>` cannot depend on design. | Usar `design` desde `ui`, `app` o `navigation`. |

Consulta el [grafo de capas](https://docs.keltam.com/kore/es/guides/organization/#dependencias-de-proyecto).
