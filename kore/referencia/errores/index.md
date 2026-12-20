# Errores del procesador

Busca los mensajes de compilación de Kore y qué corregir en cada caso.

Kore antepone `[Kore]` a los diagnósticos. Los valores entre ángulos, como `<X>`, representan datos que el
procesador incorpora al mensaje. Si KSP encuentra errores, los reporta y omite la generación.

El catálogo incluye los errores y avisos de [E3 y de compatibilidad de Kotlin](https://docs.keltam.com/kore/referencia/plugin/#argumentos-nombrados-y-formato).

Busca por anotación, por ejemplo `@QueueKey`, `@RemoteDS` o `@DtoMapper`, o pega una línea del build.

En `@Single`, `@Factory`, `@HttpClientInstance` y `@Named`, un nombre formado solo por espacios produce
un error de compilación. Para usar el registro sin nombre, omite `name` en el proveedor y `@Named`
en el parámetro. La cadena vacía (`""`) también indica que no hay calificador.

Buscar por mensajeGrupoTodosEstilo de KotlinMocksOpciones y descubrimientoDesign systemViewModelsAccionesNavegaciónIntents serializablesRestricciones de camposClientes HTTP de KtorFuentes remotas HTTPMappers DTOCasos de usoRepositoriosFuentes de datosCalificadores de Koin@Single y @FactoryClases que Kore crea por constructorConflictos y duplicadosSeveridadTodasErroresAvisos

## Estilo de Kotlin

- Error · Estilo de Kotlin

  \[Kore\] E3: nombra el argumento: `<nombre> = …`

  **Qué hacer** · Escribe el nombre del parámetro o ejecuta `koreNameArguments` y luego `spotlessApply`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0001)
- Error · Estilo de Kotlin

  \[Kore\] La migración koreNameArguments requiere Kotlin 2.5.x. Versión actual: \<versión\>.

  **Qué hacer** · Ejecuta la migración con Kotlin 2.5.x.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0002)
- Aviso · Estilo de Kotlin

  \[Kore\] E3 desactivado: requiere Kotlin 2.5.x, el proyecto usa \<versión\>.

  **Qué hacer** · Usa Kotlin 2.5.x para activar E3 o silencia el aviso con `kore { namedArguments = false }`.

  **Cuándo sale** · Una vez por build si un módulo solicita E3 con otra versión de Kotlin, incluido el integrado de AGP.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0003)

## Mocks

- Aviso · Mocks

  \[Kore\] Mokkery desactivado: requiere Kotlin 2.5.x, el proyecto usa \<versión\>.

  **Qué hacer** · Usa Kotlin 2.5.x o desactiva los mocks con `kore { mocks = false }`.

  **Cuándo sale** · Una vez por build si se solicitan mocks con otra versión de Kotlin.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0004)

## Opciones y descubrimiento

- Error · Opciones y descubrimiento

  \[Kore\] kore.app=false no admite un punto de entrada @Kore

  **Qué hacer** · Declarar la entrada en la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0005)
- Error · Opciones y descubrimiento

  \[Kore\] kore.app=true no admite un punto de entrada @KoreModule

  **Qué hacer** · Reservar `@KoreModule` para una feature.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0006)
- Error · Opciones y descubrimiento

  \[Kore\] kore.app solo acepta true o false

  **Qué hacer** · Usar uno de esos valores.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0007)
- Error · Opciones y descubrimiento

  \[Kore\] kore.start solo acepta true o false

  **Qué hacer** · Usar uno de esos valores.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0008)
- Error · Opciones y descubrimiento

  \[Kore\] Una app sin @Kore necesita kore.package para generar koreModules

  **Qué hacer** · Configurar `packageName` en el plugin o pasar `kore.package` a KSP.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0009)
- Error · Opciones y descubrimiento

  \[Kore\] Este módulo Gradle usa Kore pero no tiene punto de entrada: pasa kore.moduleId (lo hace el plugin com.keltam.kore) o declara @KoreModule

  **Qué hacer** · Aplicar el plugin o pasar el id a KSP.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0010)
- Error · Opciones y descubrimiento

  \[Kore\] kore.moduleId no puede estar vacío

  **Qué hacer** · Pasar un id único con algún carácter distinto de un espacio en blanco.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0011)
- Error · Opciones y descubrimiento

  \[Kore\] Varias pistas tienen el mismo id '`<id>`': `<clases>`

  **Qué hacer** · Corregir ids repetidos entre dependencias.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0012)
- Error · Opciones y descubrimiento

  \[Kore\] Varias pistas tienen el mismo nombre de clase `<clase>`: `<ids>`

  **Qué hacer** · Resolver la colisión entre clases generadas de las dependencias.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0013)
- Error · Opciones y descubrimiento

  \[Kore\] kore.moduleId '`<id>`' entra en conflicto con la pista de '`<otro id>`' (`<clase>`)

  **Qué hacer** · Comprobar si el id o la clase generada se repiten, o si una dependencia ya incluye ese id.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0014)
- Error · Opciones y descubrimiento

  \[Kore\] kore.exclude lista `<id>`, pero no se encontró su pista

  **Qué hacer** · Corregir el id o revisar qué dependencias son visibles.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0015)
- Error · Opciones y descubrimiento

  \[Kore\] kore.exclude no puede quitar `<id>` mientras se incluya `<ids>`: cada una de esas pistas incluye `<id>`

  **Qué hacer** · Excluir también las pistas que lo incluyen o recompilarlas sin esa inclusión.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0016)

## Design system

- Error · Design system

  \[Kore\] @KoreTheme requiere una función @Composable

  **Qué hacer** · Agregar `@Composable` a la función.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0017)
