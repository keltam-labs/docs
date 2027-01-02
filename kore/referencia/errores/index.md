# Errores del procesador

Busca un mensaje de compilación de Kore y consulta cómo corregir el problema.

El procesador de Kore antepone `[Kore]` a los mensajes de error. En este catálogo, los marcadores
entre signos de menor y mayor que, como `<X>`, representan valores de tu código. Si el procesador
encuentra errores, los informa y omite la generación de código para ese módulo.

El catálogo incluye los errores y avisos de [E3 y de compatibilidad de Kotlin](https://docs.keltam.com/kore/es/reference/plugin/#argumentos-nombrados-y-formato).

Busca por anotación, por ejemplo `@QueueKey`, `@RemoteDS` o `@DtoMapper`, o pega una línea del registro de compilación.
KSP emite los mensajes en inglés. El buscador también reconoce los mensajes en español de versiones anteriores.

En `@Single`, `@Factory`, `@HttpClientInstance` y `@Named`, un nombre formado solo por espacios produce
un error de compilación. Para usar el registro sin nombre, omite `name` en el proveedor y `@Named`
en el parámetro. La cadena vacía (`""`) también indica que no hay calificador.

Si un parámetro sin nombre es `List<X>?`, quita el `?`. Koin devuelve una lista vacía cuando
no hay registros. Si una función `@Single` o `@Factory` devuelve `List<X>`, indica
`name = "selected"` y usa `@Named(value = "selected")` en el parámetro que recibe esa lista.

Buscar por mensajeGrupoTodosEstilo de KotlinMocksOpciones y descubrimientoDesign systemViewModelsAccionesNavegaciónIntents serializablesRestricciones de camposClientes HTTP de KtorFuentes remotas HTTPMappers DTOCasos de usoRepositoriosFuentes de datosCalificadores de Koin@Single y @FactoryClases que Kore crea por constructorConflictos y duplicadosSeveridadTodasErroresAvisos

## Estilo de Kotlin

- Error · Estilo de Kotlin

  \[Kore\] E3: name the argument: `<name> = …`

  **Qué hacer** · Escribe el nombre del parámetro o ejecuta `koreNameArguments` y luego `spotlessApply`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0001)
- Error · Estilo de Kotlin

  \[Kore\] The koreNameArguments migration requires Kotlin 2.5.x. Current version: \<version\>.

  **Qué hacer** · Ejecuta `koreNameArguments` con Kotlin 2.5.x.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0002)
- Aviso · Estilo de Kotlin

  \[Kore\] E3 disabled: requires Kotlin 2.5.x, but the project uses \<version\>.

  **Qué hacer** · Usa Kotlin 2.5.x para activar E3 o silencia el aviso con `kore { namedArguments = false }`.

  **Cuándo sale** · Una vez por compilación si algún módulo tiene E3 activo con una versión incompatible de Kotlin, incluida la que integra AGP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0003)

## Mocks

- Aviso · Mocks

  \[Kore\] Mokkery disabled: requires Kotlin 2.5.x, but the project uses \<version\>.

  **Qué hacer** · Usa Kotlin 2.5.x o desactiva los mocks con `kore { mocks = false }`.

  **Cuándo sale** · Una vez por compilación si algún módulo tiene los mocks activos con una versión incompatible de Kotlin.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0004)

## Opciones y descubrimiento

- Error · Opciones y descubrimiento

  \[Kore\] kore.app=false does not allow an @Kore entry point

  **Qué hacer** · Declara el punto de entrada en la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0005)
- Error · Opciones y descubrimiento

  \[Kore\] kore.app=true does not allow an @KoreModule entry point

  **Qué hacer** · Reserva `@KoreModule` para una feature.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0006)
- Error · Opciones y descubrimiento

  \[Kore\] kore.app only accepts true or false

  **Qué hacer** · Usa `true` o `false`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0007)
- Error · Opciones y descubrimiento

  \[Kore\] kore.start only accepts true or false

  **Qué hacer** · Usa `true` o `false`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0008)
- Error · Opciones y descubrimiento

  \[Kore\] An app without @Kore needs kore.package to generate koreModules

  **Qué hacer** · Configura `packageName` en el complemento o pasa `kore.package` a KSP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0009)
- Error · Opciones y descubrimiento

  \[Kore\] This Gradle module uses Kore but has no entry point. Pass kore.moduleId (the com.keltam.kore plugin does this) or declare @KoreModule

  **Qué hacer** · Aplica el complemento de Kore o pasa `kore.moduleId` a KSP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0010)
- Error · Opciones y descubrimiento

  \[Kore\] kore.moduleId cannot be empty

  **Qué hacer** · Usa un ID único que no esté vacío ni contenga solo espacios en blanco.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0011)
- Error · Opciones y descubrimiento

  \[Kore\] Multiple hints have the same id '`<id>`': `<classes>`

  **Qué hacer** · Asigna un ID distinto a cada dependencia.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0012)
- Error · Opciones y descubrimiento

  \[Kore\] Multiple hints have the same class name `<class>`: `<ids>`

  **Qué hacer** · Resuelve la colisión entre clases generadas de las dependencias.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0013)
- Error · Opciones y descubrimiento

  \[Kore\] kore.moduleId '`<id>`' conflicts with the hint for '`<other id>`' (`<class>`)

  **Qué hacer** · Comprueba si se repite el ID o la clase generada y si alguna dependencia ya incluye ese ID.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0014)
- Error · Opciones y descubrimiento

  \[Kore\] kore.exclude lists `<id>`, but its hint was not found

  **Qué hacer** · Corrige el ID o revisa qué dependencias puede ver KSP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0015)
- Error · Opciones y descubrimiento

  \[Kore\] kore.exclude cannot remove `<id>` while `<ids>` remain included: each of these hints includes `<id>`

  **Qué hacer** · Excluye también los módulos cuyas pistas incluyen ese ID o vuelve a compilarlos sin esa dependencia.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0016)

## Design system

