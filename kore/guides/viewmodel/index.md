# ViewModel and actions

Connect intents to actions and apply a filter when the user stops typing.

## Contract and dispatch

`NotesViewModel` extends `KoreViewModel<NotesUiState, NotesUiIntent, NotesUiEffect>`. Its constructor
takes a `SavedStateHandle`, the use case that adds a note and the repository. The `defaultUiState`
lambda builds the initial state. With `@KoreModel`, Kore generates a Koin registration that
connects the intent dispatcher when Koin creates the view model.

Use `@Action` to specify which function handles draft edits.

```kotlin
@Action(NotesUiIntent.UpdateDraft::class)
fun updateDraft(intent: NotesUiIntent.UpdateDraft) {
    setUiState { copy(draft = intent.text) }
}
```

Declare a sealed intent hierarchy. Each concrete intent must reach exactly one action, either
directly or through a sealed ancestor. Every action must handle at least one concrete intent.

Annotate a public member function with `@Action`. It can be `suspend`, but it can’t declare type
parameters, an extension receiver or context parameters. If the function takes an intent, its type must be
non-nullable and accept every intent the action handles. You can omit it, as `load()` does for `Initialization`
and `Reload`. An action can also take a `Navigator` as its last parameter.

## Coroutine context

Install a `KoreContextProvider` in `KoreContexts.provider` before `startKore`. For example, use
`kotlinx.coroutines.CoroutineName` to label coroutines in a debugger.

```kotlin
KoreContexts.provider = object : KoreContextProvider {
    override fun viewModelContext(viewModel: String): CoroutineContext = CoroutineName(name = viewModel)

    override fun actionContext(
        viewModel: String,
        action: String,
    ): CoroutineContext = CoroutineName(name = "$viewModel.$action")
}
```

Kore calls `viewModelContext` once when Koin binds dispatch. Subsequent `viewModelScope.launch` calls
and intents already waiting for binding inherit the elements. Coroutines already running in `init`
keep their original context.

Generated dispatch reads the provider again for every action, passing the qualified class name and
the function name. The action and its structured children see the action name in this example.
A `viewModelScope.launch` inside the action still sees the view model name. Use distinct element
keys to keep both values, or create a fresh trace in `actionContext` for each call.

Kore ignores `Job`, `ContinuationInterceptor` (including dispatchers) and `CoroutineExceptionHandler`
from either method. If `viewModelContext` fails, Kore reports it to `UncaughtIntentErrors` and the
view model works without extra elements. If `actionContext` fails, Kore skips that execution and
handles the error as if the action had thrown it.

## Reduce state and wait for the last gesture

```kotlin
private val applyFilter = singleJobHandler()
```

```kotlin
/** The filter updates immediately and takes effect when the user stops typing. */
@Action(NotesUiIntent.UpdateFilter::class)
fun updateFilter(intent: NotesUiIntent.UpdateFilter) {
    setUiState { copy(filter = intent.text) }
    applyFilter { setUiState { copy(appliedFilter = filter.trim()) } }
}
```

Put both snippets inside `NotesViewModel`. Each edit updates `filter` immediately.
`singleJobHandler()` creates a `SingleJobHandler` tied to `viewModelScope`. Each call to `applyFilter`
cancels the previous job and starts a fresh 350 ms delay. Once you stop typing for that long,
the handler trims the text and updates `appliedFilter`. The next read of `visibleNotes` uses that filter.

The reducer you pass to `setUiState { }` takes the current state as its receiver and returns the
next state. Kore may run it more than once, so keep it pure. Finish any suspending calls first.

You can call `execUiIntent` from any thread. Update state and call the handler on the view model’s
`main` dispatcher. Intents start in order, each in its own coroutine. If a save suspends, the user
can start typing another note. That’s why the demo clears the field after saving only if it still
contains the submitted text.

Connect the screen in [Compose](https://docs.keltam.com/kore/guides/compose/) or review the [processor rules](https://docs.keltam.com/kore/reference/errors/).