- Error · Design system

  \[Kore\] @KoreTheme requiere una función de nivel superior

  **Qué hacer** · Declarar la función fuera de clases y objetos.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0018)
- Error · Design system

  \[Kore\] @KoreTheme requiere una función pública

  **Qué hacer** · Hacer pública la función para que otros módulos puedan llamarla.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0019)
- Error · Design system

  \[Kore\] @KoreTheme no admite receptor

  **Qué hacer** · Quitar el receptor de extensión.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0020)
- Error · Design system

  \[Kore\] @KoreTheme no admite parámetros de tipo

  **Qué hacer** · Quitar los parámetros de tipo del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0021)
- Error · Design system

  \[Kore\] @KoreTheme no admite parámetros de contexto

  **Qué hacer** · Quitar los parámetros de contexto del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0022)
- Error · Design system

  \[Kore\] @KoreTheme tiene sobrecargas: Kore la llama por su nombre y no puede elegir la anotada. Cámbiale el nombre

  **Qué hacer** · Darle al tema un nombre único en el paquete, aunque las otras funciones no tengan `@KoreTheme`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0023)
- Error · Design system

  \[Kore\] @KoreTheme requiere content: @Composable () -\> Unit como último parámetro

  **Qué hacer** · Terminar la firma con `content: @Composable () -> Unit`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0024)
- Error · Design system

  \[Kore\] @KoreTheme requiere valores por defecto antes de content

  **Qué hacer** · Dar un valor por defecto a cada parámetro anterior a `content`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0025)
- Error · Design system

  \[Kore\] Solo se admite un @KoreTheme por módulo

  **Qué hacer** · Conservar la anotación solo en el tema de la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0026)
- Error · Design system

  \[Kore\] `<archivo>`:N La lectura directa de `MaterialTheme.colorScheme` usa el tema de Material. Lee los colores del objeto del tema del design system.

  **Qué hacer** · Leer `colors` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0027)
- Error · Design system

  \[Kore\] `<archivo>`:N La lectura directa de `MaterialTheme.typography` usa el tema de Material. Lee la tipografía del objeto del tema del design system.

  **Qué hacer** · Leer `typography` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0028)
- Error · Design system

  \[Kore\] `<archivo>`:N La lectura directa de `MaterialTheme.shapes` usa el tema de Material. Lee las formas del objeto del tema del design system.

  **Qué hacer** · Leer `shapes` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0029)
- Error · Design system

  \[Kore\] `<archivo>`:N Color(...) fija un color. Usa un color por rol de `<Prefijo>Theme.colors`.

  **Qué hacer** · Elegir un color semántico del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0030)
- Error · Design system

  \[Kore\] `<archivo>`:N Color.`<color>` fija un color. Usa un color por rol de `<Prefijo>Theme.colors`.

  **Qué hacer** · Elegir un color semántico del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0031)
- Error · Design system

  \[Kore\] `<archivo>`:N isSystemInDarkTheme() consulta el sistema. Lee `<Prefijo>Theme.isDark`.

  **Qué hacer** · Consultar el modo efectivo del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0032)
- Error · Design system

  \[Kore\] `<archivo>`:N `<propiedad>` fija una propiedad tipográfica. Usa un rol de `<Prefijo>Theme.typography`.

  **Qué hacer** · Elegir un rol tipográfico de la marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0033)
- Error · Design system

  \[Kore\] `<archivo>`:N `<forma>`(...) fija una medida. Usa una forma de `<Prefijo>Theme.shapes`.

  **Qué hacer** · Elegir una forma con nombre para la pieza.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0034)
- Error · Design system

  \[Kore\] `<archivo>`:N copy(alpha = …) fija una transparencia. Usa un valor de Alpha con nombre.

  **Qué hacer** · Mover la transparencia a un valor de `Alpha`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0035)
- Error · Design system

  \[Kore\] `<archivo>`:N @OutsideTheme requiere un motivo no vacío. Explica por qué la pieza queda fuera del tema.

  **Qué hacer** · Añadir el motivo a la excepción.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0036)
- Error · Design system

  \[Kore\] `<archivo>`:N `<clase>` requiere @Immutable. Anota la clase de colores del componente.

  **Qué hacer** · Añadir `@Immutable` a la clase.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0037)
- Error · Design system

  \[Kore\] `<archivo>`:N `<clase>` requiere object `<objeto>` con fun colors que devuelva `<clase>`. Declara la fábrica de colores del componente.

  **Qué hacer** · Declarar la fábrica con su tipo de retorno exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0038)
- Error · Design system

  \[Kore\] `<archivo>`:N `<X>` recibe `<colores>`. Usa los colores propios del componente, `<clase>`.

  **Qué hacer** · Usar la clase de colores del componente.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0039)

## ViewModels

- Error · ViewModels

  \[Kore\] @KoreModel va sobre una clase

  **Qué hacer** · Ponerla sobre la clase del ViewModel

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0040)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` debe ser una clase concreta

  **Qué hacer** · No puede ser `abstract`, `sealed`, una interfaz ni un `object`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0041)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` no puede ser genérica ni inner: Koin la crea con su constructor

  **Qué hacer** · Sacarle los parámetros de tipo, o moverla al primer nivel

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0042)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` debe ser pública o internal: la crea el módulo de Koin generado

  **Qué hacer** · Hacer públicos o `internal` el ViewModel y todos sus contenedores.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0043)
- Error · ViewModels

  \[Kore\] Los @KoreModel `<clases>` generan el mismo archivo `<archivo>`.kt

  **Qué hacer** · Renombrar una clase o cambiarla de paquete para distinguir los nombres concatenados.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0044)
- Error · ViewModels

  \[Kore\] `<X>` tiene @KoreModel y @KoinViewModel: quedaría registrado dos veces en Koin. Quita @KoinViewModel

  **Qué hacer** · Dejar solo `@KoreModel`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0045)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` debe extender KoreViewModel

  **Qué hacer** · Extender `KoreViewModel<S, I, E>`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0046)
