# Processor errors

Find Kore compiler messages and learn how to fix each issue.

The Kore processor prefixes its error messages with `[Kore]`. In this catalog, placeholders such as
`<X>` stand for values from your code. If the processor finds errors, it reports them and skips code
generation for that module.

The catalog includes errors and warnings about [E3 and Kotlin compatibility](https://docs.keltam.com/kore/reference/plugin/#named-arguments-and-formatting).

Search by annotation, such as `@QueueKey`, `@RemoteDS` or `@DtoMapper`, or paste a line from the build.
KSP emits messages in English. The search also recognizes Spanish messages from earlier versions.

In `@Single`, `@Factory`, `@HttpClientInstance` and `@Named`, a name consisting only of whitespace causes
a compile-time error. To use the unnamed registration, omit `name` on the provider and `@Named` on the
parameter. An empty string (`""`) also means there is no qualifier.

If an unnamed parameter is `List<X>?`, remove the `?`. Koin returns an empty list when
there are no registrations. If a `@Single` or `@Factory` function returns `List<X>`, set
`name = "selected"` and use `@Named(value = "selected")` on the parameter that receives that list.

Search by messageGroupAllKotlin styleMocksOptions and discoveryDesign systemViewModelsActionsNavigationSerializable intentsField constraintsKtor HTTP clientsHTTP remote data sourcesDTO mappersUse casesRepositoriesData sourcesKoin qualifiers@Single and @FactoryClasses Kore instantiates through constructorsConflicts and duplicatesSeverityAllErrorsWarnings

## Kotlin style

- Error · Kotlin style

  \[Kore\] E3: name the argument: `<name> = …`

  **Fix** · Write the parameter name or run `koreNameArguments` followed by `spotlessApply`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0001)
- Error · Kotlin style

  \[Kore\] The koreNameArguments migration requires Kotlin 2.5.x. Current version: \<version\>.

  **Fix** · Run `koreNameArguments` with Kotlin 2.5.x.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0002)
- Warning · Kotlin style

  \[Kore\] E3 disabled: requires Kotlin 2.5.x, but the project uses \<version\>.

  **Fix** · Use Kotlin 2.5.x to enable E3 or silence the warning with `kore { namedArguments = false }`.

  **When it appears** · Once per build if a module requests E3 with a different Kotlin version, including AGP's built-in Kotlin.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0003)

## Mocks

- Warning · Mocks

  \[Kore\] Mokkery disabled: requires Kotlin 2.5.x, but the project uses \<version\>.

  **Fix** · Use Kotlin 2.5.x or disable mocks with `kore { mocks = false }`.

  **When it appears** · Once per build if mocks are requested with a different Kotlin version.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0004)

## Options and discovery

- Error · Options and discovery

  \[Kore\] kore.app=false does not allow an @Kore entry point

  **Fix** · Declare the entry point in the app.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0005)
- Error · Options and discovery

  \[Kore\] kore.app=true does not allow an @KoreModule entry point

  **Fix** · Reserve `@KoreModule` for a feature module.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0006)
- Error · Options and discovery

  \[Kore\] kore.app only accepts true or false

  **Fix** · Use `true` or `false`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0007)
- Error · Options and discovery

  \[Kore\] kore.start only accepts true or false

  **Fix** · Use `true` or `false`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0008)
- Error · Options and discovery

  \[Kore\] An app without @Kore needs kore.package to generate koreModules

  **Fix** · Configure `packageName` in the plugin or pass `kore.package` to KSP.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0009)
- Error · Options and discovery

  \[Kore\] This Gradle module uses Kore but has no entry point. Pass kore.moduleId (the com.keltam.kore plugin does this) or declare @KoreModule

  **Fix** · Apply the Kore plugin or pass `kore.moduleId` to KSP.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0010)
- Error · Options and discovery

  \[Kore\] kore.moduleId cannot be empty

  **Fix** · Use a unique ID with at least one non-whitespace character.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0011)
- Error · Options and discovery

  \[Kore\] Multiple hints have the same id '`<id>`': `<classes>`

  **Fix** · Give each dependency a unique ID.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0012)
- Error · Options and discovery

  \[Kore\] Multiple hints have the same class name `<class>`: `<ids>`

  **Fix** · Resolve the name collision between generated dependency classes.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0013)
- Error · Options and discovery

  \[Kore\] kore.moduleId '`<id>`' conflicts with the hint for '`<other id>`' (`<class>`)

  **Fix** · Check for duplicate IDs or generated class names. A dependency may already include this ID.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0014)
- Error · Options and discovery

  \[Kore\] kore.exclude lists `<id>`, but its hint was not found

  **Fix** · Check the ID and make sure KSP can see the dependency.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0015)
- Error · Options and discovery

  \[Kore\] kore.exclude cannot remove `<id>` while `<ids>` remain included: each of these hints includes `<id>`

  **Fix** · Exclude the modules whose hints include that ID, or recompile them without that dependency.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0016)

## Design system

- Error · Design system

  \[Kore\] @KoreTheme requires a @Composable function

  **Fix** · Annotate the function with `@Composable`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0017)
- Error · Design system

  \[Kore\] @KoreTheme requires a top-level function

  **Fix** · Declare the function outside classes and objects.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0018)
- Error · Design system

  \[Kore\] @KoreTheme requires a public function

  **Fix** · Make the function public so other modules can call it.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0019)
- Error · Design system

  \[Kore\] @KoreTheme does not allow a receiver

  **Fix** · Remove the extension receiver.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0020)
- Error · Design system

  \[Kore\] @KoreTheme does not allow type parameters

  **Fix** · Remove the theme's type parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0021)
