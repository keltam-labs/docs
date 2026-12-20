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

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d6f98a595e27)
- Error · Estilo de Kotlin

  \[Kore\] La migración koreNameArguments requiere Kotlin 2.5.x. Versión actual: \<versión\>.

  **Qué hacer** · Ejecuta la migración con Kotlin 2.5.x.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-ff4875945af7)
- Aviso · Estilo de Kotlin

  \[Kore\] E3 desactivado: requiere Kotlin 2.5.x, el proyecto usa \<versión\>.

  **Qué hacer** · Usa Kotlin 2.5.x para activar E3 o silencia el aviso con `kore { namedArguments = false }`.

  **Cuándo sale** · Una vez por build si un módulo solicita E3 con otra versión de Kotlin, incluido el integrado de AGP.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-6cf9421c2027)

## Mocks

- Aviso · Mocks

  \[Kore\] Mokkery desactivado: requiere Kotlin 2.5.x, el proyecto usa \<versión\>.

  **Qué hacer** · Usa Kotlin 2.5.x o desactiva los mocks con `kore { mocks = false }`.

  **Cuándo sale** · Una vez por build si se solicitan mocks con otra versión de Kotlin.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-38f30eb12d37)

## Opciones y descubrimiento

- Error · Opciones y descubrimiento

  \[Kore\] kore.app=false no admite un punto de entrada @Kore

  **Qué hacer** · Declarar la entrada en la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-fd3bc8e07c96)
- Error · Opciones y descubrimiento

  \[Kore\] kore.app=true no admite un punto de entrada @KoreModule

  **Qué hacer** · Reservar `@KoreModule` para una feature.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-47a5732bea10)
- Error · Opciones y descubrimiento

  \[Kore\] kore.app solo acepta true o false

  **Qué hacer** · Usar uno de esos valores.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-babf1273a2df)
- Error · Opciones y descubrimiento

  \[Kore\] kore.start solo acepta true o false

  **Qué hacer** · Usar uno de esos valores.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-200736c68537)
- Error · Opciones y descubrimiento

  \[Kore\] Una app sin @Kore necesita kore.package para generar koreModules

  **Qué hacer** · Configurar `packageName` en el plugin o pasar `kore.package` a KSP.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-cf90b99fd723)
- Error · Opciones y descubrimiento

  \[Kore\] Este módulo Gradle usa Kore pero no tiene punto de entrada: pasa kore.moduleId (lo hace el plugin com.keltam.kore) o declara @KoreModule

  **Qué hacer** · Aplicar el plugin o pasar el id a KSP.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-1e76e57b4aee)
- Error · Opciones y descubrimiento

  \[Kore\] kore.moduleId no puede estar vacío

  **Qué hacer** · Pasar un id único con algún carácter distinto de un espacio en blanco.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-4a37db5db00e)
- Error · Opciones y descubrimiento

  \[Kore\] Varias pistas tienen el mismo id '`<id>`': `<clases>`

  **Qué hacer** · Corregir ids repetidos entre dependencias.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-3c961eb90295)
- Error · Opciones y descubrimiento

  \[Kore\] Varias pistas tienen el mismo nombre de clase `<clase>`: `<ids>`

  **Qué hacer** · Resolver la colisión entre clases generadas de las dependencias.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-0fcede5bd171)
- Error · Opciones y descubrimiento

  \[Kore\] kore.moduleId '`<id>`' entra en conflicto con la pista de '`<otro id>`' (`<clase>`)

  **Qué hacer** · Comprobar si el id o la clase generada se repiten, o si una dependencia ya incluye ese id.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-85308f24c635)
- Error · Opciones y descubrimiento

  \[Kore\] kore.exclude lista `<id>`, pero no se encontró su pista

  **Qué hacer** · Corregir el id o revisar qué dependencias son visibles.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2c4849c3f93a)
- Error · Opciones y descubrimiento

  \[Kore\] kore.exclude no puede quitar `<id>` mientras se incluya `<ids>`: cada una de esas pistas incluye `<id>`

  **Qué hacer** · Excluir también las pistas que lo incluyen o recompilarlas sin esa inclusión.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-4a9ce94887ce)

## Design system

- Error · Design system

  \[Kore\] @KoreTheme requiere una función @Composable

  **Qué hacer** · Agregar `@Composable` a la función.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-dc44983620fc)
- Error · Design system

  \[Kore\] @KoreTheme requiere una función de nivel superior

  **Qué hacer** · Declarar la función fuera de clases y objetos.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-efb58a389b09)
- Error · Design system

  \[Kore\] @KoreTheme requiere una función pública

  **Qué hacer** · Hacer pública la función para que otros módulos puedan llamarla.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-f1146ab7b26a)
- Error · Design system

  \[Kore\] @KoreTheme no admite receptor

  **Qué hacer** · Quitar el receptor de extensión.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-141119db06fd)
- Error · Design system

  \[Kore\] @KoreTheme no admite parámetros de tipo

  **Qué hacer** · Quitar los parámetros de tipo del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-4432852b89a1)
- Error · Design system

  \[Kore\] @KoreTheme no admite parámetros de contexto

  **Qué hacer** · Quitar los parámetros de contexto del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-be7d54fa5faf)
- Error · Design system

  \[Kore\] @KoreTheme tiene sobrecargas: Kore la llama por su nombre y no puede elegir la anotada. Cámbiale el nombre

  **Qué hacer** · Darle al tema un nombre único en el paquete, aunque las otras funciones no tengan `@KoreTheme`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-6e1b2851edcf)
- Error · Design system

  \[Kore\] @KoreTheme requiere content: @Composable () -\> Unit como último parámetro

  **Qué hacer** · Terminar la firma con `content: @Composable () -> Unit`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d1c1a0232a34)