- Error · ViewModels

  \[Kore\] No se pudo leer el intent (el segundo tipo de KoreViewModel) de `<X>`

  **Qué hacer** · El tipo `I` no resuelve: suele ser un import que falta

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0047)
- Error · ViewModels

  \[Kore\] El intent `<I>` de `<X>` debe ser sealed

  **Qué hacer** · Declararlo `sealed interface` (o `sealed class`)

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0048)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` necesita un constructor primario: con él lo crea Koin

  **Qué hacer** · Declarar uno

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0049)
- Error · ViewModels

  \[Kore\] El constructor de @KoreModel `<X>` debe ser público o internal: lo llama el módulo de Koin generado

  **Qué hacer** · Quitar `private` del constructor

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0050)

## Acciones

- Error · Acciones

  \[Kore\] La @Action `<X>` no está en una clase con @KoreModel: nadie la llamaría

  **Qué hacer** · Moverla al ViewModel, o anotarlo con `@KoreModel`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0051)
- Error · Acciones

  \[Kore\] La @Action `<X>` debe ser pública (ni internal ni private): la llama el código generado

  **Qué hacer** · Quitar el modificador

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0052)
- Error · Acciones

  \[Kore\] La @Action `<X>` no admite parámetros de contexto

  **Qué hacer** · Inyectar las dependencias en el constructor del ViewModel.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0053)
- Error · Acciones

  \[Kore\] La @Action `<X>` no puede ser de extensión ni genérica

  **Qué hacer** · Hacerla una función miembro común

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0054)
- Error · Acciones

  \[Kore\] La @Action `<X>` no nombra ningún intent

  **Qué hacer** · `@Action(Intent::class)`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0055)
- Error · Acciones

  \[Kore\] `<I>` en la @Action `<X>` no es un intent de `<Raíz>`

  **Qué hacer** · Nombrar intents del sealed del ViewModel

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0056)
- Error · Acciones

  \[Kore\] El parámetro de la @Action `<X>` debe ser `<T>`

  **Qué hacer** · El tipo del intent, o un supertipo común si atiende varios

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0057)
- Error · Acciones

  \[Kore\] El intent `<I>` tiene más de una @Action en `<X>`

  **Qué hacer** · Dejar una

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0058)
- Error · Acciones

  \[Kore\] Falta la @Action del intent `<I>` en `<X>`

  **Qué hacer** · Agregarla, o cubrirlo con la `@Action` de un sealed que lo contenga

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0059)
- Error · Acciones

  \[Kore\] La @Action de `<I>` nunca se llamaría: ya la atiende la @Action de un sealed que lo contiene

  **Qué hacer** · Quitar una de las dos

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0060)

## Navegación

- Error · Navegación

  \[Kore\] @KoreScreen requiere una función @Composable

  **Qué hacer** · Agregar `@Composable` a la función que registra el destino.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0061)
- Error · Navegación

  \[Kore\] @KoreScreen no admite parámetros de contexto

  **Qué hacer** · Obtener el contexto dentro del composable.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0062)
- Error · Navegación

  \[Kore\] @KoreScreen requiere un composable de nivel superior accesible, sin receptor ni parámetros de tipo

  **Qué hacer** · Declarar una función de nivel superior pública o internal, sin receptor ni genéricos.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0063)
- Error · Navegación

  \[Kore\] @KoreScreen tiene sobrecargas: Kore la llama por su nombre y no puede elegir la anotada. Cámbiale el nombre

  **Qué hacer** · Darle a la pantalla un nombre único en el paquete y conservar el sufijo `Screen`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0064)
- Error · Navegación

  \[Kore\] @KoreScreen requiere un nombre con el formato `<X>Screen`, con una base no vacía

  **Qué hacer** · Usar, por ejemplo, `NotesScreen` para cualquier tipo de destino.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0065)
- Error · Navegación

  \[Kore\] @KoreScreen no admite parámetros KoreViewModel. El ViewModel se resuelve por nombre

  **Qué hacer** · Quitar el parámetro y usar `Stateful<XViewModel> { … }`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0066)
- Error · Navegación

  \[Kore\] No se encontró `<VM>`. Declara el ViewModel en el mismo paquete que `<pantalla>`

  **Qué hacer** · Declarar `<X>ViewModel` en el paquete de `<X>Screen`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0067)
- Error · Navegación

  \[Kore\] El ViewModel `<VM>` debe ser accesible desde el registro generado

  **Qué hacer** · Usar una clase pública o interna del módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0068)
- Error · Navegación

  \[Kore\] `<VM>` debe ser una clase concreta sin genéricos que extienda KoreViewModel

  **Qué hacer** · Declarar una subclase concreta sin parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0069)
- Error · Navegación

  \[Kore\] Falta @KoreModel en `<VM>`

  **Qué hacer** · Anotar el ViewModel con `@KoreModel`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0070)
- Error · Navegación

  \[Kore\] El parámetro `<P>` de @KoreScreen necesita un valor por defecto

  **Qué hacer** · Agregar un valor por defecto al parámetro.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0071)
- Error · Navegación

  \[Kore\] La ruta de @KoreScreen debe ser accesible desde el registro generado

  **Qué hacer** · Declarar un tipo que el registro pueda referenciar.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0072)
- Error · Navegación

  \[Kore\] La ruta `<R>` de @KoreScreen debe ser @Serializable

  **Qué hacer** · Anotar la ruta y activar la serialización de Kotlin.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0073)
- Error · Navegación

  \[Kore\] La ruta `<R>` de @KoreScreen debe ser una clase concreta sin genéricos o un objeto

  **Qué hacer** · Usar una clase concreta sin parámetros de tipo ni modificador `inner`, o un objeto.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0074)
- Error · Navegación

  \[Kore\] El grafo de @KoreScreen debe ser un objeto KoreGraph accesible

  **Qué hacer** · Declarar un objeto que extienda `KoreGraph`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0075)
- Error · Navegación

  \[Kore\] Falta deepLink en @KoreScreen. Usa deepLink = "\<patrón\>" o KoreScreen.NO\_LINK

  **Qué hacer** · Declarar el patrón sugerido, adaptarlo o excluir la pantalla con `KoreScreen.NO_LINK`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0076)
- Error · Navegación

  \[Kore\] Patrón deepLink inválido: '\<patrón\>'

  **Qué hacer** · Usar segmentos literales o `{campo}` separados por `/`, sin esquema, host, query ni barra inicial y sin repetir campos.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0077)
- Error · Navegación

  \[Kore\] El campo '\<campo\>' de deepLink no existe en la ruta

  **Qué hacer** · Usar el nombre serial de un campo de la ruta.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0078)
- Error · Navegación

  \[Kore\] El campo obligatorio de deepLink necesita un nombre serial válido como marcador

  **Qué hacer** · Usar un nombre serial que se pueda escribir como `{campo}` en el camino.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0079)
- Error · Navegación

  \[Kore\] Faltan campos obligatorios en el camino de deepLink: \<campos\>. Usa deepLink = "\<patrón\>"

  **Qué hacer** · Agregar cada campo sin valor por defecto al camino como `{campo}`. La query admite los campos con valor por defecto.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0080)
- Error · Navegación

  \[Kore\] @WithTransition solo se admite en destinos de tipo Screen

  **Qué hacer** · Aplicar la transición a una pantalla.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0081)
- Error · Navegación

  \[Kore\] @InShell y @NoShell no se pueden usar en la misma pantalla

  **Qué hacer** · Elegir una de las dos anotaciones.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0082)
- Error · Navegación

  \[Kore\] @Guarded necesita una clave de guard accesible declarada como objeto

  **Qué hacer** · Declarar un objeto accesible que implemente `KoreGuardKey`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0083)
- Error · Navegación

  \[Kore\] @Guarded repite la clave `<X>` en la misma pantalla

  **Qué hacer** · Declarar esa clave una vez.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0084)
- Error · Navegación

  \[Kore\] @`<Anotación>` necesita una clave de navegación accesible declarada como objeto

  **Qué hacer** · Declarar una clave visible del tipo que requiere la anotación.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0085)
- Error · Navegación

  \[Kore\] @KoreGuard requiere una clase que implemente Guard

  **Qué hacer** · Implementar `Guard` en una clase que Koin pueda construir.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0086)
- Error · Navegación

  \[Kore\] @KoreShell no admite parámetros de contexto

  **Qué hacer** · Obtener el contexto dentro del composable.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0087)
- Error · Navegación

  \[Kore\] @KoreShell requiere una función @Composable de nivel superior con content: @Composable () -\> Unit y valores por defecto en los otros parámetros

  **Qué hacer** · Ajustar la firma del composable de la Shell.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0088)
- Error · Navegación

  \[Kore\] @KoreTransition requiere un objeto accesible que implemente NavTransition

  **Qué hacer** · Declarar la implementación como objeto visible.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0089)
- Error · Navegación

  \[Kore\] La clave de navegación `<X>` tiene más de una implementación: `<implementaciones>`

  **Qué hacer** · Conservar una implementación por clave y reservar las claves incorporadas.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0090)
- Error · Navegación

  \[Kore\] Falta la implementación de la clave de navegación `<X>`

  **Qué hacer** · Registrar su implementación e incluir el módulo en la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0091)
- Error · Navegación

  \[Kore\] La ruta `<R>` se registra más de una vez: `<módulos>`

  **Qué hacer** · Conservar un destino por clase de ruta.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0092)
- Error · Navegación

  \[Kore\] El nombre serial de ruta '`<X>`' es ambiguo: `<rutas>`

  **Qué hacer** · Asignar nombres seriales distintos con `@SerialName`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0093)
- Error · Navegación

  \[Kore\] La @Action `<X>` admite un solo Navigator

  **Qué hacer** · Declarar un único parámetro `Navigator`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0094)
- Error · Navegación

  \[Kore\] El Navigator de la @Action `<X>` no puede ser anulable

  **Qué hacer** · Declarar `Navigator` sin `?`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0095)
- Error · Navegación

  \[Kore\] El Navigator de la @Action `<X>` no puede ser vararg

  **Qué hacer** · Quitar `vararg`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0096)
- Error · Navegación

  \[Kore\] El Navigator de la @Action `<X>` debe ir después del intent

  **Qué hacer** · Colocarlo al final de la firma.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0097)
- Error · Navegación

  \[Kore\] La @Action `<X>` recibe el intent o nada, con un Navigator opcional al final

  **Qué hacer** · Ajustar la firma de la acción a esos parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0098)
- Error · Navegación

  \[Kore\] El tipo `<T>` de `<argumento>` en la @Action `<X>` debe ser accesible desde el despacho generado

  **Qué hacer** · Hacer visible el tipo declarado en `navigatesTo` o `returnsResult`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0099)
- Error · Navegación

  \[Kore\] La ruta `<R>` de navigatesTo en la @Action `<X>` debe ser @Serializable

  **Qué hacer** · Anotar la clase de ruta con `@Serializable`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0100)
- Error · Navegación

  \[Kore\] Falta kore-navigation para generar el registro de Shells, transiciones y guards

  **Qué hacer** · Agregar `kore-navigation` al módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0101)
- Aviso · Navegación

  \[Kore\] Falta kore-navigation: @KoreScreen se publica en el spec sin generar destinos.

  **Qué hacer** · Agregar `kore-navigation` al módulo para generar destinos.

  **Cuándo sale** · El módulo declara pantallas y carece del artefacto de navegación.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0102)
- Aviso · Navegación

  \[Kore\] El UiState de la pantalla no es @Serializable: el driver solo publica su forma.

  **Qué hacer** · Anotar el estado con `@Serializable` si se necesitan sus valores en el driver.

  **Cuándo sale** · El módulo tiene `kore-driver` y la pantalla expuesta usa un estado sin serializer.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0103)

## Intents serializables

- Aviso · Intents serializables

  \[Kore\] Falta kotlinx-serialization-json en el módulo de `<raíz>`. El despacho por type y JSON queda deshabilitado.

  **Qué hacer** · Agregar `kotlinx-serialization-json` al módulo.

  **Cuándo sale** · La raíz y las variantes concretas son serializables, pero falta la dependencia JSON.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0104)
- Aviso · Intents serializables

  \[Kore\] La jerarquía de intents `<raíz>` es parcialmente serializable. Falta @Serializable en `<tipos>`. El despacho por type y JSON queda deshabilitado.

  **Qué hacer** · Anotar la raíz sellada y todas las variantes concretas con `@Serializable`.

  **Cuándo sale** · Solo una parte de la jerarquía requerida está anotada.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0105)
- Aviso · Intents serializables

  \[Kore\] El polimorfismo abierto de `<tipo>` no valida las restricciones de `<subclase>`

  **Qué hacer** · Usar una jerarquía sellada serializable para validar las variantes.

  **Cuándo sale** · KSP ve una subclase con restricciones en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0106)

## Restricciones de campos

- Error · Restricciones de campos

  \[Kore\] `<campo>`: no se puede resolver el tipo del campo con restricciones

  **Qué hacer** · Corregir el tipo o sus imports.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0107)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @`<Min o Max>` requiere un entero con signo

  **Qué hacer** · Usar `Byte`, `Short`, `Int` o `Long`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0108)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @Min debe ser menor o igual que @Max

  **Qué hacer** · Ordenar los límites.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0109)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @`<DecimalMin o DecimalMax>` requiere un Float o Double

  **Qué hacer** · Usar `Float` o `Double`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0110)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @`<DecimalMin o DecimalMax>` requiere un límite finito

  **Qué hacer** · Usar un valor finito.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0111)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @DecimalMin debe ser menor o igual que @DecimalMax

  **Qué hacer** · Ordenar los límites.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0112)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @`<Length, Pattern o NotBlank>` requiere un String

  **Qué hacer** · Aplicar la anotación a un `String`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0113)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @Size requiere una lista o set

  **Qué hacer** · Aplicar la anotación a una lista o un set.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0114)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @`<Length o Size>` requiere límites no negativos y min ≤ max

  **Qué hacer** · Usar límites no negativos y ordenados.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0115)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @Pattern requiere @Length(max = …) en el mismo campo; por ejemplo, @Length(max = 100)

  **Qué hacer** · Agregar un máximo explícito.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0116)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @Pattern contiene una regex inválida o fuera del subconjunto común de Kotlin Regex y ECMA-262

  **Qué hacer** · Corregir la sintaxis y usar el subconjunto admitido.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0117)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @Pattern contiene una regex con riesgo de backtracking catastrófico: grupo cuantificado con cuantificadores internos o alternativas que pueden solaparse

  **Qué hacer** · Acotar la repetición externa o simplificar el grupo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0118)

## Clientes HTTP de Ktor

- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance va sobre una función que devuelve HttpClient

  **Qué hacer** · Anotar la función que crea el cliente

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0119)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` debe ser una función de primer nivel

  **Qué hacer** · Moverla fuera de la clase o del objeto

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0120)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` debe ser pública o internal: la llama el módulo de Koin generado

  **Qué hacer** · Darle visibilidad pública o interna

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0121)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` no admite parámetros de contexto

  **Qué hacer** · Declarar las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0122)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` no puede ser de extensión ni genérica

  **Qué hacer** · Quitar el receptor y los parámetros de tipo

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0123)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` no puede ser suspend: Koin la llama desde un bloque sin suspensión

  **Qué hacer** · Crear el cliente desde una función sin suspensión

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0124)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` debe devolver HttpClient

  **Qué hacer** · Devolver el tipo de Ktor sin nulabilidad

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0125)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` tiene sobrecargas

  **Qué hacer** · Darle un nombre único en el paquete

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0126)
- Error · Clientes HTTP de Ktor

  \[Kore\] El HttpClient por defecto se declara más de una vez: …

  **Qué hacer** · Dar un nombre a los demás clientes

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0127)
- Error · Clientes HTTP de Ktor

  \[Kore\] El HttpClient con nombre "`<n>`" se declara más de una vez: …

  **Qué hacer** · Cambiar uno de los nombres que enumera el diagnóstico

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0128)