- Error · Design system

  \[Kore\] @KoreTheme does not support context parameters

  **Fix** · Remove the theme's context parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0022)
- Error · Design system

  \[Kore\] @KoreTheme is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Fix** · Give the theme a unique name in its package, even if the other functions lack `@KoreTheme`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0023)
- Error · Design system

  \[Kore\] @KoreTheme requires content: @Composable () -\> Unit as the last parameter

  **Fix** · End the signature with `content: @Composable () -> Unit`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0024)
- Error · Design system

  \[Kore\] @KoreTheme requires default values before content

  **Fix** · Give each parameter before `content` a default value.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0025)
- Error · Design system

  \[Kore\] Only one @KoreTheme is allowed per module

  **Fix** · Keep the annotation only on the app theme.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0026)
- Error · Design system

  \[Kore\] `<file>`:N Reading `MaterialTheme.colorScheme` directly uses the Material theme. Read colors from the design system's theme object.

  **Fix** · Read `colors` from the brand theme.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0027)
- Error · Design system

  \[Kore\] `<file>`:N Reading `MaterialTheme.typography` directly uses the Material theme. Read typography from the design system's theme object.

  **Fix** · Read `typography` from the brand theme.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0028)
- Error · Design system

  \[Kore\] `<file>`:N Reading `MaterialTheme.shapes` directly uses the Material theme. Read shapes from the design system's theme object.

  **Fix** · Read `shapes` from the brand theme.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0029)
- Error · Design system

  \[Kore\] `<file>`:N Color(...) hardcodes a color. Use a color role from `<Prefix>Theme.colors`.

  **Fix** · Choose a semantic color from the theme.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0030)
- Error · Design system

  \[Kore\] `<file>`:N Color.`<color>` hardcodes a color. Use a color role from `<Prefix>Theme.colors`.

  **Fix** · Choose a semantic color from the theme.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0031)
- Error · Design system

  \[Kore\] `<file>`:N isSystemInDarkTheme() queries the system. Read `<Prefix>Theme.isDark`.

  **Fix** · Read the theme's effective dark mode setting.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0032)
- Error · Design system

  \[Kore\] `<file>`:N `<property>` hardcodes a typography property. Use a role from `<Prefix>Theme.typography`.

  **Fix** · Choose a typography role from the brand theme.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0033)
- Error · Design system

  \[Kore\] `<file>`:N `<shape>`(...) hardcodes a dimension. Use a shape from `<Prefix>Theme.shapes`.

  **Fix** · Choose a named shape for the component.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0034)
- Error · Design system

  \[Kore\] `<file>`:N copy(alpha = …) hardcodes opacity. Use a named Alpha value.

  **Fix** · Move the opacity into an `Alpha` value.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0035)
- Error · Design system

  \[Kore\] `<file>`:N @OutsideTheme requires a nonblank reason. Explain why this element is outside the theme.

  **Fix** · Add a reason for the exception.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0036)
- Error · Design system

  \[Kore\] `<file>`:N `<class>` requires @Immutable. Annotate the component's color class.

  **Fix** · Annotate the class with `@Immutable`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0037)
- Error · Design system

  \[Kore\] `<file>`:N `<class>` requires object `<object>` with fun colors returning `<class>`. Declare the component's color factory.

  **Fix** · Declare the factory with the exact return type.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0038)
- Error · Design system

  \[Kore\] `<file>`:N `<X>` takes `<colors>`. Use the component's own colors, `<class>`.

  **Fix** · Use the component's color class.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0039)

## ViewModels

- Error · ViewModels

  \[Kore\] @KoreModel must annotate a class

  **Fix** · Annotate the view model class.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0040)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` must be a concrete class

  **Fix** · Use a concrete class. Abstract and sealed classes, interfaces and objects are unsupported.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0041)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` cannot be generic or inner because Koin calls its constructor

  **Fix** · Remove the type parameters or move the inner class to the top level and drop `inner`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0042)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` must be public or internal because the generated Koin module instantiates it

  **Fix** · Make the view model and all enclosing declarations public or `internal`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0043)
- Error · ViewModels

  \[Kore\] @KoreModel classes `<classes>` generate the same file `<file>`.kt

  **Fix** · Rename a class or move it to another package to distinguish the concatenated names.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0044)
- Error · ViewModels

  \[Kore\] `<X>` has both @KoreModel and @KoinViewModel, which would register it twice in Koin. Remove @KoinViewModel

  **Fix** · Keep only `@KoreModel`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0045)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` must extend KoreViewModel

  **Fix** · Extend `KoreViewModel<S, I, E>`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0046)
- Error · ViewModels

  \[Kore\] Could not read the intent (second type argument of KoreViewModel) of `<X>`

  **Fix** · Check for missing imports that prevent type `I` from resolving.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0047)
