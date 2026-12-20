# Minimal example

One intent, one action and one state update in a ViewModel.

The contract defines what the UI can request and which state it reads. In the ViewModel, annotate the
function that handles the intent.

**Contract**

```kotlin
import com.keltam.kore.UiIntent
import com.keltam.kore.UiState

data class CounterState(val count: Int = 0) : UiState

sealed interface CounterIntent : UiIntent {
    data object Increment : CounterIntent
}
```

**ViewModel**

```kotlin
import androidx.lifecycle.SavedStateHandle
import com.keltam.kore.Action
import com.keltam.kore.KoreModel
import com.keltam.kore.KoreViewModel
import com.keltam.kore.UiEffect

@KoreModel
class CounterViewModel(savedStateHandle: SavedStateHandle) :
    KoreViewModel<CounterState, CounterIntent, UiEffect>(
        savedStateHandle = savedStateHandle,
        defaultUiState = { CounterState() },
    ) {
    @Action(CounterIntent.Increment::class)
    fun increment() {
        setUiState { copy(count = count + 1) }
    }
}
```

KSP generates the code that dispatches `Increment` to `increment()` and registers the ViewModel in Koin.
Continue with [ViewModel and intents](https://docs.keltam.com/kore/guides/viewmodel/) to connect it to the UI.