## Fuentes remotas HTTP

- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` necesita kore-networking. Activa networking() en el plugin de Kore

  **Qué hacer** · Activar `networking()`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0129)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` debe llamarse \<Base\>RemoteDS

  **Qué hacer** · Dar el sufijo `RemoteDS` a la interfaz.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0130)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere una interfaz pública o internal accesible y sin genéricos

  **Qué hacer** · Declarar una interfaz accesible sin parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0131)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` no admite propiedades

  **Qué hacer** · Declarar operaciones mediante funciones.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0132)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` solo admite client en una interfaz

  **Qué hacer** · Quitar `client` de la clase.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0133)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` debe ser suspend

  **Qué hacer** · Declarar la función con `suspend`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0134)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere una función accesible, sin receptor, genéricos ni parámetros de contexto

  **Qué hacer** · Ajustar la firma del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0135)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere exactamente una anotación de método HTTP

  **Qué hacer** · Elegir un método HTTP.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0136)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` debe devolver NetworkOutput\<T\>

  **Qué hacer** · Usar `NetworkOutput<T>` o `Output<T, NetworkError>`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0137)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere parámetros con nombre

  **Qué hacer** · Declarar los nombres de los parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0138)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` el parámetro `<p>` requiere exactamente una anotación HTTP de parámetro

  **Qué hacer** · Elegir una entre `@Path`, `@Query`, `@Header`, `@Body` y `@Url`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0139)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` no puede resolver el tipo de `<p>`

  **Qué hacer** · Resolver el tipo del parámetro en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0140)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` el parámetro `<p>` no admite vararg

  **Qué hacer** · Usar un parámetro regular. Para `@Query` se admite un `Iterable`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0141)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Path requiere un parámetro no nulo

  **Qué hacer** · Quitar la nulabilidad del segmento.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0142)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Url requiere un String o Url no nulo

  **Qué hacer** · Usar uno de esos tipos para la URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0143)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Header tiene un nombre inválido: `<nombre>`

  **Qué hacer** · Usar un nombre de cabecera HTTP válido.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0144)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` admite un solo @Url

  **Qué hacer** · Conservar un parámetro de URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0145)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Url requiere una ruta vacía

  **Qué hacer** · Omitir la ruta del método HTTP.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0146)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` una ruta vacía requiere @Url

  **Qué hacer** · Declarar una ruta relativa o una URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0147)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere una ruta relativa a la URL base, sin / inicial

  **Qué hacer** · Usar una ruta como `notes/{id}`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0148)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere una ruta HTTP relativa con marcadores {nombre}

  **Qué hacer** · Mover la URL completa a `@Url` y los parámetros de consulta a `@Query`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0149)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` repite un nombre de @Path

  **Qué hacer** · Usar un parámetro por marcador.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0150)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` tiene marcadores sin @Path: …

  **Qué hacer** · Añadir el parámetro que reemplaza cada marcador.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0151)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` tiene @Path sin marcador: …

  **Qué hacer** · Añadir los marcadores a la ruta o ajustar los parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0152)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` admite un solo @Body

  **Qué hacer** · Agrupar los campos del cuerpo en un DTO.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0153)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Get no admite @Body

  **Qué hacer** · Usar parámetros de consulta o un método que admita cuerpo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0154)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Delete no admite @Body

  **Qué hacer** · Usar parámetros de ruta o un método que admita cuerpo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0155)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` tiene un @Headers mal formado: `<cabecera>`. Usa "Nombre: valor"

  **Qué hacer** · Ajustar el formato y el nombre de la cabecera fija.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0156)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere un @Body serializable. Declara @DtoMapper fun … con retorno serializable

  **Qué hacer** · Usar un tipo serializable o convertir el cuerpo con un mapper.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0157)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere una respuesta serializable. Declara @DtoMapper fun … con receptor serializable

  **Qué hacer** · Usar un tipo serializable o convertir la respuesta con un mapper.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0158)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` tiene un @DtoMapper de respuesta ambiguo: …

  **Qué hacer** · Conservar un mapper para ese retorno exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0159)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` tiene un @DtoMapper de cuerpo ambiguo: …

  **Qué hacer** · Conservar un mapper para ese receptor exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0160)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` pide el HttpClient por defecto (de `<id>`), pero ni la app ni sus features lo declaran con @HttpClientInstance

  **Qué hacer** · Registrar el cliente por defecto o seleccionar un cliente con nombre.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0161)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` pide el HttpClient con nombre "`<n>`" (de `<id>`), pero ni la app ni sus features lo declaran con @HttpClientInstance

  **Qué hacer** · Registrar el cliente solicitado en un módulo que cargue la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0162)