- Error · ViewModels

  \[Kore\] Intent `<I>` of `<X>` must be sealed

  **Fix** · Declare a `sealed interface` or `sealed class`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0048)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` needs a primary constructor for Koin to instantiate it

  **Fix** · Declare a primary constructor.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0049)
- Error · ViewModels

  \[Kore\] The constructor of @KoreModel `<X>` must be public or internal because the generated Koin module calls it

  **Fix** · Make the constructor public or `internal`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0050)

## Actions

- Error · Actions

  \[Kore\] @Action `<X>` is outside a class annotated with @KoreModel and would never be called

  **Fix** · Move the action into the view model or annotate the view model with `@KoreModel`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0051)
- Error · Actions

  \[Kore\] @Action `<X>` must be public (neither internal nor private) because generated code calls it

  **Fix** · Remove the visibility modifier.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0052)
- Error · Actions

  \[Kore\] @Action `<X>` does not support context parameters

  **Fix** · Inject dependencies through the view model constructor.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0053)
- Error · Actions

  \[Kore\] @Action `<X>` cannot be an extension or generic

  **Fix** · Declare a member function without an extension receiver or type parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0054)
- Error · Actions

  \[Kore\] @Action `<X>` does not specify an intent

  **Fix** · Specify an intent with `@Action(Intent::class)`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0055)
- Error · Actions

  \[Kore\] `<I>` in @Action `<X>` is not an intent of `<Root>`

  **Fix** · Specify intents from the view model's sealed hierarchy.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0056)
- Error · Actions

  \[Kore\] The parameter of @Action `<X>` must be `<T>`

  **Fix** · Use a non-null intent type or a non-null common supertype for multiple intents.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0057)
- Error · Actions

  \[Kore\] Intent `<I>` has multiple @Action handlers in `<X>`

  **Fix** · Keep one handler.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0058)
- Error · Actions

  \[Kore\] Missing @Action for intent `<I>` in `<X>`

  **Fix** · Add an action or handle the intent with an `@Action` on an enclosing sealed type.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0059)
- Error · Actions

  \[Kore\] The @Action for `<I>` would never be called because an @Action on an enclosing sealed type already handles it

  **Fix** · Remove one of the two actions.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0060)

## Navigation

- Error · Navigation

  \[Kore\] @KoreScreen requires a @Composable function

  **Fix** · Annotate the destination function with `@Composable`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0061)
- Error · Navigation

  \[Kore\] @KoreScreen does not support context parameters

  **Fix** · Obtain the context inside the composable.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0062)
- Error · Navigation

  \[Kore\] @KoreScreen requires an accessible top-level composable without a receiver or type parameters

  **Fix** · Declare a public or `internal` top-level function without a receiver or type parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0063)
- Error · Navigation

  \[Kore\] @KoreScreen is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Fix** · Give the screen a unique name in the package and retain the `Screen` suffix.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0064)
- Error · Navigation

  \[Kore\] @KoreScreen requires a name of the form `<X>Screen` with a nonempty base

  **Fix** · Use a name such as `NotesScreen` for any destination kind.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0065)
- Error · Navigation

  \[Kore\] @KoreScreen does not accept KoreViewModel parameters. Kore resolves the ViewModel by name

  **Fix** · Remove the parameter and use `Stateful<XViewModel> { … }`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0066)
- Error · Navigation

  \[Kore\] Could not find `<VM>`. Declare the ViewModel in the same package as `<screen>`

  **Fix** · Declare `<X>ViewModel` in the same package as `<X>Screen`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0067)
- Error · Navigation

  \[Kore\] ViewModel `<VM>` must be accessible from the generated registry

  **Fix** · Use a public class or an `internal` class in the same module.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0068)
- Error · Navigation

  \[Kore\] `<VM>` must be a concrete, non-generic class extending KoreViewModel

  **Fix** · Declare a concrete subclass without type parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0069)
- Error · Navigation

  \[Kore\] Missing @KoreModel on `<VM>`

  **Fix** · Annotate the view model with `@KoreModel`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0070)
- Error · Navigation

  \[Kore\] @KoreScreen parameter `<P>` needs a default value

  **Fix** · Add a default value for the parameter.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0071)
- Error · Navigation

  \[Kore\] The @KoreScreen route must be accessible from the generated registry

  **Fix** · Declare a type the registry can reference.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0072)
- Error · Navigation

  \[Kore\] @KoreScreen route `<R>` must be @Serializable

  **Fix** · Annotate the route with `@Serializable` and enable Kotlin serialization.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0073)
- Error · Navigation

  \[Kore\] @KoreScreen route `<R>` must be a concrete, non-generic class or an object

  **Fix** · Use an object or a concrete class without type parameters or the `inner` modifier.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0074)
- Error · Navigation

  \[Kore\] The @KoreScreen graph must be an accessible KoreGraph object

  **Fix** · Declare an object extending `KoreGraph`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0075)
- Error · Navigation

  \[Kore\] Missing deepLink on @KoreScreen. Use deepLink = "\<pattern\>" or KoreScreen.NO\_LINK

  **Fix** · Use or adapt the suggested pattern, or opt out with `KoreScreen.NO_LINK`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0076)
- Error · Navigation

  \[Kore\] Invalid deepLink pattern: '\<pattern\>'

  **Fix** · Separate literals or `{field}` placeholders with `/`. Omit the scheme, host, query and leading slash. Use each field once.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0077)
- Error · Navigation

  \[Kore\] deepLink field '\<field\>' does not exist on the route

  **Fix** · Use the serial name of a route field.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0078)
- Error · Navigation

  \[Kore\] The required deepLink field needs a valid serial name for a placeholder

  **Fix** · Choose a serial name that works as a `{field}` placeholder in the path.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0079)
- Error · Navigation

  \[Kore\] Missing required fields in the deepLink path: \<fields\>. Use deepLink = "\<pattern\>"

  **Fix** · Include each required field in the path as `{field}`. This includes fields marked `@Required` even if they have defaults. Optional fields can go in the query.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0080)
- Error · Navigation

  \[Kore\] @WithTransition is only allowed on Screen destinations

  **Fix** · Apply the transition to a screen.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0081)
- Error · Navigation

  \[Kore\] @InShell and @NoShell cannot be used on the same screen

  **Fix** · Choose one of the annotations.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0082)
- Error · Navigation

  \[Kore\] @Guarded needs an accessible guard key declared as an object

  **Fix** · Declare an accessible object implementing `KoreGuardKey`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0083)
- Error · Navigation

  \[Kore\] @Guarded repeats key `<X>` on the same screen

  **Fix** · Declare the key once.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0084)
- Error · Navigation

  \[Kore\] @`<Annotation>` needs an accessible navigation key declared as an object

  **Fix** · Declare a visible key of the type required by the annotation.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0085)
- Error · Navigation

  \[Kore\] @KoreGuard requires a class that implements Guard

  **Fix** · Implement `Guard` in a class that Koin can instantiate.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0086)
- Error · Navigation

  \[Kore\] @KoreShell does not support context parameters

  **Fix** · Obtain the context inside the composable.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0087)
- Error · Navigation

  \[Kore\] @KoreShell requires a top-level @Composable function with content: @Composable () -\> Unit and defaults for all other parameters

  **Fix** · Declare a top-level `@Composable` function with `content: @Composable () -> Unit` and defaults for all other parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0088)
- Error · Navigation

  \[Kore\] @KoreTransition requires an accessible object that implements NavTransition

  **Fix** · Declare a visible object that implements `NavTransition`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0089)
- Error · Navigation

  \[Kore\] Navigation key `<X>` has multiple implementations: `<implementations>`

  **Fix** · Keep one implementation per key and reserve the built-in keys.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0090)
- Error · Navigation

  \[Kore\] Missing implementation for navigation key `<X>`

  **Fix** · Register the implementation and include its module in the app.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0091)
- Error · Navigation

  \[Kore\] Route `<R>` is registered more than once: `<modules>`

  **Fix** · Keep one destination per route class.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0092)
- Error · Navigation

  \[Kore\] Route serial name '`<X>`' is ambiguous: `<routes>`

  **Fix** · Assign distinct serial names with `@SerialName`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0093)
- Error · Navigation

  \[Kore\] @Action `<X>` allows only one Navigator

  **Fix** · Declare a single `Navigator` parameter.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0094)
- Error · Navigation

  \[Kore\] The Navigator of @Action `<X>` cannot be nullable

  **Fix** · Declare `Navigator` without `?`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0095)
- Error · Navigation

  \[Kore\] The Navigator of @Action `<X>` cannot be vararg

  **Fix** · Remove `vararg`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0096)
- Error · Navigation

  \[Kore\] The Navigator of @Action `<X>` must follow the intent

  **Fix** · Put `Navigator` last, after the intent if present.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0097)
- Error · Navigation

  \[Kore\] @Action `<X>` takes the intent or no argument, with an optional trailing Navigator

  **Fix** · Accept the intent or omit it. If the action needs a `Navigator`, put it last.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0098)
- Error · Navigation

  \[Kore\] Type `<T>` for `<argument>` in @Action `<X>` must be accessible from the generated dispatch code

  **Fix** · Make the type declared in `navigatesTo` or `returnsResult` visible.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0099)
- Error · Navigation

  \[Kore\] Route `<R>` in navigatesTo on @Action `<X>` must be @Serializable

  **Fix** · Annotate the route class with `@Serializable`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0100)
- Error · Navigation

  \[Kore\] Generating the shell, transition and guard registry requires kore-navigation

  **Fix** · Add `kore-navigation` to the module.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0101)
- Warning · Navigation

  \[Kore\] Missing kore-navigation. @KoreScreen appears in the spec without generated destinations.

  **Fix** · Add `kore-navigation` to the module to generate destinations.

  **When it appears** · The module declares screens but lacks the navigation artifact.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0102)
- Warning · Navigation

  \[Kore\] The screen's UiState is missing @Serializable. The driver only publishes its shape.

  **Fix** · Annotate the state with `@Serializable` if the driver needs its values.

  **When it appears** · The module includes `kore-driver` and the exposed screen uses a state without `@Serializable`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0103)
- Warning · Navigation

  \[Kore\] The UiEffect is missing @Serializable. The driver only publishes its type.

  **Fix** · Annotate the effect and its variants with `@Serializable`.

  **When it appears** · The module includes `kore-driver` and the effect root or a variant lacks the annotation.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0216)
- Warning · Navigation

  \[Kore\] UiEffect type `<type>` `<reason>`. The driver only publishes its type.

  **Fix** · Use a sealed hierarchy with final leaves, a final class or an object. Remove type parameters from the root and leaves. Make the types and their enclosing declarations public or `internal` to the same module.

  **When it appears** · The root or a leaf is generic, inaccessible or allows unsealed subclassing.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0217)

## Serializable intents

- Warning · Serializable intents

  \[Kore\] Missing kotlinx-serialization-json in the module of `<root>`. Dispatch by type and JSON is disabled.

  **Fix** · Add `kotlinx-serialization-json` to the module.

  **When it appears** · The root and concrete variants are serializable but the JSON dependency is missing.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0104)
- Warning · Serializable intents

  \[Kore\] Intent hierarchy `<root>` is partially serializable. Missing @Serializable on `<types>`. Dispatch by type and JSON is disabled.

  **Fix** · Annotate the sealed root and all concrete variants with `@Serializable`.

  **When it appears** · Only part of the required hierarchy is annotated.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0105)
- Warning · Serializable intents

  \[Kore\] Open polymorphism for `<type>` does not validate the constraints on `<subclass>`

  **Fix** · Use a serializable sealed hierarchy to validate variants.

  **When it appears** · KSP sees a subclass with constraints in this module.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0106)

## Field constraints

- Error · Field constraints

  \[Kore\] `<field>`: cannot resolve the type of the constrained field

  **Fix** · Fix the type or its imports.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0107)
- Error · Field constraints

  \[Kore\] `<field>`: @`<Min or Max>` requires a signed integer

  **Fix** · Use `Byte`, `Short`, `Int` or `Long`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0108)
- Error · Field constraints

  \[Kore\] `<field>`: @Min must be less than or equal to @Max

  **Fix** · Set the minimum to a value less than or equal to the maximum.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0109)
- Error · Field constraints

  \[Kore\] `<field>`: @`<DecimalMin or DecimalMax>` requires a Float or Double

  **Fix** · Use `Float` or `Double`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0110)
- Error · Field constraints

  \[Kore\] `<field>`: @`<DecimalMin or DecimalMax>` requires a finite bound

  **Fix** · Use a finite value.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0111)
- Error · Field constraints

  \[Kore\] `<field>`: @DecimalMin must be less than or equal to @DecimalMax

  **Fix** · Set the minimum to a value less than or equal to the maximum.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0112)
- Error · Field constraints

  \[Kore\] `<field>`: @`<Length, Pattern or NotBlank>` requires a String

  **Fix** · Apply the annotation to a `String`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0113)
- Error · Field constraints

  \[Kore\] `<field>`: @Size requires a list or set

  **Fix** · Apply the annotation to a list or set.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0114)
- Error · Field constraints

  \[Kore\] `<field>`: @`<Length or Size>` requires nonnegative bounds and min ≤ max

  **Fix** · Use nonnegative bounds with `min ≤ max`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0115)
- Error · Field constraints

  \[Kore\] `<field>`: @Pattern requires @Length(max = …) on the same field, for example @Length(max = 100)

  **Fix** · Add `@Length(max = …)` to the same field.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0116)
- Error · Field constraints

  \[Kore\] `<field>`: @Pattern contains an invalid regex or one outside the common subset of Kotlin Regex and ECMA-262

  **Fix** · Fix the syntax and use the supported subset.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0117)
- Error · Field constraints

  \[Kore\] `<field>`: @Pattern contains a regex at risk of catastrophic backtracking: a quantified group with nested quantifiers or potentially overlapping alternatives

  **Fix** · Bound the outer repetition or simplify the group.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0118)

## Ktor HTTP clients

- Error · Ktor HTTP clients

  \[Kore\] @HttpClientInstance must annotate a function that returns HttpClient

  **Fix** · Annotate the client factory function.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0119)
- Error · Ktor HTTP clients

  \[Kore\] @HttpClientInstance `<X>` must be a top-level function

  **Fix** · Move it outside the class or object.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0120)
- Error · Ktor HTTP clients

  \[Kore\] @HttpClientInstance `<X>` must be public or internal because the generated Koin module calls it

  **Fix** · Make the function public or `internal`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0121)
- Error · Ktor HTTP clients

  \[Kore\] @HttpClientInstance `<X>` does not support context parameters

  **Fix** · Declare dependencies as ordinary parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0122)
- Error · Ktor HTTP clients

  \[Kore\] @HttpClientInstance `<X>` cannot be an extension or generic

  **Fix** · Remove the receiver and type parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0123)
- Error · Ktor HTTP clients

  \[Kore\] @HttpClientInstance `<X>` cannot be suspend because Koin calls it from a non-suspending block

  **Fix** · Create the client in a non-suspending function.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0124)
- Error · Ktor HTTP clients

  \[Kore\] @HttpClientInstance `<X>` must return HttpClient

  **Fix** · Return a non-null `io.ktor.client.HttpClient`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0125)
- Error · Ktor HTTP clients

  \[Kore\] @HttpClientInstance `<X>` is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Fix** · Give it a unique name in the package.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0126)
- Error · Ktor HTTP clients

  \[Kore\] The default HttpClient is declared more than once: …

  **Fix** · Name the other clients.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0127)
- Error · Ktor HTTP clients

  \[Kore\] The HttpClient named "`<n>`" is declared more than once: …

  **Fix** · Change one of the names listed in the diagnostic.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0128)

## HTTP remote data sources

- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` needs kore-networking. Enable networking() in the Kore plugin

  **Fix** · Enable `networking()`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0129)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` must be named \<Base\>RemoteDS

  **Fix** · Use a base name followed by `RemoteDS`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0130)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` requires an accessible public or internal interface without type parameters

  **Fix** · Declare an accessible interface without type parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0131)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` does not support properties

  **Fix** · Declare operations as functions.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0132)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` only supports client on an interface

  **Fix** · Remove `client` from the class.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0133)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` must be suspend

  **Fix** · Mark the function as `suspend`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0134)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` requires an accessible function without a receiver, type parameters or context parameters

  **Fix** · Use an accessible function without a receiver, type parameters or context parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0135)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` requires exactly one HTTP method annotation

  **Fix** · Choose one HTTP method.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0136)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` must return NetworkOutput\<T\>

  **Fix** · Use `NetworkOutput<T>` or `Output<T, NetworkError>`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0137)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` requires named parameters

  **Fix** · Name the parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0138)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` parameter `<p>` requires exactly one HTTP parameter annotation

  **Fix** · Choose one of `@Path`, `@Query`, `@Header`, `@Body`, `@RequestConfig` and `@Url`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0139)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` cannot resolve the type of `<p>`

  **Fix** · Resolve the parameter type in the module.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0140)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` parameter `<p>` cannot be vararg

  **Fix** · Remove `vararg`. For repeated `@Query` values, use an `Iterable`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0141)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` @Path requires a non-null parameter

  **Fix** · Make the path segment non-null.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0142)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` @Url requires a non-null String or Url

  **Fix** · Use a non-null `String` or `Url` for the dynamic URL.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0143)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` @Header has an invalid name: `<name>`

  **Fix** · Use a valid HTTP header name.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0144)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` allows only one @Url

  **Fix** · Keep one dynamic URL parameter.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0145)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` @Url requires an empty path

  **Fix** · Omit the HTTP method's path.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0146)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` an empty path requires @Url

  **Fix** · Declare a relative path or a dynamic URL.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0147)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` requires a path relative to the base URL without a leading /

  **Fix** · Use a path such as `notes/{id}`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0148)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` requires a relative HTTP path with {name} placeholders

  **Fix** · Move the full URL to `@Url` and query parameters to `@Query`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0149)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` repeats a @Path name

  **Fix** · Use one parameter per placeholder.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0150)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` has placeholders without @Path: …

  **Fix** · Add a parameter for each placeholder.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0151)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` has @Path parameters without placeholders: …

  **Fix** · Add placeholders to the path or adjust the parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0152)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` allows only one @Body

  **Fix** · Group the body fields in a DTO.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0153)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` @Get does not support @Body

  **Fix** · Use query parameters or a method that accepts a body.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0154)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` @Delete does not support @Body

  **Fix** · Use path parameters or a method that accepts a body.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0155)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` allows only one @RequestConfig

  **Fix** · Combine the settings in one block.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0218)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` @RequestConfig requires HttpRequestBuilder.() -\> Unit

  **Fix** · Use `HttpRequestBuilder.() -> Unit` or its nullable form.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0219)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` has a malformed @Headers entry: `<header>`. Use "Name: value"

  **Fix** · Fix the static header's format and name.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0156)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` requires a serializable @Body. Declare @DtoMapper fun … with a serializable return type

  **Fix** · Use a serializable type or map the request body with a DTO mapper.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0157)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` requires a serializable response. Declare @DtoMapper fun … with a serializable receiver

  **Fix** · Use a serializable type or map the response with a DTO mapper.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0158)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` has an ambiguous response @DtoMapper: …

  **Fix** · Keep one mapper for that exact return type.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0159)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` has an ambiguous request body @DtoMapper: …

  **Fix** · Keep one mapper for that exact receiver type.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0160)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` requests the default HttpClient (from `<id>`), but neither the app nor its features declare it with @HttpClientInstance

  **Fix** · Register the default client or select a named client.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0161)