- Error · Design system

  \[Kore\] @KoreTheme requires a @Composable function

  **Qué hacer** · Agrega `@Composable` a la función.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0017)
- Error · Design system

  \[Kore\] @KoreTheme requires a top-level function

  **Qué hacer** · Declara la función fuera de clases y objetos.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0018)
- Error · Design system

  \[Kore\] @KoreTheme requires a public function

  **Qué hacer** · Haz pública la función para que otros módulos puedan llamarla.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0019)
- Error · Design system

  \[Kore\] @KoreTheme does not allow a receiver

  **Qué hacer** · Quita el receptor de extensión.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0020)
- Error · Design system

  \[Kore\] @KoreTheme does not allow type parameters

  **Qué hacer** · Quita los parámetros de tipo del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0021)
- Error · Design system

  \[Kore\] @KoreTheme does not support context parameters

  **Qué hacer** · Quita los parámetros de contexto del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0022)
- Error · Design system

  \[Kore\] @KoreTheme is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Qué hacer** · Usa un nombre único para el tema dentro del paquete, aunque las demás funciones no tengan `@KoreTheme`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0023)
- Error · Design system

  \[Kore\] @KoreTheme requires content: @Composable () -\> Unit as the last parameter

  **Qué hacer** · Termina la firma con `content: @Composable () -> Unit`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0024)
- Error · Design system

  \[Kore\] @KoreTheme requires default values before content

  **Qué hacer** · Da un valor por defecto a cada parámetro anterior a `content`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0025)
- Error · Design system

  \[Kore\] Only one @KoreTheme is allowed per module

  **Qué hacer** · Conserva la anotación solo en el tema de la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0026)
- Error · Design system

  \[Kore\] `<file>`:N Reading `MaterialTheme.colorScheme` directly uses the Material theme. Read colors from the design system's theme object.

  **Qué hacer** · Lee `colors` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0027)
- Error · Design system

  \[Kore\] `<file>`:N Reading `MaterialTheme.typography` directly uses the Material theme. Read typography from the design system's theme object.

  **Qué hacer** · Lee `typography` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0028)
- Error · Design system

  \[Kore\] `<file>`:N Reading `MaterialTheme.shapes` directly uses the Material theme. Read shapes from the design system's theme object.

  **Qué hacer** · Lee `shapes` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0029)
- Error · Design system

  \[Kore\] `<file>`:N Color(...) hardcodes a color. Use a color role from `<Prefix>Theme.colors`.

  **Qué hacer** · Elige un color semántico del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0030)
- Error · Design system

  \[Kore\] `<file>`:N Color.`<color>` hardcodes a color. Use a color role from `<Prefix>Theme.colors`.

  **Qué hacer** · Elige un color semántico del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0031)
- Error · Design system

  \[Kore\] `<file>`:N isSystemInDarkTheme() queries the system. Read `<Prefix>Theme.isDark`.

  **Qué hacer** · Consulta `<Prefix>Theme.isDark` para saber si el tema usa el modo oscuro.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0032)
- Error · Design system

  \[Kore\] `<file>`:N `<property>` hardcodes a typography property. Use a role from `<Prefix>Theme.typography`.

  **Qué hacer** · Elige un rol tipográfico de la marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0033)
- Error · Design system

  \[Kore\] `<file>`:N `<shape>`(...) hardcodes a dimension. Use a shape from `<Prefix>Theme.shapes`.

  **Qué hacer** · Elige una forma del tema para el componente.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0034)
- Error · Design system

  \[Kore\] `<file>`:N copy(alpha = …) hardcodes opacity. Use a named Alpha value.

  **Qué hacer** · Define la opacidad con un valor de `Alpha` que tenga nombre.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0035)
- Error · Design system

  \[Kore\] `<file>`:N @OutsideTheme requires a nonblank reason. Explain why this element is outside the theme.

  **Qué hacer** · Agrega el motivo a la excepción.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0036)
- Error · Design system

  \[Kore\] `<file>`:N `<class>` requires @Immutable. Annotate the component's color class.

  **Qué hacer** · Agrega `@Immutable` a la clase.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0037)
- Error · Design system

  \[Kore\] `<file>`:N `<class>` requires object `<object>` with fun colors returning `<class>`. Declare the component's color factory.

  **Qué hacer** · Declara la fábrica con su tipo de retorno exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0038)
- Error · Design system

  \[Kore\] `<file>`:N `<X>` takes `<colors>`. Use the component's own colors, `<class>`.

  **Qué hacer** · Usa la clase de colores del componente.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0039)

## ViewModels

- Error · ViewModels

  \[Kore\] @KoreModel must annotate a class

  **Qué hacer** · Anota la clase del ViewModel con `@KoreModel`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0040)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` must be a concrete class

  **Qué hacer** · Usa una clase concreta. Kore no admite clases `abstract` o `sealed`, interfaces ni declaraciones `object`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0041)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` cannot be generic or inner because Koin calls its constructor

  **Qué hacer** · Quita los parámetros de tipo o mueve la clase `inner` al nivel superior del archivo y quita `inner`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0042)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` must be public or internal because the generated Koin module instantiates it

  **Qué hacer** · Declara el ViewModel y los tipos que lo contienen como públicos o `internal`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0043)
- Error · ViewModels

  \[Kore\] @KoreModel classes `<classes>` generate the same file `<file>`.kt

  **Qué hacer** · Cambia el nombre o el paquete de una de las clases para que los nombres concatenados sean distintos.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0044)
- Error · ViewModels

  \[Kore\] `<X>` has both @KoreModel and @KoinViewModel, which would register it twice in Koin. Remove @KoinViewModel

  **Qué hacer** · Deja solo `@KoreModel`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0045)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` must extend KoreViewModel

  **Qué hacer** · Extiende `KoreViewModel<S, I, E>`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0046)
- Error · ViewModels

  \[Kore\] Could not read the intent (second type argument of KoreViewModel) of `<X>`

  **Qué hacer** · Revisa los imports del tipo `I`. Si falta alguno, KSP puede tener problemas para resolverlo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0047)