- Error · Design system

  \[Kore\] @KoreTheme requiere valores por defecto antes de content

  **Qué hacer** · Dar un valor por defecto a cada parámetro anterior a `content`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-a411d4aeb40b)
- Error · Design system

  \[Kore\] Solo se admite un @KoreTheme por módulo

  **Qué hacer** · Conservar la anotación solo en el tema de la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-44e6fb228970)
- Error · Design system

  \[Kore\] `<archivo>`:N La lectura directa de `MaterialTheme.colorScheme` usa el tema de Material. Lee los colores del objeto del tema del design system.

  **Qué hacer** · Leer `colors` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-6ff2ed0946a9)
- Error · Design system

  \[Kore\] `<archivo>`:N La lectura directa de `MaterialTheme.typography` usa el tema de Material. Lee la tipografía del objeto del tema del design system.

  **Qué hacer** · Leer `typography` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-37b7bffd2eff)
- Error · Design system

  \[Kore\] `<archivo>`:N La lectura directa de `MaterialTheme.shapes` usa el tema de Material. Lee las formas del objeto del tema del design system.

  **Qué hacer** · Leer `shapes` del tema de marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-0a08d12ba018)
- Error · Design system

  \[Kore\] `<archivo>`:N Color(...) fija un color. Usa un color por rol de `<Prefijo>Theme.colors`.

  **Qué hacer** · Elegir un color semántico del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-dc217e7b8416)
- Error · Design system

  \[Kore\] `<archivo>`:N Color.`<color>` fija un color. Usa un color por rol de `<Prefijo>Theme.colors`.

  **Qué hacer** · Elegir un color semántico del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-86e514881d7c)
- Error · Design system

  \[Kore\] `<archivo>`:N isSystemInDarkTheme() consulta el sistema. Lee `<Prefijo>Theme.isDark`.

  **Qué hacer** · Consultar el modo efectivo del tema.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-386a0b6a6853)
- Error · Design system

  \[Kore\] `<archivo>`:N `<propiedad>` fija una propiedad tipográfica. Usa un rol de `<Prefijo>Theme.typography`.

  **Qué hacer** · Elegir un rol tipográfico de la marca.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-ef33719a5bd5)
- Error · Design system

  \[Kore\] `<archivo>`:N `<forma>`(...) fija una medida. Usa una forma de `<Prefijo>Theme.shapes`.

  **Qué hacer** · Elegir una forma con nombre para la pieza.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-49486c97f47b)
- Error · Design system

  \[Kore\] `<archivo>`:N copy(alpha = …) fija una transparencia. Usa un valor de Alpha con nombre.

  **Qué hacer** · Mover la transparencia a un valor de `Alpha`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-4c0c125c7409)
- Error · Design system

  \[Kore\] `<archivo>`:N @OutsideTheme requiere un motivo no vacío. Explica por qué la pieza queda fuera del tema.

  **Qué hacer** · Añadir el motivo a la excepción.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-34f455aeaff9)
- Error · Design system

  \[Kore\] `<archivo>`:N `<clase>` requiere @Immutable. Anota la clase de colores del componente.

  **Qué hacer** · Añadir `@Immutable` a la clase.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-b863f547e18f)
- Error · Design system

  \[Kore\] `<archivo>`:N `<clase>` requiere object `<objeto>` con fun colors que devuelva `<clase>`. Declara la fábrica de colores del componente.

  **Qué hacer** · Declarar la fábrica con su tipo de retorno exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2542ad53d638)
- Error · Design system

  \[Kore\] `<archivo>`:N `<X>` recibe `<colores>`. Usa los colores propios del componente, `<clase>`.

  **Qué hacer** · Usar la clase de colores del componente.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-fd87f8a4ecf7)

## ViewModels

- Error · ViewModels

  \[Kore\] @KoreModel va sobre una clase

  **Qué hacer** · Ponerla sobre la clase del ViewModel

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-1ef96f4c2d74)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` debe ser una clase concreta

  **Qué hacer** · No puede ser `abstract`, `sealed`, una interfaz ni un `object`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e75f909616e3)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` no puede ser genérica ni inner: Koin la crea con su constructor

  **Qué hacer** · Sacarle los parámetros de tipo, o moverla al primer nivel

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-b710c95aac2a)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` debe ser pública o internal: la crea el módulo de Koin generado

  **Qué hacer** · Hacer públicos o `internal` el ViewModel y todos sus contenedores.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-91e827137ee4)
- Error · ViewModels

  \[Kore\] Los @KoreModel `<clases>` generan el mismo archivo `<archivo>`.kt

  **Qué hacer** · Renombrar una clase o cambiarla de paquete para distinguir los nombres concatenados.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-59ba87713574)
- Error · ViewModels

  \[Kore\] `<X>` tiene @KoreModel y @KoinViewModel: quedaría registrado dos veces en Koin. Quita @KoinViewModel

  **Qué hacer** · Dejar solo `@KoreModel`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-ce078add25da)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` debe extender KoreViewModel

  **Qué hacer** · Extender `KoreViewModel<S, I, E>`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-ad05353d53fb)
- Error · ViewModels

  \[Kore\] No se pudo leer el intent (el segundo tipo de KoreViewModel) de `<X>`

  **Qué hacer** · El tipo `I` no resuelve: suele ser un import que falta

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-a5c28ded1c55)
- Error · ViewModels

  \[Kore\] El intent `<I>` de `<X>` debe ser sealed

  **Qué hacer** · Declararlo `sealed interface` (o `sealed class`)

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-4a12d2906358)
- Error · ViewModels

  \[Kore\] @KoreModel `<X>` necesita un constructor primario: con él lo crea Koin

  **Qué hacer** · Declarar uno

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2bf03b2a06c2)
- Error · ViewModels

  \[Kore\] El constructor de @KoreModel `<X>` debe ser público o internal: lo llama el módulo de Koin generado

  **Qué hacer** · Quitar `private` del constructor

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-cc465f24a24e)