- Error · HTTP remote data sources

  \[Kore\] @RemoteDS `<X>` requests the HttpClient named "`<n>`" (from `<id>`), but neither the app nor its features declare it with @HttpClientInstance

  **Fix** · Register the requested client in a module the app loads.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0162)

## DTO mappers

- Error · DTO mappers

  \[Kore\] @DtoMapper `<X>` must be a public or internal top-level extension without parameters, type parameters or suspend

  **Fix** · Declare a public or `internal` top-level extension without value, type or context parameters. Omit `suspend`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0163)
- Error · DTO mappers

  \[Kore\] @DtoMapper `<X>` requires resolved receiver and return types

  **Fix** · Resolve both types in the module.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0164)
- Error · DTO mappers

  \[Kore\] @DtoMapper `<X>` must be named `<name>`

  **Fix** · Use `to` followed by the simple name of the return type.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0165)

## Use cases

- Error · Use cases

  \[Kore\] @UseCase `<X>` must be named \<Base\>UC

  **Fix** · Use a base name followed by `UC`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0166)
- Error · Use cases

  \[Kore\] @UseCase `<X>` must declare exactly one public operator fun invoke

  **Fix** · Declare a single public `operator fun invoke`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0167)
- Error · Use cases

  \[Kore\] @UseCase `<X>` must declare member `<member>` as private

  **Fix** · Make the member private or move it outside the use case.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0168)