- Error · ViewModels

  \[Kore\] Intent `<I>` of `<X>` must be sealed

  **Qué hacer** · Declara el tipo de intent como `sealed interface` o `sealed class`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0048)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` needs a primary constructor for Koin to instantiate it

  **Qué hacer** · Declara un constructor primario.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0049)
- Error · ViewModels

  \[Kore\] The constructor of @KoreModel `<X>` must be public or internal because the generated Koin module calls it

  **Qué hacer** · Declara el constructor como público o `internal`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0050)

## Acciones

- Error · Acciones

  \[Kore\] @Action `<X>` is outside a class annotated with @KoreModel and would never be called

  **Qué hacer** · Mueve la acción al ViewModel o anota el ViewModel con `@KoreModel`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0051)
- Error · Acciones

  \[Kore\] @Action `<X>` must be public (neither internal nor private) because generated code calls it

  **Qué hacer** · Quita el modificador de visibilidad para que la acción sea pública.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0052)
- Error · Acciones

  \[Kore\] @Action `<X>` does not support context parameters

  **Qué hacer** · Inyecta las dependencias en el constructor del ViewModel.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0053)
- Error · Acciones

  \[Kore\] @Action `<X>` cannot be an extension or generic

  **Qué hacer** · Declara la acción como función miembro sin receptor de extensión ni parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0054)
- Error · Acciones

  \[Kore\] @Action `<X>` does not specify an intent

  **Qué hacer** · Indica qué intent maneja la acción con `@Action(Intent::class)`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0055)
- Error · Acciones

  \[Kore\] `<I>` in @Action `<X>` is not an intent of `<Root>`

  **Qué hacer** · Usa intents de la jerarquía sellada del ViewModel.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0056)
- Error · Acciones

  \[Kore\] The parameter of @Action `<X>` must be `<T>`

  **Qué hacer** · Usa el tipo del intent o un supertipo común si la acción maneja varios intents. El parámetro no puede admitir `null`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0057)
- Error · Acciones

  \[Kore\] Intent `<I>` has multiple @Action handlers in `<X>`

  **Qué hacer** · Deja una sola acción para ese intent.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0058)
- Error · Acciones

  \[Kore\] Missing @Action for intent `<I>` in `<X>`

  **Qué hacer** · Agrega una acción para el intent o usa una `@Action` que maneje el tipo sellado que lo contiene.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0059)
- Error · Acciones

  \[Kore\] The @Action for `<I>` would never be called because an @Action on an enclosing sealed type already handles it

  **Qué hacer** · Quita una de las dos acciones.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0060)

## Navegación

- Error · Navegación

  \[Kore\] @KoreScreen requires a @Composable function

  **Qué hacer** · Agrega `@Composable` a la función que registra el destino.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0061)
- Error · Navegación

  \[Kore\] @KoreScreen does not support context parameters

  **Qué hacer** · Obtén el contexto dentro del composable.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0062)
- Error · Navegación

  \[Kore\] @KoreScreen requires an accessible top-level composable without a receiver or type parameters

  **Qué hacer** · Declara una función de nivel superior pública o `internal`, sin receptor ni parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0063)
- Error · Navegación

  \[Kore\] @KoreScreen is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Qué hacer** · Dale a la pantalla un nombre único en el paquete y conserva el sufijo `Screen`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0064)
- Error · Navegación

  \[Kore\] @KoreScreen requires a name of the form `<X>Screen` with a nonempty base

  **Qué hacer** · Usa, por ejemplo, `NotesScreen` para cualquier tipo de destino.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0065)
- Error · Navegación

  \[Kore\] @KoreScreen does not accept KoreViewModel parameters. Kore resolves the ViewModel by name

  **Qué hacer** · Quita el parámetro y usa `Stateful<XViewModel> { … }`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0066)
- Error · Navegación

  \[Kore\] Could not find `<VM>`. Declare the ViewModel in the same package as `<screen>`

  **Qué hacer** · Declara `<X>ViewModel` en el paquete de `<X>Screen`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0067)
- Error · Navegación

  \[Kore\] ViewModel `<VM>` must be accessible from the generated registry

  **Qué hacer** · Usa una clase pública o una clase `internal` del mismo módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0068)
- Error · Navegación

  \[Kore\] `<VM>` must be a concrete, non-generic class extending KoreViewModel

  **Qué hacer** · Declara una subclase concreta sin parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0069)
- Error · Navegación

  \[Kore\] Missing @KoreModel on `<VM>`

  **Qué hacer** · Anota el ViewModel con `@KoreModel`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0070)
- Error · Navegación

  \[Kore\] @KoreScreen parameter `<P>` needs a default value

  **Qué hacer** · Agrega un valor por defecto al parámetro.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0071)
- Error · Navegación

  \[Kore\] The @KoreScreen route must be accessible from the generated registry

  **Qué hacer** · Declara un tipo que el registro pueda referenciar.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0072)
- Error · Navegación

  \[Kore\] @KoreScreen route `<R>` must be @Serializable

  **Qué hacer** · Anota la ruta con `@Serializable` y activa la serialización de Kotlin.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0073)
- Error · Navegación

  \[Kore\] @KoreScreen route `<R>` must be a concrete, non-generic class or an object

  **Qué hacer** · Usa una clase concreta sin parámetros de tipo ni modificador `inner`, o un objeto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0074)
- Error · Navegación

  \[Kore\] The @KoreScreen graph must be an accessible KoreGraph object

  **Qué hacer** · Declara un objeto que extienda `KoreGraph`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0075)
- Error · Navegación

  \[Kore\] Missing deepLink on @KoreScreen. Use deepLink = "\<pattern\>" or KoreScreen.NO\_LINK

  **Qué hacer** · Usa el patrón sugerido, adáptalo o excluye la pantalla con `KoreScreen.NO_LINK`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0076)
- Error · Navegación

  \[Kore\] Invalid deepLink pattern: '\<pattern\>'

  **Qué hacer** · Separa los segmentos literales o los marcadores `{campo}` con `/`. Omite el esquema, el host, los parámetros de consulta y la barra inicial. No repitas campos.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0077)
- Error · Navegación

  \[Kore\] deepLink field '\<field\>' does not exist on the route

  **Qué hacer** · Usa el nombre serial de un campo de la ruta.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0078)
- Error · Navegación

  \[Kore\] The required deepLink field needs a valid serial name for a placeholder

  **Qué hacer** · Elige un nombre serial que puedas usar como `{campo}` en la ruta.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0079)
- Error · Navegación

  \[Kore\] Missing required fields in the deepLink path: \<fields\>. Use deepLink = "\<pattern\>"

  **Qué hacer** · Incluye cada campo obligatorio en la ruta como `{campo}`, también los que llevan `@Required` aunque tengan valor por defecto. Los campos opcionales pueden ir como parámetros de consulta.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0080)
- Error · Navegación

  \[Kore\] @WithTransition is only allowed on Screen destinations

  **Qué hacer** · Aplica la transición a una pantalla.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0081)
- Error · Navegación

  \[Kore\] @InShell and @NoShell cannot be used on the same screen

  **Qué hacer** · Elige una de las dos anotaciones.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0082)
- Error · Navegación

  \[Kore\] @Guarded needs an accessible guard key declared as an object

  **Qué hacer** · Declara un objeto accesible que implemente `KoreGuardKey`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0083)
- Error · Navegación

  \[Kore\] @Guarded repeats key `<X>` on the same screen

  **Qué hacer** · Declara esa clave una vez.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0084)
- Error · Navegación

  \[Kore\] @`<Annotation>` needs an accessible navigation key declared as an object

  **Qué hacer** · Declara una clave visible del tipo que requiere la anotación.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0085)
- Error · Navegación

  \[Kore\] @KoreGuard requires a class that implements Guard

  **Qué hacer** · Implementa `Guard` en una clase que Koin pueda construir.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0086)
- Error · Navegación

  \[Kore\] @KoreShell does not support context parameters

  **Qué hacer** · Obtén el contexto dentro del composable.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0087)
- Error · Navegación

  \[Kore\] @KoreShell requires a top-level @Composable function with content: @Composable () -\> Unit and defaults for all other parameters

  **Qué hacer** · Declara una función `@Composable` de nivel superior con `content: @Composable () -> Unit` y valores por defecto para los demás parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0088)
- Error · Navegación

  \[Kore\] @KoreTransition requires an accessible object that implements NavTransition

  **Qué hacer** · Declara un objeto visible que implemente `NavTransition`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0089)
- Error · Navegación

  \[Kore\] Navigation key `<X>` has multiple implementations: `<implementations>`

  **Qué hacer** · Conserva una implementación por clave y reserva las claves incorporadas.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0090)
- Error · Navegación

  \[Kore\] Missing implementation for navigation key `<X>`

  **Qué hacer** · Registra su implementación e incluye el módulo en la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0091)
- Error · Navegación

  \[Kore\] Route `<R>` is registered more than once: `<modules>`

  **Qué hacer** · Conserva un destino por clase de ruta.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0092)
- Error · Navegación

  \[Kore\] Route serial name '`<X>`' is ambiguous: `<routes>`

  **Qué hacer** · Asigna nombres seriales distintos con `@SerialName`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0093)
- Error · Navegación

  \[Kore\] @Action `<X>` allows only one Navigator

  **Qué hacer** · Declara un único parámetro `Navigator`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0094)
- Error · Navegación

  \[Kore\] The Navigator of @Action `<X>` cannot be nullable

  **Qué hacer** · Declara `Navigator` sin `?`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0095)
- Error · Navegación

  \[Kore\] The Navigator of @Action `<X>` cannot be vararg

  **Qué hacer** · Quita `vararg`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0096)
- Error · Navegación

  \[Kore\] The Navigator of @Action `<X>` must follow the intent

  **Qué hacer** · Coloca `Navigator` al final de la firma, después del intent si lo hay.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0097)
- Error · Navegación

  \[Kore\] @Action `<X>` takes the intent or no argument, with an optional trailing Navigator

  **Qué hacer** · Acepta el intent u omítelo. Si la acción necesita un `Navigator`, decláralo al final.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0098)
- Error · Navegación

  \[Kore\] Type `<T>` for `<argument>` in @Action `<X>` must be accessible from the generated dispatch code

  **Qué hacer** · Haz visible el tipo declarado en `navigatesTo` o `returnsResult`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0099)
- Error · Navegación

  \[Kore\] Route `<R>` in navigatesTo on @Action `<X>` must be @Serializable

  **Qué hacer** · Anota la clase de ruta con `@Serializable`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0100)
- Error · Navegación

  \[Kore\] Generating the shell, transition and guard registry requires kore-navigation

  **Qué hacer** · Agrega `kore-navigation` al módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0101)
- Aviso · Navegación

  \[Kore\] Missing kore-navigation. @KoreScreen appears in the spec without generated destinations.

  **Qué hacer** · Agrega `kore-navigation` al módulo para generar destinos.

  **Cuándo sale** · El módulo declara pantallas, pero no incluye `kore-navigation`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0102)
- Aviso · Navegación

  \[Kore\] The screen's UiState is missing @Serializable. The driver only publishes its shape.

  **Qué hacer** · Anota el estado con `@Serializable` si necesitas ver sus valores en el driver.

  **Cuándo sale** · El módulo incluye `kore-driver` y la pantalla expone un estado sin `@Serializable`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0103)
- Aviso · Navegación

  \[Kore\] The UiEffect is missing @Serializable. The driver only publishes its type.

  **Qué hacer** · Anota el efecto y sus variantes con `@Serializable`.

  **Cuándo sale** · El módulo incluye `kore-driver` y falta la anotación en la raíz o en una variante del efecto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0216)
- Aviso · Navegación

  \[Kore\] UiEffect type `<type>` `<reason>`. The driver only publishes its type.

  **Qué hacer** · Usa una jerarquía sellada con hojas finales, una clase final o un objeto. Quita los parámetros de tipo de la raíz y las hojas. Tanto los tipos como sus contenedores deben ser públicos o `internal` del mismo módulo.

  **Cuándo sale** · La raíz o una hoja es genérica, inaccesible o permite subclases fuera de una jerarquía sellada.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0217)

## Intents serializables

- Aviso · Intents serializables

  \[Kore\] Missing kotlinx-serialization-json in the module of `<root>`. Dispatch by type and JSON is disabled.

  **Qué hacer** · Agrega `kotlinx-serialization-json` al módulo.

  **Cuándo sale** · La raíz y las variantes concretas son serializables, pero falta la dependencia JSON.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0104)
- Aviso · Intents serializables

  \[Kore\] Intent hierarchy `<root>` is partially serializable. Missing @Serializable on `<types>`. Dispatch by type and JSON is disabled.

  **Qué hacer** · Anota la raíz sellada y todas las variantes concretas con `@Serializable`.

  **Cuándo sale** · Solo una parte de la jerarquía requerida está anotada.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0105)
- Aviso · Intents serializables

  \[Kore\] Open polymorphism for `<type>` does not validate the constraints on `<subclass>`

  **Qué hacer** · Usa una jerarquía sellada serializable para validar las variantes.

  **Cuándo sale** · KSP ve una subclase con restricciones en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0106)

## Restricciones de campos

- Error · Restricciones de campos

  \[Kore\] `<field>`: cannot resolve the type of the constrained field

  **Qué hacer** · Corrige el tipo o sus imports.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0107)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @`<Min or Max>` requires a signed integer

  **Qué hacer** · Usa `Byte`, `Short`, `Int` o `Long`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0108)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @Min must be less than or equal to @Max

  **Qué hacer** · Usa un mínimo menor o igual que el máximo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0109)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @`<DecimalMin or DecimalMax>` requires a Float or Double

  **Qué hacer** · Usa `Float` o `Double`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0110)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @`<DecimalMin or DecimalMax>` requires a finite bound

  **Qué hacer** · Usa un valor finito.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0111)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @DecimalMin must be less than or equal to @DecimalMax

  **Qué hacer** · Usa un mínimo menor o igual que el máximo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0112)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @`<Length, Pattern or NotBlank>` requires a String

  **Qué hacer** · Aplica la anotación a un `String`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0113)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @Size requires a list or set

  **Qué hacer** · Aplica la anotación a una lista o a un conjunto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0114)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @`<Length or Size>` requires nonnegative bounds and min ≤ max

  **Qué hacer** · Usa límites no negativos y asegúrate de que `min ≤ max`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0115)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @Pattern requires @Length(max = …) on the same field, for example @Length(max = 100)

  **Qué hacer** · Agrega `@Length(max = …)` al mismo campo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0116)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @Pattern contains an invalid regex or one outside the common subset of Kotlin Regex and ECMA-262

  **Qué hacer** · Corrige la sintaxis y usa el subconjunto admitido.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0117)
- Error · Restricciones de campos

  \[Kore\] `<field>`: @Pattern contains a regex at risk of catastrophic backtracking: a quantified group with nested quantifiers or potentially overlapping alternatives

  **Qué hacer** · Acota la repetición externa o simplifica el grupo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0118)

## Clientes HTTP de Ktor

- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance must annotate a function that returns HttpClient

  **Qué hacer** · Anota la función que crea el cliente.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0119)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` must be a top-level function

  **Qué hacer** · Mueve la función al nivel superior del archivo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0120)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` must be public or internal because the generated Koin module calls it

  **Qué hacer** · Declara la función como pública o `internal`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0121)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` does not support context parameters

  **Qué hacer** · Declara las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0122)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` cannot be an extension or generic

  **Qué hacer** · Quita el receptor y los parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0123)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` cannot be suspend because Koin calls it from a non-suspending block

  **Qué hacer** · Crea el cliente desde una función sin suspensión.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0124)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` must return HttpClient

  **Qué hacer** · Devuelve un `io.ktor.client.HttpClient` no nulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0125)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Qué hacer** · Dale un nombre único en el paquete.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0126)
- Error · Clientes HTTP de Ktor

  \[Kore\] The default HttpClient is declared more than once: …

  **Qué hacer** · Da un nombre a los demás clientes.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0127)
- Error · Clientes HTTP de Ktor

  \[Kore\] The HttpClient named "`<n>`" is declared more than once: …

  **Qué hacer** · Cambia uno de los nombres que enumera el diagnóstico.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0128)

## Fuentes remotas HTTP

- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` needs kore-networking. Enable networking() in the Kore plugin

  **Qué hacer** · Activa `networking()`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0129)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` must be named \<Base\>RemoteDS

  **Qué hacer** · Usa un nombre de interfaz que termine en `RemoteDS` y tenga un prefijo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0130)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires an accessible public or internal interface without type parameters

  **Qué hacer** · Declara una interfaz accesible sin parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0131)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` does not support properties

  **Qué hacer** · Declara operaciones mediante funciones.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0132)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` only supports client on an interface

  **Qué hacer** · Quita `client` de la clase.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0133)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` must be suspend

  **Qué hacer** · Declara la función con `suspend`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0134)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires an accessible function without a receiver, type parameters or context parameters

  **Qué hacer** · Usa una función accesible sin receptor, parámetros de tipo ni parámetros de contexto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0135)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires exactly one HTTP method annotation

  **Qué hacer** · Elige un método HTTP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0136)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` must return NetworkOutput\<T\>

  **Qué hacer** · Usa `NetworkOutput<T>` o `Output<T, NetworkError>`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0137)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires named parameters

  **Qué hacer** · Declara los nombres de los parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0138)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` parameter `<p>` requires exactly one HTTP parameter annotation

  **Qué hacer** · Elige una sola anotación entre `@Path`, `@Query`, `@Header`, `@Body`, `@RequestConfig` y `@Url`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0139)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` cannot resolve the type of `<p>`

  **Qué hacer** · Resuelve el tipo del parámetro en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0140)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` parameter `<p>` cannot be vararg

  **Qué hacer** · Quita `vararg`. Para enviar varios valores con `@Query`, usa un `Iterable`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0141)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Path requires a non-null parameter

  **Qué hacer** · Usa un tipo que no admita `null` para el parámetro de ruta.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0142)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Url requires a non-null String or Url

  **Qué hacer** · Usa un `String` o un `Url` que no admita `null` para la URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0143)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Header has an invalid name: `<name>`

  **Qué hacer** · Usa un nombre de cabecera HTTP válido.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0144)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` allows only one @Url

  **Qué hacer** · Conserva un parámetro de URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0145)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Url requires an empty path

  **Qué hacer** · Omite la ruta del método HTTP.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0146)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` an empty path requires @Url

  **Qué hacer** · Declara una ruta relativa o una URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0147)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires a path relative to the base URL without a leading /

  **Qué hacer** · Usa una ruta como `notes/{id}`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0148)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires a relative HTTP path with {name} placeholders

  **Qué hacer** · Mueve la URL completa a `@Url` y los parámetros de consulta a `@Query`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0149)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` repeats a @Path name

  **Qué hacer** · Usa un parámetro por marcador.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0150)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` has placeholders without @Path: …

  **Qué hacer** · Agrega el parámetro que reemplaza cada marcador.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0151)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` has @Path parameters without placeholders: …

  **Qué hacer** · Agrega los marcadores a la ruta o ajusta los parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0152)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` allows only one @Body

  **Qué hacer** · Agrupa los campos del cuerpo en un DTO.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0153)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Get does not support @Body

  **Qué hacer** · Usa parámetros de consulta o un método que admita cuerpo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0154)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Delete does not support @Body

  **Qué hacer** · Usa parámetros de ruta o un método que admita cuerpo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0155)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` allows only one @RequestConfig

  **Qué hacer** · Reúne los ajustes en un solo bloque.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0218)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @RequestConfig requires HttpRequestBuilder.() -\> Unit

  **Qué hacer** · Usa `HttpRequestBuilder.() -> Unit` o su forma anulable.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0219)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` has a malformed @Headers entry: `<header>`. Use "Name: value"

  **Qué hacer** · Ajusta el formato y el nombre de la cabecera fija.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0156)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires a serializable @Body. Declare @DtoMapper fun … with a serializable return type

  **Qué hacer** · Usa un tipo serializable o convierte el cuerpo con un mapeador de DTO.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0157)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requires a serializable response. Declare @DtoMapper fun … with a serializable receiver

  **Qué hacer** · Usa un tipo serializable o convierte la respuesta con un mapeador de DTO.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0158)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` has an ambiguous response @DtoMapper: …

  **Qué hacer** · Conserva un mapeador para ese retorno exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0159)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` has an ambiguous request body @DtoMapper: …

  **Qué hacer** · Conserva un mapeador para ese receptor exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0160)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requests the default HttpClient (from `<id>`), but neither the app nor its features declare it with @HttpClientInstance

  **Qué hacer** · Registra el cliente por defecto o selecciona un cliente con nombre.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0161)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requests the HttpClient named "`<n>`" (from `<id>`), but neither the app nor its features declare it with @HttpClientInstance

  **Qué hacer** · Registra el cliente solicitado en un módulo que cargue la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0162)

