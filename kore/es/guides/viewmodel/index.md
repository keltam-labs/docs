# ViewModel y acciones

Conecta los intents con sus acciones y aplica un filtro cuando el usuario deja de escribir.

## El contrato y el despacho

`NotesViewModel` extiende `KoreViewModel<NotesUiState, NotesUiIntent, NotesUiEffect>`. Su constructor
recibe un `SavedStateHandle`, el caso de uso para agregar una nota y el repositorio. El bloque
`defaultUiState` crea el estado inicial. Con `@KoreModel`, Kore genera el registro en Koin y conecta
el código de despacho de intents al crear el ViewModel.

Usa `@Action` para indicar qué función atiende los cambios del borrador.

```kotlin
@Action(NotesUiIntent.UpdateDraft::class)
fun updateDraft(intent: NotesUiIntent.UpdateDraft) {
    setUiState { copy(draft = intent.text) }
}
```

Declara los intents en una jerarquía sellada. Cada intent concreto debe llegar a una sola acción,
directamente o por medio de un antecesor sellado. Cada acción debe atender al menos un intent concreto.

Anota con `@Action` una función miembro pública. Puede ser `suspend`, pero no puede declarar parámetros
de tipo, receptor de extensión ni parámetros de contexto. Si recibe un intent, el parámetro debe
admitir todos los intents que atiende la acción y no puede aceptar `null`. También puedes omitirlo,
como hace `load()` con `Initialization` y `Reload`. La acción puede recibir un `Navigator` como último parámetro.

## Contexto de corrutina

Instala un `KoreContextProvider` en `KoreContexts.provider` antes de `startKore`. Por ejemplo, usa
`kotlinx.coroutines.CoroutineName` para identificar las corrutinas en el depurador.

```kotlin
KoreContexts.provider = object : KoreContextProvider {
    override fun viewModelContext(viewModel: String): CoroutineContext = CoroutineName(name = viewModel)

    override fun actionContext(
        viewModel: String,
        action: String,
    ): CoroutineContext = CoroutineName(name = "$viewModel.$action")
}
```

Kore llama a `viewModelContext` una vez, cuando Koin conecta el despacho. Los siguientes
`viewModelScope.launch` y los intents que esperaban la conexión heredan esos elementos.
Las corrutinas que ya se ejecutaban en `init` conservan su contexto original.

El despacho generado vuelve a leer el proveedor en cada acción y le pasa el nombre calificado de
la clase y el nombre de la función. En este ejemplo, la acción y sus corrutinas hijas estructuradas
ven el nombre de la acción. Un `viewModelScope.launch` dentro de la acción sigue viendo el nombre
del ViewModel. Usa claves distintas para conservar ambos valores o crea una traza nueva en
`actionContext` para cada llamada.

Kore descarta el `Job`, el `ContinuationInterceptor` (incluido el dispatcher) y el
`CoroutineExceptionHandler` de ambos métodos. Si falla `viewModelContext`, Kore informa a
`UncaughtIntentErrors` y el ViewModel sigue funcionando sin elementos adicionales. Si falla
`actionContext`, Kore omite esa ejecución y trata el error como si lo hubiera lanzado la acción.

## Reducir el estado y esperar al último gesto

```kotlin
private val applyFilter = singleJobHandler()
```

```kotlin
/** El filtro se escribe al instante, pero se aplica cuando el usuario deja de teclear. */
@Action(NotesUiIntent.UpdateFilter::class)
fun updateFilter(intent: NotesUiIntent.UpdateFilter) {
    setUiState { copy(filter = intent.text) }
    applyFilter { setUiState { copy(appliedFilter = filter.trim()) } }
}
```

Coloca ambos fragmentos dentro de `NotesViewModel`. Cada cambio actualiza `filter` de inmediato.
La extensión `singleJobHandler()` crea un `SingleJobHandler` ligado a `viewModelScope`. Cada llamada
a `applyFilter` cancela el trabajo anterior y reinicia la espera de 350 ms. Cuando dejas de escribir
durante ese intervalo, `applyFilter` quita los espacios de los extremos y actualiza `appliedFilter`.
La próxima vez que leas `visibleNotes`, la lista reflejará ese filtro.

El bloque que pasas a `setUiState { }` usa el estado actual como receptor y devuelve el siguiente.
Kore puede ejecutar este reductor más de una vez. Evita los efectos secundarios y espera a que terminen
las llamadas a funciones de suspensión antes de llamar a `setUiState`.

Puedes llamar a `execUiIntent` desde cualquier hilo. Para cambiar el estado o llamar a `applyFilter`,
usa el despachador `main` del ViewModel. Los intents empiezan en orden, cada uno en su propia
corrutina. Si la acción de guardar se suspende, el usuario puede empezar a escribir otra nota.
Por eso la demo solo vacía el campo si al terminar de guardar aún contiene el texto enviado.

Conecta la pantalla en [Compose](https://docs.keltam.com/kore/es/guides/compose/) o revisa las [reglas del procesador](https://docs.keltam.com/kore/es/reference/errors/).