## Acciones

- Error · Acciones

  \[Kore\] La @Action `<X>` no está en una clase con @KoreModel: nadie la llamaría

  **Qué hacer** · Moverla al ViewModel, o anotarlo con `@KoreModel`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e96a0cf05fd6)
- Error · Acciones

  \[Kore\] La @Action `<X>` debe ser pública (ni internal ni private): la llama el código generado

  **Qué hacer** · Quitar el modificador

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e5a06f296d8c)
- Error · Acciones

  \[Kore\] La @Action `<X>` no admite parámetros de contexto

  **Qué hacer** · Inyectar las dependencias en el constructor del ViewModel.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-00de6afc00ed)
- Error · Acciones

  \[Kore\] La @Action `<X>` no puede ser de extensión ni genérica

  **Qué hacer** · Hacerla una función miembro común

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-56252b827211)
- Error · Acciones

  \[Kore\] La @Action `<X>` no nombra ningún intent

  **Qué hacer** · `@Action(Intent::class)`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-225aacefb418)
- Error · Acciones

  \[Kore\] `<I>` en la @Action `<X>` no es un intent de `<Raíz>`

  **Qué hacer** · Nombrar intents del sealed del ViewModel

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-cbee0e5ac020)
- Error · Acciones

  \[Kore\] El parámetro de la @Action `<X>` debe ser `<T>`

  **Qué hacer** · El tipo del intent, o un supertipo común si atiende varios

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-46c48ac018c0)
- Error · Acciones

  \[Kore\] El intent `<I>` tiene más de una @Action en `<X>`

  **Qué hacer** · Dejar una

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-477522dd77f8)
- Error · Acciones

  \[Kore\] Falta la @Action del intent `<I>` en `<X>`

  **Qué hacer** · Agregarla, o cubrirlo con la `@Action` de un sealed que lo contenga

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-cc8848be5a3a)
- Error · Acciones

  \[Kore\] La @Action de `<I>` nunca se llamaría: ya la atiende la @Action de un sealed que lo contiene

  **Qué hacer** · Quitar una de las dos

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-56018a5c1652)

## Navegación

- Error · Navegación

  \[Kore\] @KoreScreen requiere una función @Composable

  **Qué hacer** · Agregar `@Composable` a la función que registra el destino.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-f168c2e6cab7)
- Error · Navegación

  \[Kore\] @KoreScreen no admite parámetros de contexto

  **Qué hacer** · Obtener el contexto dentro del composable.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-58618dc3a377)
- Error · Navegación

  \[Kore\] @KoreScreen requiere un composable de nivel superior accesible, sin receptor ni parámetros de tipo

  **Qué hacer** · Declarar una función de nivel superior pública o internal, sin receptor ni genéricos.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-48282effe942)
- Error · Navegación

  \[Kore\] @KoreScreen tiene sobrecargas: Kore la llama por su nombre y no puede elegir la anotada. Cámbiale el nombre

  **Qué hacer** · Darle a la pantalla un nombre único en el paquete y conservar el sufijo `Screen`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2d59c0a02c71)
- Error · Navegación

  \[Kore\] @KoreScreen requiere un nombre con el formato `<X>Screen`, con una base no vacía

  **Qué hacer** · Usar, por ejemplo, `NotesScreen` para cualquier tipo de destino.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-64abb1cc12ba)
- Error · Navegación

  \[Kore\] @KoreScreen no admite parámetros KoreViewModel. El ViewModel se resuelve por nombre

  **Qué hacer** · Quitar el parámetro y usar `Stateful<XViewModel> { … }`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-f7bf057dec92)
- Error · Navegación

  \[Kore\] No se encontró `<VM>`. Declara el ViewModel en el mismo paquete que `<pantalla>`

  **Qué hacer** · Declarar `<X>ViewModel` en el paquete de `<X>Screen`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e857484405e7)
- Error · Navegación

  \[Kore\] El ViewModel `<VM>` debe ser accesible desde el registro generado

  **Qué hacer** · Usar una clase pública o interna del módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-a80f59a7ec07)
- Error · Navegación

  \[Kore\] `<VM>` debe ser una clase concreta sin genéricos que extienda KoreViewModel

  **Qué hacer** · Declarar una subclase concreta sin parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e9d7fba195b3)
- Error · Navegación

  \[Kore\] Falta @KoreModel en `<VM>`

  **Qué hacer** · Anotar el ViewModel con `@KoreModel`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-83b02cd4c9a5)
- Error · Navegación

  \[Kore\] El parámetro `<P>` de @KoreScreen necesita un valor por defecto

  **Qué hacer** · Agregar un valor por defecto al parámetro.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e8e9d82bfa85)
- Error · Navegación

  \[Kore\] La ruta de @KoreScreen debe ser accesible desde el registro generado

  **Qué hacer** · Declarar un tipo que el registro pueda referenciar.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-3d719a0a257b)
- Error · Navegación

  \[Kore\] La ruta `<R>` de @KoreScreen debe ser @Serializable

  **Qué hacer** · Anotar la ruta y activar la serialización de Kotlin.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-573bf12d143e)
- Error · Navegación

  \[Kore\] La ruta `<R>` de @KoreScreen debe ser una clase concreta sin genéricos o un objeto

  **Qué hacer** · Usar una clase concreta sin parámetros de tipo ni modificador `inner`, o un objeto.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-f0b9f28c2b50)