## Mappers DTO

- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` must be a public or internal top-level extension without parameters, type parameters or suspend

  **Qué hacer** · Declara una extensión de nivel superior pública o `internal`, sin parámetros de valor, de tipo ni de contexto y sin `suspend`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0163)
- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` requires resolved receiver and return types

  **Qué hacer** · Resuelve ambos tipos en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0164)
- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` must be named `<name>`

  **Qué hacer** · Usa `to` seguido del nombre simple del tipo de retorno.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0165)

## Casos de uso

- Error · Casos de uso

  \[Kore\] @UseCase `<X>` must be named \<Base\>UC

  **Qué hacer** · Elige un nombre base y agrega el sufijo `UC`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0166)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` must declare exactly one public operator fun invoke

  **Qué hacer** · Declara un único `operator fun invoke` público.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0167)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` must declare member `<member>` as private

  **Qué hacer** · Haz que el miembro sea privado o muévelo fuera del caso de uso.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0168)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` allows at most one invoke parameter whose class is in the same package

  **Qué hacer** · Agrupa en un solo parámetro de `invoke` los valores cuyos tipos pertenecen al paquete del caso de uso.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0169)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>`: parameter class `<type>` must be named `<expected name>`

  **Qué hacer** · Usa `<Base>Params` para una clase que declares en el mismo paquete, fuera del caso de uso.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0170)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>`: result class `<type>` must be named `<expected name>`

  **Qué hacer** · Si declaras el tipo de resultado en el mismo paquete y fuera del caso de uso, llámalo `<Base>Result`, aunque lo uses dentro de `Result`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0171)