## Mappers DTO

- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` debe ser una extensión de primer nivel pública o internal, sin parámetros, genéricos ni suspend

  **Qué hacer** · Ajustar la función a la firma de mapper.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0163)
- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` requiere tipos de receptor y retorno resueltos

  **Qué hacer** · Resolver ambos tipos en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0164)
- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` debe llamarse `<nombre>`

  **Qué hacer** · Usar `to` seguido del nombre simple del retorno.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0165)

## Casos de uso

- Error · Casos de uso

  \[Kore\] @UseCase `<X>` debe llamarse \<Base\>UC

  **Qué hacer** · Darle una base y el sufijo `UC`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0166)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` debe declarar una sola función pública operator fun invoke

  **Qué hacer** · Declarar un solo `invoke` público y operador

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0167)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` debe declarar como private el miembro `<miembro>`

  **Qué hacer** · Hacer privado el miembro o moverlo fuera del caso de uso

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0168)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` admite a lo sumo un parámetro de invoke de una clase del mismo paquete

  **Qué hacer** · Agrupar los datos propios en un parámetro

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0169)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>`: la clase de parámetros `<tipo>` debe llamarse `<nombre esperado>`

  **Qué hacer** · Usar `<Base>Params` para la clase del mismo paquete

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0170)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>`: la clase de resultado `<tipo>` debe llamarse `<nombre esperado>`

  **Qué hacer** · Usar `<Base>Result` también dentro de envoltorios como `Result`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0171)