- Error · Use cases

  \[Kore\] @UseCase `<X>` allows at most one invoke parameter whose class is in the same package

  **Fix** · Group the values whose types come from the use case’s package into one `invoke` parameter.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0169)
- Error · Use cases

  \[Kore\] @UseCase `<X>`: parameter class `<type>` must be named `<expected name>`

  **Fix** · Use `<Base>Params` for a class declared in the same package outside the use case.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0170)
- Error · Use cases

  \[Kore\] @UseCase `<X>`: result class `<type>` must be named `<expected name>`

  **Fix** · Use `<Base>Result` for a result type declared in the same package outside the use case. This also applies inside wrappers such as `Result`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0171)

## Repositories

- Error · Repositories

  \[Kore\] @Repository `<X>` must be named \<Base\>RepositoryImpl

  **Fix** · Use a base name followed by `RepositoryImpl`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0172)
- Error · Repositories

  \[Kore\] @Repository `<X>` must directly implement exactly one `<expected name>` interface

  **Fix** · Directly implement an interface named after the class without `Impl`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0173)
- Error · Repositories

  \[Kore\] @Concurrent `<X>` belongs on a @Repository implementation

  **Fix** · Move the annotation to the repository implementation or its function.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0174)
- Error · Repositories

  \[Kore\] @QueueKey `<X>` belongs on a @Repository implementation

  **Fix** · Annotate a parameter of a repository override.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0175)