## Repositorios

- Error · Repositorios

  \[Kore\] @Repository `<X>` must be named \<Base\>RepositoryImpl

  **Qué hacer** · Elige un nombre base y agrega el sufijo `RepositoryImpl`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0172)
- Error · Repositorios

  \[Kore\] @Repository `<X>` must directly implement exactly one `<expected name>` interface

  **Qué hacer** · Implementa directamente una interfaz con el nombre de la clase sin `Impl`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0173)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` belongs on a @Repository implementation

  **Qué hacer** · Mueve la anotación a la clase con `@Repository` o a la función que sobrescribe.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0174)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` belongs on a @Repository implementation

  **Qué hacer** · Anota un parámetro de la función que implementa el contrato del repositorio.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0175)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` belongs on a @Repository implementation

  **Qué hacer** · Anota la función que sobrescribes en la implementación del repositorio.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0176)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` must override a function of `<repository>`

  **Qué hacer** · Anota la función que sobrescribes en la implementación del repositorio.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0177)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` must override a function of `<repository>`

  **Qué hacer** · Anota un parámetro de una función que sobrescriba la del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0178)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` must override a function of `<repository>`

  **Qué hacer** · Anota la función que sobrescribes en la implementación del repositorio.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0179)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` is redundant. The function already bypasses the queue

  **Qué hacer** · Quita la anotación redundante.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0180)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` requires a queued function

  **Qué hacer** · Usa la anotación en un parámetro de una función en cola.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0181)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` requires a queued function

  **Qué hacer** · Usa la anotación en una función en cola.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0182)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>`(`<p>`) requires a type with structural equality

  **Qué hacer** · Elige un tipo admitido y mantén estables la igualdad y el código hash durante la espera y la ejecución.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0183)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` needs a marker class with a fully qualified name

  **Qué hacer** · Declara un tipo marcador con nombre calificado.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0184)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>`: functions with `<marker>` share a queue only if they use the same @QueueKey parameters (same count and types in the same order) or none

  **Qué hacer** · Usa la misma cantidad de claves y los mismos tipos en el mismo orden.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0185)