- Error · Navegación

  \[Kore\] El grafo de @KoreScreen debe ser un objeto KoreGraph accesible

  **Qué hacer** · Declarar un objeto que extienda `KoreGraph`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-672b1ee68f58)
- Error · Navegación

  \[Kore\] Falta deepLink en @KoreScreen. Usa deepLink = "\<patrón\>" o KoreScreen.NO\_LINK

  **Qué hacer** · Declarar el patrón sugerido, adaptarlo o excluir la pantalla con `KoreScreen.NO_LINK`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-4bdce13c6ea6)
- Error · Navegación

  \[Kore\] Patrón deepLink inválido: '\<patrón\>'

  **Qué hacer** · Usar segmentos literales o `{campo}` separados por `/`, sin esquema, host, query ni barra inicial y sin repetir campos.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-73f1185e9285)
- Error · Navegación

  \[Kore\] El campo '\<campo\>' de deepLink no existe en la ruta

  **Qué hacer** · Usar el nombre serial de un campo de la ruta.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e35b1eb10715)
- Error · Navegación

  \[Kore\] El campo obligatorio de deepLink necesita un nombre serial válido como marcador

  **Qué hacer** · Usar un nombre serial que se pueda escribir como `{campo}` en el camino.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-1accb1f39c3a)
- Error · Navegación

  \[Kore\] Faltan campos obligatorios en el camino de deepLink: \<campos\>. Usa deepLink = "\<patrón\>"

  **Qué hacer** · Agregar cada campo sin valor por defecto al camino como `{campo}`. La query admite los campos con valor por defecto.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-a8382af73b02)
- Error · Navegación

  \[Kore\] @WithTransition solo se admite en destinos de tipo Screen

  **Qué hacer** · Aplicar la transición a una pantalla.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-84980f41af7a)
- Error · Navegación

  \[Kore\] @InShell y @NoShell no se pueden usar en la misma pantalla

  **Qué hacer** · Elegir una de las dos anotaciones.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-11cef38ac25f)
- Error · Navegación

  \[Kore\] @Guarded necesita una clave de guard accesible declarada como objeto

  **Qué hacer** · Declarar un objeto accesible que implemente `KoreGuardKey`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-3f1b54068c4d)
- Error · Navegación

  \[Kore\] @Guarded repite la clave `<X>` en la misma pantalla

  **Qué hacer** · Declarar esa clave una vez.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-88e6ac09fd9e)
- Error · Navegación

  \[Kore\] @`<Anotación>` necesita una clave de navegación accesible declarada como objeto

  **Qué hacer** · Declarar una clave visible del tipo que requiere la anotación.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-ceedb63c836e)
- Error · Navegación

  \[Kore\] @KoreGuard requiere una clase que implemente Guard

  **Qué hacer** · Implementar `Guard` en una clase que Koin pueda construir.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-76e0ec71c6b5)
- Error · Navegación

  \[Kore\] @KoreShell no admite parámetros de contexto

  **Qué hacer** · Obtener el contexto dentro del composable.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2fe04c4a07cd)
- Error · Navegación

  \[Kore\] @KoreShell requiere una función @Composable de nivel superior con content: @Composable () -\> Unit y valores por defecto en los otros parámetros

  **Qué hacer** · Ajustar la firma del composable de la Shell.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-6e9867bbab30)
- Error · Navegación

  \[Kore\] @KoreTransition requiere un objeto accesible que implemente NavTransition

  **Qué hacer** · Declarar la implementación como objeto visible.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2e95a6af6978)
- Error · Navegación

  \[Kore\] La clave de navegación `<X>` tiene más de una implementación: `<implementaciones>`

  **Qué hacer** · Conservar una implementación por clave y reservar las claves incorporadas.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-c9b32951294c)
- Error · Navegación

  \[Kore\] Falta la implementación de la clave de navegación `<X>`

  **Qué hacer** · Registrar su implementación e incluir el módulo en la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-bd2d7c8a4107)
- Error · Navegación

  \[Kore\] La ruta `<R>` se registra más de una vez: `<módulos>`

  **Qué hacer** · Conservar un destino por clase de ruta.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-1ebe493b71bd)
- Error · Navegación

  \[Kore\] El nombre serial de ruta '`<X>`' es ambiguo: `<rutas>`

  **Qué hacer** · Asignar nombres seriales distintos con `@SerialName`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-183d8deef332)
- Error · Navegación

  \[Kore\] La @Action `<X>` admite un solo Navigator

  **Qué hacer** · Declarar un único parámetro `Navigator`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-38e3d242f2e3)
- Error · Navegación

  \[Kore\] El Navigator de la @Action `<X>` no puede ser anulable

  **Qué hacer** · Declarar `Navigator` sin `?`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-907860e9acaa)
- Error · Navegación

  \[Kore\] El Navigator de la @Action `<X>` no puede ser vararg

  **Qué hacer** · Quitar `vararg`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-780c2e7db952)
- Error · Navegación

  \[Kore\] El Navigator de la @Action `<X>` debe ir después del intent

  **Qué hacer** · Colocarlo al final de la firma.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-8e4b122b5a6e)
- Error · Navegación

  \[Kore\] La @Action `<X>` recibe el intent o nada, con un Navigator opcional al final

  **Qué hacer** · Ajustar la firma de la acción a esos parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e3e556f367d9)
- Error · Navegación

  \[Kore\] El tipo `<T>` de `<argumento>` en la @Action `<X>` debe ser accesible desde el despacho generado

  **Qué hacer** · Hacer visible el tipo declarado en `navigatesTo` o `returnsResult`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-992c75d82ffe)
- Error · Navegación

  \[Kore\] La ruta `<R>` de navigatesTo en la @Action `<X>` debe ser @Serializable

  **Qué hacer** · Anotar la clase de ruta con `@Serializable`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-15698878694e)