## Repositorios

- Error · Repositorios

  \[Kore\] @Repository `<X>` debe llamarse \<Base\>RepositoryImpl

  **Qué hacer** · Darle una base y el sufijo `RepositoryImpl`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0172)
- Error · Repositorios

  \[Kore\] @Repository `<X>` debe implementar directamente una única interfaz `<nombre esperado>`

  **Qué hacer** · Implementar directamente una interfaz con el nombre de la clase sin `Impl`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0173)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` va en una implementación @Repository

  **Qué hacer** · Mover la anotación a la implementación del repositorio o su función.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0174)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` va en una implementación @Repository

  **Qué hacer** · Aplicar la anotación a un parámetro de una sobrescritura del repositorio.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0175)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` va en una implementación @Repository

  **Qué hacer** · Aplicar la anotación a una sobrescritura del repositorio.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0176)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` debe sobrescribir una función de `<repositorio>`

  **Qué hacer** · Aplicar la anotación a una sobrescritura del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0177)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` debe sobrescribir una función de `<repositorio>`

  **Qué hacer** · Aplicar la anotación a una sobrescritura del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0178)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` debe sobrescribir una función de `<repositorio>`

  **Qué hacer** · Aplicar la anotación a una sobrescritura del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0179)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` sobra: la función ya pasa directo

  **Qué hacer** · Quitar la anotación redundante.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0180)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` requiere una función en cola

  **Qué hacer** · Usar la anotación en un parámetro de una función en cola.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0181)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` requiere una función en cola

  **Qué hacer** · Usar la anotación en una función en cola.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0182)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>`(`<p>`) requiere un tipo con igualdad estructural

  **Qué hacer** · Usar un tipo admitido y conservar su igualdad y hash durante la llamada.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0183)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` necesita una clase marcadora con nombre calificado

  **Qué hacer** · Declarar un tipo marcador con nombre calificado.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0184)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>`: las funciones con `<marcador>` comparten cola solo si usan los mismos @QueueKey (cantidad y tipos en el mismo orden) o ninguno

  **Qué hacer** · Alinear la cantidad y los tipos de las claves en orden.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0185)