- Error · Repositorios

  \[Kore\] @Repository `<X>` needs kore-sync. Apply the Kore plugin or add kore-sync to the classpath. @Concurrent bypasses the queue

  **Qué hacer** · Aplica el complemento de Kore o agrega `kore-sync` al classpath.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0186)
- Error · Repositorios

  \[Kore\] @Repository `<X>` has a signature Kore cannot reproduce: mark the function with @Concurrent

  **Qué hacer** · Marca la función con `@Concurrent`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0187)
- Error · Repositorios

  \[Kore\] @Repository `<X>` cannot generate `<type>`: …

  **Qué hacer** · Resuelve el conflicto con el nombre del envoltorio generado.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0188)

## Fuentes de datos

- Error · Fuentes de datos

  \[Kore\] The @DataSource annotation `<X>` must end in DS

  **Qué hacer** · Dale a la anotación el sufijo `DS`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0189)
- Error · Fuentes de datos

  \[Kore\] `<X>` has multiple data source annotations: `<annotations>`

  **Qué hacer** · Deja una sola anotación de fuente de datos.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0190)
- Error · Fuentes de datos

  \[Kore\] Data source `<X>` must end in `<suffix>`

  **Qué hacer** · Termina el nombre de la clase con el nombre de la anotación.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0191)