- Error · Navegación

  \[Kore\] Falta kore-navigation para generar el registro de Shells, transiciones y guards

  **Qué hacer** · Agregar `kore-navigation` al módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-6d2f2d9a1152)
- Aviso · Navegación

  \[Kore\] Falta kore-navigation: @KoreScreen se publica en el spec sin generar destinos.

  **Qué hacer** · Agregar `kore-navigation` al módulo para generar destinos.

  **Cuándo sale** · El módulo declara pantallas y carece del artefacto de navegación.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-77e747d291c8)
- Aviso · Navegación

  \[Kore\] El UiState de la pantalla no es @Serializable: el driver solo publica su forma.

  **Qué hacer** · Anotar el estado con `@Serializable` si se necesitan sus valores en el driver.

  **Cuándo sale** · El módulo tiene `kore-driver` y la pantalla expuesta usa un estado sin serializer.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d31081652538)

## Intents serializables

- Aviso · Intents serializables

  \[Kore\] Falta kotlinx-serialization-json en el módulo de `<raíz>`. El despacho por type y JSON queda deshabilitado.

  **Qué hacer** · Agregar `kotlinx-serialization-json` al módulo.

  **Cuándo sale** · La raíz y las variantes concretas son serializables, pero falta la dependencia JSON.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-a67c0a35533b)
- Aviso · Intents serializables

  \[Kore\] La jerarquía de intents `<raíz>` es parcialmente serializable. Falta @Serializable en `<tipos>`. El despacho por type y JSON queda deshabilitado.

  **Qué hacer** · Anotar la raíz sellada y todas las variantes concretas con `@Serializable`.

  **Cuándo sale** · Solo una parte de la jerarquía requerida está anotada.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e9ffdbd83266)
- Aviso · Intents serializables

  \[Kore\] El polimorfismo abierto de `<tipo>` no valida las restricciones de `<subclase>`

  **Qué hacer** · Usar una jerarquía sellada serializable para validar las variantes.

  **Cuándo sale** · KSP ve una subclase con restricciones en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-dc535be6807b)

## Restricciones de campos

- Error · Restricciones de campos

  \[Kore\] `<campo>`: no se puede resolver el tipo del campo con restricciones

  **Qué hacer** · Corregir el tipo o sus imports.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-ff59801c1a0a)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @`<Min o Max>` requiere un entero con signo

  **Qué hacer** · Usar `Byte`, `Short`, `Int` o `Long`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-733093fc57ab)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @Min debe ser menor o igual que @Max

  **Qué hacer** · Ordenar los límites.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-1d006049366b)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @`<DecimalMin o DecimalMax>` requiere un Float o Double

  **Qué hacer** · Usar `Float` o `Double`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-8eb01ffa2555)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @`<DecimalMin o DecimalMax>` requiere un límite finito

  **Qué hacer** · Usar un valor finito.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-b11ac9be49e3)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @DecimalMin debe ser menor o igual que @DecimalMax

  **Qué hacer** · Ordenar los límites.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e908b12cfa47)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @`<Length, Pattern o NotBlank>` requiere un String

  **Qué hacer** · Aplicar la anotación a un `String`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-aeeac4d11d64)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @Size requiere una lista o set

  **Qué hacer** · Aplicar la anotación a una lista o un set.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-76667b22fb70)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @`<Length o Size>` requiere límites no negativos y min ≤ max

  **Qué hacer** · Usar límites no negativos y ordenados.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-3427048ba711)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @Pattern requiere @Length(max = …) en el mismo campo; por ejemplo, @Length(max = 100)

  **Qué hacer** · Agregar un máximo explícito.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-9372fe52b7ad)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @Pattern contiene una regex inválida o fuera del subconjunto común de Kotlin Regex y ECMA-262

  **Qué hacer** · Corregir la sintaxis y usar el subconjunto admitido.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-1a7c3f4bd1a1)
- Error · Restricciones de campos

  \[Kore\] `<campo>`: @Pattern contiene una regex con riesgo de backtracking catastrófico: grupo cuantificado con cuantificadores internos o alternativas que pueden solaparse

  **Qué hacer** · Acotar la repetición externa o simplificar el grupo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-c3cf0b6bf667)

## Clientes HTTP de Ktor

- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance va sobre una función que devuelve HttpClient

  **Qué hacer** · Anotar la función que crea el cliente

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-0c0420a2b56f)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` debe ser una función de primer nivel

  **Qué hacer** · Moverla fuera de la clase o del objeto

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-cab287abeb82)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` debe ser pública o internal: la llama el módulo de Koin generado

  **Qué hacer** · Darle visibilidad pública o interna

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-6d4dabc6f904)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` no admite parámetros de contexto

  **Qué hacer** · Declarar las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-afee79ce6dd8)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` no puede ser de extensión ni genérica

  **Qué hacer** · Quitar el receptor y los parámetros de tipo

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-5d43bbeef829)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` no puede ser suspend: Koin la llama desde un bloque sin suspensión

  **Qué hacer** · Crear el cliente desde una función sin suspensión

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-3156c408fbdb)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` debe devolver HttpClient

  **Qué hacer** · Devolver el tipo de Ktor sin nulabilidad

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-ad5f3a1b9375)
- Error · Clientes HTTP de Ktor

  \[Kore\] @HttpClientInstance `<X>` tiene sobrecargas

  **Qué hacer** · Darle un nombre único en el paquete

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-3324118ad0ae)
- Error · Clientes HTTP de Ktor

  \[Kore\] El HttpClient por defecto se declara más de una vez: …

  **Qué hacer** · Dar un nombre a los demás clientes

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-b7af23534bf9)
- Error · Clientes HTTP de Ktor

  \[Kore\] El HttpClient con nombre "`<n>`" se declara más de una vez: …

  **Qué hacer** · Cambiar uno de los nombres que enumera el diagnóstico

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-c53572d4ea69)