- Error · Repositorios

  \[Kore\] @Repository `<X>` necesita kore-sync: aplica el plugin de Kore o agrega kore-sync al classpath. @Concurrent saca la función de la cola

  **Qué hacer** · Aplicar el plugin o agregar el artefacto al classpath.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0186)
- Error · Repositorios

  \[Kore\] @Repository `<X>` tiene una firma que Kore no puede reproducir: marca la función con @Concurrent

  **Qué hacer** · Marcar la función con `@Concurrent`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0187)
- Error · Repositorios

  \[Kore\] @Repository `<X>` no puede generar `<tipo>`: …

  **Qué hacer** · Resolver el conflicto con el nombre del envoltorio generado.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0188)

## Fuentes de datos

- Error · Fuentes de datos

  \[Kore\] La anotación @DataSource `<X>` debe terminar en DS

  **Qué hacer** · Darle a la anotación el sufijo `DS`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0189)
- Error · Fuentes de datos

  \[Kore\] `<X>` lleva más de una anotación de fuente de datos: `<anotaciones>`

  **Qué hacer** · Dejar una

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0190)
- Error · Fuentes de datos

  \[Kore\] La fuente de datos `<X>` debe terminar en `<sufijo>`

  **Qué hacer** · Terminar el nombre de la clase con el nombre de la anotación

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0191)

## Calificadores de Koin

- Error · Calificadores de Koin

  \[Kore\] @Single: el nombre no puede quedar en blanco. Omítelo para el registro sin nombre

  **Qué hacer** · Omitir `name` o indicar un nombre con al menos un carácter distinto de un espacio.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0192)
- Error · Calificadores de Koin

  \[Kore\] @Factory: el nombre no puede quedar en blanco. Omítelo para el registro sin nombre

  **Qué hacer** · Omitir `name` o indicar un nombre con al menos un carácter distinto de un espacio.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0193)
- Error · Calificadores de Koin

  \[Kore\] @HttpClientInstance: el nombre no puede quedar en blanco. Omítelo para el registro sin nombre

  **Qué hacer** · Omitir `name` para el cliente por defecto o indicar un nombre válido.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0194)
- Error · Calificadores de Koin

  \[Kore\] @Named: el nombre no puede quedar en blanco. Omítelo para el registro sin nombre

  **Qué hacer** · Quitar `@Named` para pedir la dependencia sin nombre o indicar el nombre del registro.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0195)

## @Single y @Factory

- Error · @Single y @Factory

  \[Kore\] `<registro>`: `<tipo>` en binds debe ser un supertipo de la clase

  **Qué hacer** · Dejar solo supertipos de la clase en `binds`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0196)
- Error · @Single y @Factory

  \[Kore\] `<registro>` debe ser una función de primer nivel

  **Qué hacer** · Moverla al primer nivel del archivo

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0197)
- Error · @Single y @Factory

  \[Kore\] `<registro>` debe ser pública o internal: la llama el módulo de Koin generado

  **Qué hacer** · Quitar `private`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0198)