## Calificadores de Koin

- Error · Calificadores de Koin

  \[Kore\] @Single: the name cannot be blank. Omit it for an unnamed registration

  **Qué hacer** · Omite `name` o indica un nombre con al menos un carácter distinto de un espacio.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0192)
- Error · Calificadores de Koin

  \[Kore\] @Factory: the name cannot be blank. Omit it for an unnamed registration

  **Qué hacer** · Omite `name` o indica un nombre con al menos un carácter distinto de un espacio.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0193)
- Error · Calificadores de Koin

  \[Kore\] @HttpClientInstance: the name cannot be blank. Omit it for an unnamed registration

  **Qué hacer** · Omite `name` para el cliente por defecto o indica un nombre válido.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0194)
- Error · Calificadores de Koin

  \[Kore\] @Named: the name cannot be blank. Omit it for an unnamed registration

  **Qué hacer** · Quita `@Named` para pedir la dependencia sin nombre o indica el nombre del registro.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0195)

## @Single y @Factory

- Error · @Single y @Factory

  \[Kore\] `<registration>`: `<type>` in binds must be a supertype of the class

  **Qué hacer** · Deja solo supertipos de la clase en `binds`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0196)
- Error · @Single y @Factory

  \[Kore\] `<registration>` must be a top-level function

  **Qué hacer** · Mueve la función al nivel superior del archivo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0197)
- Error · @Single y @Factory

  \[Kore\] `<registration>` must be public or internal because the generated Koin module calls it

  **Qué hacer** · Declara la función como pública o `internal`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0198)
- Error · @Single y @Factory

  \[Kore\] @Single `<X>` does not support context parameters

  **Qué hacer** · Declara las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0199)
- Error · @Single y @Factory

  \[Kore\] @Factory `<X>` does not support context parameters

  **Qué hacer** · Declara las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0200)
- Error · @Single y @Factory

  \[Kore\] `<registration>` cannot be an extension or generic

  **Qué hacer** · Quita el receptor de extensión y los parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0201)
- Error · @Single y @Factory

  \[Kore\] `<registration>` cannot be suspend because Koin calls it from a non-suspending block

  **Qué hacer** · Quita `suspend` y ejecuta las operaciones que puedan suspenderse después de crear la dependencia.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0202)
- Error · @Single y @Factory

  \[Kore\] Parameter `<name>` cannot be nullable because getAll() always returns a list. Use List\<X\>

  **Qué hacer** · Declara `List<X>` sin `?`. Si no hay registros, la lista llega vacía.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0220)
- Error · @Single y @Factory

  \[Kore\] `<registration>` must specify a name to register a List. Use @Named to inject it

  **Qué hacer** · Usa `@Single(name = "selected")` o `@Factory(name = "selected")` y pide la lista con `@Named(value = "selected")`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0221)
- Error · @Single y @Factory

  \[Kore\] `<registration>` does not support binds on a function

  **Qué hacer** · Quita `binds` y devuelve el tipo que quieras registrar.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0203)
- Error · @Single y @Factory

  \[Kore\] `<registration>` must return a resolved, non-null type other than Unit or Nothing

  **Qué hacer** · Devuelve un tipo que KSP pueda resolver, que no admita `null` y que sea distinto de `Unit` y `Nothing`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0204)
- Error · @Single y @Factory

  \[Kore\] `<registration>` is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Qué hacer** · Dale un nombre propio en el paquete.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0205)

## Clases que Kore crea por constructor