## Fuentes remotas HTTP

- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` necesita kore-networking. Activa networking() en el plugin de Kore

  **Qué hacer** · Activar `networking()`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-64ec35cde19e)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` debe llamarse \<Base\>RemoteDS

  **Qué hacer** · Dar el sufijo `RemoteDS` a la interfaz.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-098f592c24eb)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere una interfaz pública o internal accesible y sin genéricos

  **Qué hacer** · Declarar una interfaz accesible sin parámetros de tipo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-bf6a165adf74)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` no admite propiedades

  **Qué hacer** · Declarar operaciones mediante funciones.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2b536946d401)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` solo admite client en una interfaz

  **Qué hacer** · Quitar `client` de la clase.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-939a4610cef2)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` debe ser suspend

  **Qué hacer** · Declarar la función con `suspend`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-6dbe2cf14183)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere una función accesible, sin receptor, genéricos ni parámetros de contexto

  **Qué hacer** · Ajustar la firma del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-834f086a8e06)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere exactamente una anotación de método HTTP

  **Qué hacer** · Elegir un método HTTP.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-0c97c404b704)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` debe devolver NetworkOutput\<T\>

  **Qué hacer** · Usar `NetworkOutput<T>` o `Output<T, NetworkError>`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d7c00f07e2c9)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere parámetros con nombre

  **Qué hacer** · Declarar los nombres de los parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-76332e406e35)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` el parámetro `<p>` requiere exactamente una anotación HTTP de parámetro

  **Qué hacer** · Elegir una entre `@Path`, `@Query`, `@Header`, `@Body` y `@Url`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-368918c07c51)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` no puede resolver el tipo de `<p>`

  **Qué hacer** · Resolver el tipo del parámetro en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-c78d7a5d9a69)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` el parámetro `<p>` no admite vararg

  **Qué hacer** · Usar un parámetro regular. Para `@Query` se admite un `Iterable`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-daad85e86554)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Path requiere un parámetro no nulo

  **Qué hacer** · Quitar la nulabilidad del segmento.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-4afa7c4bc64e)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Url requiere un String o Url no nulo

  **Qué hacer** · Usar uno de esos tipos para la URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-b528a6ccc621)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Header tiene un nombre inválido: `<nombre>`

  **Qué hacer** · Usar un nombre de cabecera HTTP válido.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-a6821001521b)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` admite un solo @Url

  **Qué hacer** · Conservar un parámetro de URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-fff2b30cc3b6)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Url requiere una ruta vacía

  **Qué hacer** · Omitir la ruta del método HTTP.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-c653be1356ff)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` una ruta vacía requiere @Url

  **Qué hacer** · Declarar una ruta relativa o una URL dinámica.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2d122ba6b07b)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere una ruta relativa a la URL base, sin / inicial

  **Qué hacer** · Usar una ruta como `notes/{id}`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2f3d5223d83b)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere una ruta HTTP relativa con marcadores {nombre}

  **Qué hacer** · Mover la URL completa a `@Url` y los parámetros de consulta a `@Query`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-f59edc42c6dd)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` repite un nombre de @Path

  **Qué hacer** · Usar un parámetro por marcador.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-a81c981257a0)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` tiene marcadores sin @Path: …

  **Qué hacer** · Añadir el parámetro que reemplaza cada marcador.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e2725be6ebce)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` tiene @Path sin marcador: …

  **Qué hacer** · Añadir los marcadores a la ruta o ajustar los parámetros.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-c5d6b98e50bc)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` admite un solo @Body

  **Qué hacer** · Agrupar los campos del cuerpo en un DTO.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-342b6bd89355)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Get no admite @Body

  **Qué hacer** · Usar parámetros de consulta o un método que admita cuerpo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-073fa3bffd18)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` @Delete no admite @Body

  **Qué hacer** · Usar parámetros de ruta o un método que admita cuerpo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e33d66f1145b)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` tiene un @Headers mal formado: `<cabecera>`. Usa "Nombre: valor"

  **Qué hacer** · Ajustar el formato y el nombre de la cabecera fija.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-322d2717d833)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere un @Body serializable. Declara @DtoMapper fun … con retorno serializable

  **Qué hacer** · Usar un tipo serializable o convertir el cuerpo con un mapper.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-3dcf495adf32)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` requiere una respuesta serializable. Declara @DtoMapper fun … con receptor serializable

  **Qué hacer** · Usar un tipo serializable o convertir la respuesta con un mapper.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-767201505445)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` tiene un @DtoMapper de respuesta ambiguo: …

  **Qué hacer** · Conservar un mapper para ese retorno exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-fa537b70882e)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` tiene un @DtoMapper de cuerpo ambiguo: …

  **Qué hacer** · Conservar un mapper para ese receptor exacto.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-90da08d3bde1)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` pide el HttpClient por defecto (de `<id>`), pero ni la app ni sus features lo declaran con @HttpClientInstance

  **Qué hacer** · Registrar el cliente por defecto o seleccionar un cliente con nombre.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-97008e46c40c)
- Error · Fuentes remotas HTTP

  \[Kore\] @RemoteDS `<X>` pide el HttpClient con nombre "`<n>`" (de `<id>`), pero ni la app ni sus features lo declaran con @HttpClientInstance

  **Qué hacer** · Registrar el cliente solicitado en un módulo que cargue la app.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-07f4f36b2f07)

## Mappers DTO

- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` debe ser una extensión de primer nivel pública o internal, sin parámetros, genéricos ni suspend

  **Qué hacer** · Ajustar la función a la firma de mapper.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-189a48a650e3)
- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` requiere tipos de receptor y retorno resueltos

  **Qué hacer** · Resolver ambos tipos en el módulo.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-dfeb7cfb6603)
- Error · Mappers DTO

  \[Kore\] @DtoMapper `<X>` debe llamarse `<nombre>`

  **Qué hacer** · Usar `to` seguido del nombre simple del retorno.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-3654aaa3768c)

## Casos de uso

- Error · Casos de uso

  \[Kore\] @UseCase `<X>` debe llamarse \<Base\>UC

  **Qué hacer** · Darle una base y el sufijo `UC`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e7c78b507995)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` debe declarar una sola función pública operator fun invoke

  **Qué hacer** · Declarar un solo `invoke` público y operador

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-87484714bea1)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` debe declarar como private el miembro `<miembro>`

  **Qué hacer** · Hacer privado el miembro o moverlo fuera del caso de uso

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d45bd1cd7d53)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>` admite a lo sumo un parámetro de invoke de una clase del mismo paquete

  **Qué hacer** · Agrupar los datos propios en un parámetro

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-89300601f702)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>`: la clase de parámetros `<tipo>` debe llamarse `<nombre esperado>`

  **Qué hacer** · Usar `<Base>Params` para la clase del mismo paquete

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-38b08ee3cba8)
- Error · Casos de uso

  \[Kore\] @UseCase `<X>`: la clase de resultado `<tipo>` debe llamarse `<nombre esperado>`

  **Qué hacer** · Usar `<Base>Result` también dentro de envoltorios como `Result`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2f7bf866f030)

## Repositorios

- Error · Repositorios

  \[Kore\] @Repository `<X>` debe llamarse \<Base\>RepositoryImpl

  **Qué hacer** · Darle una base y el sufijo `RepositoryImpl`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-f7907b2bf021)
- Error · Repositorios

  \[Kore\] @Repository `<X>` debe implementar directamente una única interfaz `<nombre esperado>`

  **Qué hacer** · Implementar directamente una interfaz con el nombre de la clase sin `Impl`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-3b62a2e6f8b9)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` va en una implementación @Repository

  **Qué hacer** · Mover la anotación a la implementación del repositorio o su función.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-9950c934dd51)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` va en una implementación @Repository

  **Qué hacer** · Aplicar la anotación a un parámetro de una sobrescritura del repositorio.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-0d073359fb4b)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` va en una implementación @Repository

  **Qué hacer** · Aplicar la anotación a una sobrescritura del repositorio.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-af0c1cb2e4cc)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` debe sobrescribir una función de `<repositorio>`

  **Qué hacer** · Aplicar la anotación a una sobrescritura del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-0cf2250f333d)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` debe sobrescribir una función de `<repositorio>`

  **Qué hacer** · Aplicar la anotación a una sobrescritura del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-81081afa0456)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` debe sobrescribir una función de `<repositorio>`

  **Qué hacer** · Aplicar la anotación a una sobrescritura del contrato.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-4484f6372c8e)
- Error · Repositorios

  \[Kore\] @Concurrent `<X>` sobra: la función ya pasa directo

  **Qué hacer** · Quitar la anotación redundante.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-87c66c4b8f7f)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>` requiere una función en cola

  **Qué hacer** · Usar la anotación en un parámetro de una función en cola.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-483b98b7a9d2)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` requiere una función en cola

  **Qué hacer** · Usar la anotación en una función en cola.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-34e41b5cc0b6)
- Error · Repositorios

  \[Kore\] @QueueKey `<X>`(`<p>`) requiere un tipo con igualdad estructural

  **Qué hacer** · Usar un tipo admitido y conservar su igualdad y hash durante la llamada.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-590c50b134ea)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>` necesita una clase marcadora con nombre calificado

  **Qué hacer** · Declarar un tipo marcador con nombre calificado.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-7f2222cdf0cf)
- Error · Repositorios

  \[Kore\] @SharedQueue `<X>`: las funciones con `<marcador>` comparten cola solo si usan los mismos @QueueKey (cantidad y tipos en el mismo orden) o ninguno

  **Qué hacer** · Alinear la cantidad y los tipos de las claves en orden.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-1da93e41b575)
- Error · Repositorios

  \[Kore\] @Repository `<X>` necesita kore-sync: aplica el plugin de Kore o agrega kore-sync al classpath. @Concurrent saca la función de la cola

  **Qué hacer** · Aplicar el plugin o agregar el artefacto al classpath.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-ebe5a1352d4a)
- Error · Repositorios

  \[Kore\] @Repository `<X>` tiene una firma que Kore no puede reproducir: marca la función con @Concurrent

  **Qué hacer** · Marcar la función con `@Concurrent`.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-5bf79ce20b95)
- Error · Repositorios

  \[Kore\] @Repository `<X>` no puede generar `<tipo>`: …

  **Qué hacer** · Resolver el conflicto con el nombre del envoltorio generado.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-18d4655d5656)

## Fuentes de datos

- Error · Fuentes de datos

  \[Kore\] La anotación @DataSource `<X>` debe terminar en DS

  **Qué hacer** · Darle a la anotación el sufijo `DS`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-d47518fb6326)
- Error · Fuentes de datos

  \[Kore\] `<X>` lleva más de una anotación de fuente de datos: `<anotaciones>`

  **Qué hacer** · Dejar una

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-a13ff455d59d)
- Error · Fuentes de datos

  \[Kore\] La fuente de datos `<X>` debe terminar en `<sufijo>`

  **Qué hacer** · Terminar el nombre de la clase con el nombre de la anotación

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e1261437302b)

## Calificadores de Koin

