# Muestra mínima

Un intent, una acción y una actualización de estado en un ViewModel.

El contrato define qué puede pedir la UI y qué estado lee. El ViewModel anota la función que atiende el intent.

**Contrato**

```kotlin
import com.gucodero.kore.UiIntent
import com.gucodero.kore.UiState

data class CounterState(val count: Int = 0) : UiState

sealed interface CounterIntent : UiIntent {
    data object Increment : CounterIntent
}
```

**ViewModel**

```kotlin
import androidx.lifecycle.SavedStateHandle
import com.gucodero.kore.Action
import com.gucodero.kore.KoreModel
import com.gucodero.kore.KoreViewModel
import com.gucodero.kore.UiEffect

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

KSP genera el despacho de `Increment` hacia `increment()` y el registro del ViewModel en Koin.
Sigue con [ViewModel e intents](https://gucodero.github.io/kore/guias/viewmodel/) para conectarlo a la UI.