- Error · Clases que Kore crea por constructor

  \[Kore\] `<registration>` must be a concrete class

  **Qué hacer** · Declara una clase que se pueda instanciar.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0206)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registration>` cannot be generic or inner because Koin calls its constructor

  **Qué hacer** · Quita los parámetros de tipo o mueve la clase `inner` al nivel superior y quita `inner`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0207)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registration>` must be public or internal because the generated Koin module instantiates it

  **Qué hacer** · Declara la clase y los tipos que la contienen como públicos o `internal`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0208)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registration>` needs a primary constructor for Koin to instantiate it

  **Qué hacer** · Declara un constructor primario.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0209)
- Error · Clases que Kore crea por constructor

  \[Kore\] The constructor of `<registration>` must be public or internal because the generated Koin module calls it

  **Qué hacer** · Declara el constructor como público o `internal`.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0210)

## Conflictos y duplicados

- Error · Conflictos y duplicados

  \[Kore\] `<X>` has multiple Kore registration annotations: `<annotations>`

  **Qué hacer** · Deja una anotación de registro.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0211)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` has Kore's `<annotations>` and Koin Annotations' @Single, which would register it twice in Koin

  **Qué hacer** · Quita la anotación `@Single` de Koin Annotations.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0212)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` has Kore's `<annotations>` and Koin Annotations' @Factory, which would register it twice in Koin

  **Qué hacer** · Quita la anotación `@Factory` de Koin Annotations.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0213)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` has Kore's `<annotations>` and Koin Annotations' @KoinViewModel, which would register it twice in Koin

  **Qué hacer** · Quita `@KoinViewModel`. Si la clase tiene `@KoreModel`, consulta el mensaje de la tabla de ViewModels.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0214)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` and `<other declarations>` register `<type>` (`<qualifier>`) in Koin. Only one registration would remain

  **Qué hacer** · Conserva un solo registro o asigna nombres distintos si la anotación lo permite.

  [Enlace al mensaje](https://docs.keltam.com/kore/es/reference/errors/#kore-d0215)

## Navegación al arrancar

Al construir el registro, Kore comprueba las claves declaradas directamente en los objetos
`KoreGraph` y las entradas que recibe de los módulos. Revisa estas condiciones si falla el arranque.

| Diagnóstico | Qué hacer |
| --- | --- |
| Falta la implementación de una shell, de una transición o de un guard que exige una ruta o un grafo. | Incluye en la app el módulo que registra la clave con `@KoreShell`, `@KoreTransition` o `@KoreGuard`. |
| Hay implementaciones duplicadas de shell, transición o guard. | Conserva una implementación por clave. Kore incluye las implementaciones de las transiciones integradas. |
| Hay rutas o nombres seriales de ruta duplicados. | Registra cada clase de ruta una vez y usa un nombre serial único para cada una. |
| El destino inicial no pertenece al host. | Elige un destino registrado cuyo grafo apunte al host. Si defines `graphs`, incluye ese grafo. |
| El host tiene un controlador activo en este ámbito. | Asigna claves distintas a los hosts hermanos o sepáralos en ámbitos. |

Si un guard lanza una excepción durante el arranque, Kore la comunica a `UncaughtIntentErrors`
y abre el destino inicial que pediste. Si la excepción es `CancellationException`, Kore la propaga
a quien hizo la llamada. También informa de ciclos de redirección, redirecciones a destinos sin
registrar y cadenas que recorren más de 32 rutas, incluida la inicial.

Si una acción usa una ruta o un tipo de resultado fuera de su contrato, `Navigator` lanza
`UndeclaredNavigationException` e identifica la acción y el parámetro de la anotación.

## Plugin de Gradle

| Mensaje o fragmento | Qué hacer |
| --- | --- |
| Kore (`<project>`) requires Gradle 9.6.0 or later. | Actualiza el wrapper de Gradle. |
| Kore (`<project>`): the application plugin does not match layer `<layer>`. Declare `kore { app() }` or move the module to `:apps:<name>`. | Declara `app()` o usa la ruta de una app. |
| Kore (`<project>`): feature(…) requires layer(…) if the path does not identify a layer. | Declara `layer(...)` o usa una ruta reconocida. Este aviso indica que Kore omite la comprobación de módulos en ese proyecto. |
| Kore (`<project>`): shared() requires a Domain, Data or Ui layer. | Usa `shared()` solo con una de esas capas, inferida o declarada. Kore avisa e ignora la marca. |
| Kore (`<project>`): the design system requires KSP. Apply the com.google.devtools.ksp plugin. | Aplica KSP en el módulo de inicio de Android. |
| The Kore feature name cannot be blank. | Pasa un nombre a `feature(...)`. |

Los diagnósticos de `koreCheckModules` comienzan con `Kore (<project>): <configuration> → <dependency>.`
y añaden una regla y su corrección.

| Regla | Qué hacer |
| --- | --- |
| fixture is only allowed in test configurations. | Mueve la dependencia a un conjunto de fuentes de prueba. |
| core cannot depend on feature modules. / navigation cannot depend on feature modules. | Mueve el contrato compartido a `core`. |
| fixture can only depend on its own feature’s domain. | Usa el contrato de `domain` de la misma feature. |
| A feature cannot depend on ui or data from another feature. | Usa el módulo `domain` de la otra feature como dependencia. Si las capas coinciden y todas las features comparten el destino, declara `kore { shared() }` en él. |
| domain can only depend on the domain of other features. | Extrae el contrato a un módulo `domain`. |
| data can only depend on domain, core and shared data. | Usa un contrato en `domain` o un módulo de `core`. |
| ui can only depend on domain, core, navigation, design and shared ui. | Declara el contrato en `domain` y conéctalo en `app`. |
| design can only depend on core and design. | Mueve el contrato a `core` o declara la capa del módulo de destino. |
| `<layer>` cannot depend on design. | Usa `design` desde `ui`, `app` o `navigation`. |

Consulta el [grafo de capas](https://docs.keltam.com/kore/es/guides/organization/#dependencias-de-proyecto).