- Error · Calificadores de Koin

  \[Kore\] @Single: el nombre no puede quedar en blanco. Omítelo para el registro sin nombre

  **Qué hacer** · Omitir `name` o indicar un nombre con al menos un carácter distinto de un espacio.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-2fc1e9b32c04)
- Error · Calificadores de Koin

  \[Kore\] @Factory: el nombre no puede quedar en blanco. Omítelo para el registro sin nombre

  **Qué hacer** · Omitir `name` o indicar un nombre con al menos un carácter distinto de un espacio.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-0a59e68c6af2)
- Error · Calificadores de Koin

  \[Kore\] @HttpClientInstance: el nombre no puede quedar en blanco. Omítelo para el registro sin nombre

  **Qué hacer** · Omitir `name` para el cliente por defecto o indicar un nombre válido.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-eb20cd82e2da)
- Error · Calificadores de Koin

  \[Kore\] @Named: el nombre no puede quedar en blanco. Omítelo para el registro sin nombre

  **Qué hacer** · Quitar `@Named` para pedir la dependencia sin nombre o indicar el nombre del registro.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-02781de5c618)

## @Single y @Factory

- Error · @Single y @Factory

  \[Kore\] `<registro>`: `<tipo>` en binds debe ser un supertipo de la clase

  **Qué hacer** · Dejar solo supertipos de la clase en `binds`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-4d748a4fc130)
- Error · @Single y @Factory

  \[Kore\] `<registro>` debe ser una función de primer nivel

  **Qué hacer** · Moverla al primer nivel del archivo

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-088a2f070806)
- Error · @Single y @Factory

  \[Kore\] `<registro>` debe ser pública o internal: la llama el módulo de Koin generado

  **Qué hacer** · Quitar `private`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-74ca938bdc1a)
- Error · @Single y @Factory

  \[Kore\] @Single `<X>` no admite parámetros de contexto

  **Qué hacer** · Declarar las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-987c8cca9380)
- Error · @Single y @Factory

  \[Kore\] @Factory `<X>` no admite parámetros de contexto

  **Qué hacer** · Declarar las dependencias como parámetros ordinarios.

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-99bfc9b5b885)
- Error · @Single y @Factory

  \[Kore\] `<registro>` no puede ser de extensión ni genérica

  **Qué hacer** · Usar una función común sin parámetros de tipo

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-0f4e0cdddb56)
- Error · @Single y @Factory

  \[Kore\] `<registro>` no puede ser suspend: Koin la llama desde un bloque sin suspensión

  **Qué hacer** · Quitar `suspend` y hacer el trabajo suspendido después de crear la dependencia

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-42fc97418e08)
- Error · @Single y @Factory

  \[Kore\] `<registro>` no admite binds en una función

  **Qué hacer** · Quitar `binds` y devolver el tipo que se quiere registrar

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-70340ad92df5)
- Error · @Single y @Factory

  \[Kore\] `<registro>` debe devolver un tipo resuelto, no nulo y distinto de Unit y Nothing

  **Qué hacer** · Corregir el tipo de retorno

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-96a4b26d698c)
- Error · @Single y @Factory

  \[Kore\] `<registro>` tiene sobrecargas: Kore la llama por su nombre y no puede elegir la anotada. Cámbiale el nombre

  **Qué hacer** · Darle un nombre propio en el paquete

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-b56860448048)

## Clases que Kore crea por constructor

- Error · Clases que Kore crea por constructor

  \[Kore\] `<registro>` debe ser una clase concreta

  **Qué hacer** · Declarar una clase que se pueda instanciar

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-97d24e4a227b)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registro>` no puede ser genérica ni inner: Koin la crea con su constructor

  **Qué hacer** · Quitar los parámetros de tipo o mover la clase fuera de la instancia que la contiene

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-e6f9355008fa)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registro>` debe ser pública o internal: la crea el módulo de Koin generado

  **Qué hacer** · Hacer visibles la clase y las declaraciones que la contienen

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-8606ce0d90f2)
- Error · Clases que Kore crea por constructor

  \[Kore\] `<registro>` necesita un constructor primario: con él lo crea Koin

  **Qué hacer** · Declarar un constructor primario

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-5d8a6f50936f)
- Error · Clases que Kore crea por constructor

  \[Kore\] El constructor de `<registro>` debe ser público o internal: lo llama el módulo de Koin generado

  **Qué hacer** · Darle visibilidad pública o `internal`

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-7a9bfa5f0188)

## Conflictos y duplicados

- Error · Conflictos y duplicados

  \[Kore\] `<X>` lleva más de una anotación de registro de Kore: `<anotaciones>`

  **Qué hacer** · Dejar una anotación de registro

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-a4cf7d6dab86)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` tiene `<anotaciones>` de Kore y @Single de Koin Annotations: quedaría registrada dos veces en Koin

  **Qué hacer** · Quitar el @Single de Koin Annotations

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-bf93a0af4b89)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` tiene `<anotaciones>` de Kore y @Factory de Koin Annotations: quedaría registrada dos veces en Koin

  **Qué hacer** · Quitar el @Factory de Koin Annotations

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-9482a4754a17)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` tiene `<anotaciones>` de Kore y @KoinViewModel de Koin Annotations: quedaría registrada dos veces en Koin

  **Qué hacer** · Quitar @KoinViewModel. Con @KoreModel se usa el mensaje de la tabla de ViewModels

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-4091965914b1)
- Error · Conflictos y duplicados

  \[Kore\] `<X>` y `<otras declaraciones>` registran `<tipo>` (`<qualifier>`) en Koin: quedaría solo una

  **Qué hacer** · Dejar un solo registro o distinguirlos con nombres donde la anotación lo permita

  [Enlace al mensaje](https://docs.keltam.com/kore/referencia/errores/#kore-ae7e01267f12)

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