- Error · Repositories

  \[Kore\] @SharedQueue `<X>` belongs on a @Repository implementation

  **Fix** · Annotate a repository override.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0176)
- Error · Repositories

  \[Kore\] @Concurrent `<X>` must override a function of `<repository>`

  **Fix** · Annotate an override of the contract.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0177)
- Error · Repositories

  \[Kore\] @QueueKey `<X>` must override a function of `<repository>`

  **Fix** · Annotate a parameter of a function that overrides the repository contract.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0178)
- Error · Repositories

  \[Kore\] @SharedQueue `<X>` must override a function of `<repository>`

  **Fix** · Annotate an override of the contract.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0179)
- Error · Repositories

  \[Kore\] @Concurrent `<X>` is redundant. The function already bypasses the queue

  **Fix** · Remove the redundant annotation.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0180)
- Error · Repositories

  \[Kore\] @QueueKey `<X>` requires a queued function

  **Fix** · Annotate a parameter of a queued function.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0181)
- Error · Repositories

  \[Kore\] @SharedQueue `<X>` requires a queued function

  **Fix** · Annotate a queued function.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0182)
- Error · Repositories

  \[Kore\] @QueueKey `<X>`(`<p>`) requires a type with structural equality

  **Fix** · Use a supported type. Keep equality and hash codes stable while the call waits and runs.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0183)