- Error · @Single y @Factory

  \[Kore\] @Single `<X>` no admite parámetros de contexto

  **Qué hacer** · Declarar las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0199)
- Error · @Single y @Factory

  \[Kore\] @Factory `<X>` no admite parámetros de contexto

  **Qué hacer** · Declarar las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0200)
- Error · @Single y @Factory

  \[Kore\] `<registro>` no puede ser de extensión ni genérica

  **Qué hacer** · Usar una función común sin parámetros de tipo

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0201)
- Error · @Single y @Factory

  \[Kore\] `<registro>` no puede ser suspend: Koin la llama desde un bloque sin suspensión

  **Qué hacer** · Quitar `suspend` y hacer el trabajo suspendido después de crear la dependencia

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0202)
- Error · @Single y @Factory

  \[Kore\] `<registro>` no admite binds en una función

  **Qué hacer** · Quitar `binds` y devolver el tipo que se quiere registrar

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0203)
- Error · @Single y @Factory

  \[Kore\] `<registro>` debe devolver un tipo resuelto, no nulo y distinto de Unit y Nothing

  **Qué hacer** · Corregir el tipo de retorno

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0204)
- Error · @Single y @Factory

  \[Kore\] `<registro>` tiene sobrecargas: Kore la llama por su nombre y no puede elegir la anotada. Cámbiale el nombre

  **Qué hacer** · Darle un nombre propio en el paquete

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0205)

## Clases que Kore crea por constructor

- Error · Clases que Kore crea por constructor

  \[Kore\] `<registro>` debe ser una clase concreta

  **Qué hacer** · Declarar una clase que se pueda instanciar

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0206)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registro>` no puede ser genérica ni inner: Koin la crea con su constructor

  **Qué hacer** · Quitar los parámetros de tipo o mover la clase fuera de la instancia que la contiene

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0207)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registro>` debe ser pública o internal: la crea el módulo de Koin generado

  **Qué hacer** · Hacer visibles la clase y las declaraciones que la contienen

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0208)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registro>` necesita un constructor primario: con él lo crea Koin

  **Qué hacer** · Declarar un constructor primario

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0209)
- Error · Clases que Kore crea por constructor

  \[Kore\] El constructor de `<registro>` debe ser público o internal: lo llama el módulo de Koin generado

  **Qué hacer** · Darle visibilidad pública o `internal`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0210)

## Conflictos y duplicados

- Error · Conflictos y duplicados

  \[Kore\] `<X>` lleva más de una anotación de registro de Kore: `<anotaciones>`

  **Qué hacer** · Dejar una anotación de registro

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0211)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` tiene `<anotaciones>` de Kore y @Single de Koin Annotations: quedaría registrada dos veces en Koin

  **Qué hacer** · Quitar el @Single de Koin Annotations

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0212)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` tiene `<anotaciones>` de Kore y @Factory de Koin Annotations: quedaría registrada dos veces en Koin

  **Qué hacer** · Quitar el @Factory de Koin Annotations

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0213)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` tiene `<anotaciones>` de Kore y @KoinViewModel de Koin Annotations: quedaría registrada dos veces en Koin

  **Qué hacer** · Quitar @KoinViewModel. Con @KoreModel se usa el mensaje de la tabla de ViewModels

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0214)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` y `<otras declaraciones>` registran `<tipo>` (`<qualifier>`) en Koin: quedaría solo una

  **Qué hacer** · Dejar un solo registro o distinguirlos con nombres donde la anotación lo permita

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d0215)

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
| Kore (`<proyecto>`) requiere Gradle 9.6.0 o posterior. | Actualizar el wrapper. |
| Kore (`<proyecto>`): el plugin de aplicación no coincide con la capa `<capa>`. Declara `kore { app() }` o mueve el módulo a `:apps:<nombre>`. | Declarar `app()` o usar la ruta de una app. |
| Kore (`<proyecto>`): feature(…) requiere layer(…) si la ruta no identifica una capa. | Declarar `layer(...)` o usar una ruta reconocida. |
| Kore (`<proyecto>`): el design system requiere KSP. Declara el plugin com.google.devtools.ksp. | Dejar KSP disponible para el launcher Android. |
| El nombre de la feature de Kore no puede estar vacío. | Pasar un nombre a `feature(...)`. |

Los diagnósticos de `koreCheckModules` comienzan con `Kore (<proyecto>): <configuración> → <dependencia>.`
y añaden una regla y su corrección.

| Regla | Qué hacer |
| --- | --- |
| fixture solo se admite en configuraciones de test. | Mover la dependencia a un source set de test. |
| core no puede depender de features. / navigation no puede depender de features. | Mover el contrato compartido a `core`. |
| fixture solo puede depender del domain de su feature. | Usar el contrato de su propio `domain`. |
| Una feature no puede depender de ui ni de data de otra feature. | Depender de su `domain`. |
| domain solo puede depender del domain de otras features. | Extraer el contrato a un `domain`. |
| data solo puede depender de domain y core. | Usar un contrato en `domain` o un módulo de `core`. |
| ui solo puede depender de domain, core, navigation y design. | Declarar el contrato en `domain` y conectarlo en `app`. |
| design solo puede depender de core y design. | Mover el contrato a `core` o declarar la capa del destino. |
| `<capa>` no puede depender de design. | Usar `design` desde `ui`, `app` o `navigation`. |

Consulta el [grafo de capas](https://docs.keltam.com/kore/guias/organizacion/#dependencias-de-proyecto).