- Error · Repositories

  \[Kore\] @SharedQueue `<X>` needs a marker class with a fully qualified name

  **Fix** · Declare a marker type with a fully qualified name.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0184)
- Error · Repositories

  \[Kore\] @SharedQueue `<X>`: functions with `<marker>` share a queue only if they use the same @QueueKey parameters (same count and types in the same order) or none

  **Fix** · Match the key count and types in the same order.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0185)
- Error · Repositories

  \[Kore\] @Repository `<X>` needs kore-sync. Apply the Kore plugin or add kore-sync to the classpath. @Concurrent bypasses the queue

  **Fix** · Apply the plugin or add the artifact to the classpath.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0186)
- Error · Repositories

  \[Kore\] @Repository `<X>` has a signature Kore cannot reproduce: mark the function with @Concurrent

  **Fix** · Mark the function with `@Concurrent`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0187)
- Error · Repositories

  \[Kore\] @Repository `<X>` cannot generate `<type>`: …

  **Fix** · Resolve the collision with the generated wrapper name.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0188)

## Data sources

- Error · Data sources

  \[Kore\] The @DataSource annotation `<X>` must end in DS

  **Fix** · Give the annotation the `DS` suffix.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0189)
- Error · Data sources

  \[Kore\] `<X>` has multiple data source annotations: `<annotations>`

  **Fix** · Keep one data source annotation.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0190)
- Error · Data sources

  \[Kore\] Data source `<X>` must end in `<suffix>`

  **Fix** · End the class name with the annotation name.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0191)

## Koin qualifiers

- Error · Koin qualifiers

  \[Kore\] @Single: the name cannot be blank. Omit it for an unnamed registration

  **Fix** · Omit `name` or provide a name with at least one non-whitespace character.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0192)
- Error · Koin qualifiers

  \[Kore\] @Factory: the name cannot be blank. Omit it for an unnamed registration

  **Fix** · Omit `name` or provide a name with at least one non-whitespace character.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0193)
- Error · Koin qualifiers

  \[Kore\] @HttpClientInstance: the name cannot be blank. Omit it for an unnamed registration

  **Fix** · Omit `name` for the default client or provide a valid name.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0194)
- Error · Koin qualifiers

  \[Kore\] @Named: the name cannot be blank. Omit it for an unnamed registration

  **Fix** · Remove `@Named` to request the unnamed dependency or specify its registered name.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0195)

## @Single and @Factory

- Error · @Single and @Factory

  \[Kore\] `<registration>`: `<type>` in binds must be a supertype of the class

  **Fix** · Keep only supertypes of the class in `binds`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0196)
- Error · @Single and @Factory

  \[Kore\] `<registration>` must be a top-level function

  **Fix** · Move the function to the top level of the file.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0197)
- Error · @Single and @Factory

  \[Kore\] `<registration>` must be public or internal because the generated Koin module calls it

  **Fix** · Make the function public or `internal`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0198)
- Error · @Single and @Factory

  \[Kore\] @Single `<X>` does not support context parameters

  **Fix** · Declare dependencies as ordinary parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0199)
- Error · @Single and @Factory

  \[Kore\] @Factory `<X>` does not support context parameters

  **Fix** · Declare dependencies as ordinary parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0200)
- Error · @Single and @Factory

  \[Kore\] `<registration>` cannot be an extension or generic

  **Fix** · Remove the extension receiver and type parameters.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0201)
- Error · @Single and @Factory

  \[Kore\] `<registration>` cannot be suspend because Koin calls it from a non-suspending block

  **Fix** · Remove `suspend` and defer suspending work until after dependency creation.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0202)
- Error · @Single and @Factory

  \[Kore\] Parameter `<name>` cannot be nullable because getAll() always returns a list. Use List\<X\>

  **Fix** · Declare `List<X>` without `?`. The list is empty if there are no registrations.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0220)
- Error · @Single and @Factory

  \[Kore\] `<registration>` must specify a name to register a List. Use @Named to inject it

  **Fix** · Use `@Single(name = "selected")` or `@Factory(name = "selected")` and request the list with `@Named(value = "selected")`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0221)
- Error · @Single and @Factory

  \[Kore\] `<registration>` does not support binds on a function

  **Fix** · Remove `binds` and return the type to register.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0203)
- Error · @Single and @Factory

  \[Kore\] `<registration>` must return a resolved, non-null type other than Unit or Nothing

  **Fix** · Return a resolved, non-null type other than `Unit` or `Nothing`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0204)
- Error · @Single and @Factory

  \[Kore\] `<registration>` is overloaded. Kore calls it by name and cannot select the annotated overload. Rename it

  **Fix** · Give the function a unique name in the package.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0205)

## Classes Kore instantiates through constructors

- Error · Classes Kore instantiates through constructors

  \[Kore\] `<registration>` must be a concrete class

  **Fix** · Declare a class that can be instantiated.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0206)
- Error · Classes Kore instantiates through constructors

  \[Kore\] `<registration>` cannot be generic or inner because Koin calls its constructor

  **Fix** · Remove the type parameters or move the inner class to the top level and drop `inner`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0207)
- Error · Classes Kore instantiates through constructors

  \[Kore\] `<registration>` must be public or internal because the generated Koin module instantiates it

  **Fix** · Declare the class and its enclosing types as public or `internal`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0208)
- Error · Classes Kore instantiates through constructors

  \[Kore\] `<registration>` needs a primary constructor for Koin to instantiate it

  **Fix** · Declare a primary constructor.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0209)
- Error · Classes Kore instantiates through constructors

  \[Kore\] The constructor of `<registration>` must be public or internal because the generated Koin module calls it

  **Fix** · Make it public or `internal`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0210)

## Conflicts and duplicates

- Error · Conflicts and duplicates

  \[Kore\] `<X>` has multiple Kore registration annotations: `<annotations>`

  **Fix** · Keep one registration annotation.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0211)
- Error · Conflicts and duplicates

  \[Kore\] `<X>` has Kore's `<annotations>` and Koin Annotations' @Single, which would register it twice in Koin

  **Fix** · Remove Koin Annotations' `@Single`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0212)
- Error · Conflicts and duplicates

  \[Kore\] `<X>` has Kore's `<annotations>` and Koin Annotations' @Factory, which would register it twice in Koin

  **Fix** · Remove Koin Annotations' `@Factory`.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0213)
- Error · Conflicts and duplicates

  \[Kore\] `<X>` has Kore's `<annotations>` and Koin Annotations' @KoinViewModel, which would register it twice in Koin

  **Fix** · Remove `@KoinViewModel`. For `@KoreModel`, see the view model diagnostics.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0214)
- Error · Conflicts and duplicates

  \[Kore\] `<X>` and `<other declarations>` register `<type>` (`<qualifier>`) in Koin. Only one registration would remain

  **Fix** · Keep a single registration or use distinct names where the annotation allows them.

  [Link to message](https://docs.keltam.com/kore/reference/errors/#kore-d0215)

## Navigation at startup

If startup fails, check the keys in your `KoreGraph` objects and the entries each module contributes
to the registry. Kore validates both when it builds the registry.

| Diagnostic | Fix |
| --- | --- |
| A shell or transition implementation is missing, or a route or graph requires a guard with no implementation. | Include the module that registers the key with `@KoreShell`, `@KoreTransition` or `@KoreGuard` in the app. |
| There are duplicate shell, transition or guard implementations. | Keep one implementation per key. Built-in transition keys already have implementations. |
| There are duplicate routes or route serial names. | Register each route class once and use a unique serial name for each one. |
| The start destination does not belong to the host. | Choose a registered destination whose graph points to the host. If you set `graphs`, include that graph. |
| A controller is already mounted for the host in this scope. | Give sibling hosts distinct keys or place them in separate scopes. |

If a guard throws an exception at startup, Kore reports it to `UncaughtIntentErrors` and
opens the requested start destination. A `CancellationException` propagates to the caller.
Kore also reports redirect cycles, redirects to unregistered destinations and chains that visit
more than 32 routes, including the initial route.

If an action uses a route or result type outside its contract, `Navigator` throws
`UndeclaredNavigationException` and identifies the action and annotation parameter.

## Gradle plugin

| Message or excerpt | Fix |
| --- | --- |
| Kore (`<project>`) requires Gradle 9.6.0 or later. | Update the wrapper. |
| Kore (`<project>`): the application plugin does not match layer `<layer>`. Declare `kore { app() }` or move the module to `:apps:<name>`. | Declare `app()` or use an app path. |
| Kore (`<project>`): feature(…) requires layer(…) if the path does not identify a layer. | Declare `layer(...)` or use a recognized path. This warning means Kore skips module checks for this project. |
| Kore (`<project>`): shared() requires a Domain, Data or Ui layer. | Use `shared()` only with one of these inferred or declared layers. Kore warns and ignores the marker. |
| Kore (`<project>`): the design system requires KSP. Apply the com.google.devtools.ksp plugin. | Make KSP available to the Android launcher. |
| The Kore feature name cannot be blank. | Pass a name to `feature(...)`. |

Diagnostics from `koreCheckModules` start with `Kore (<project>): <configuration> → <dependency>.`
and include a rule and its fix.

| Rule | Fix |
| --- | --- |
| fixture is only allowed in test configurations. | Move the dependency to a test source set. |
| core cannot depend on feature modules. / navigation cannot depend on feature modules. | Move the shared contract to `core`. |
| fixture can only depend on its own feature’s domain. | Use the contract from its own `domain`. |
| A feature cannot depend on ui or data from another feature. | Depend on the other feature’s `domain`. If the layers match and all features share the target, declare `kore { shared() }` on it. |
| domain can only depend on the domain of other features. | Extract the contract into a `domain` module. |
| data can only depend on domain, core and shared data. | Use a contract in `domain` or a `core` module. |
| ui can only depend on domain, core, navigation, design and shared ui. | Declare the contract in `domain` and connect it in `app`. |
| design can only depend on core and design. | Move the contract to `core` or declare the target’s layer. |
| `<layer>` cannot depend on design. | Use `design` from `ui`, `app` or `navigation`. |

See the [layer graph](https://docs.keltam.com/kore/guides/organization/#project-dependencies).
