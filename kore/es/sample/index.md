# Ejemplo mínimo

Cómo incrementar un contador con un intent y una acción en un ViewModel.

El contrato de la pantalla define el valor que muestra el contador (`count`) y el intent que envía
la interfaz para incrementarlo (`Increment`). En `CounterViewModel`, usa `@Action` para indicar qué
función atiende ese intent. Coloca los dos ejemplos en archivos distintos del mismo paquete.

**Contrato**

```kotlin
import com.keltam.kore.UiIntent
import com.keltam.kore.UiState

data class CounterState(
    val count: Int = 0,
) : UiState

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
class CounterViewModel(
    savedStateHandle: SavedStateHandle,
) : KoreViewModel<CounterState, CounterIntent, UiEffect>(
    savedStateHandle = savedStateHandle,
    defaultUiState = { CounterState() },
) {
    @Action(CounterIntent.Increment::class)
    fun increment() {
        setUiState { copy(count = count + 1) }
    }
}
```

KSP genera el código que registra `CounterViewModel` en Koin y despacha `Increment` a `increment()`.
Cada vez que recibe el intent, `increment()` suma uno a `count` con `setUiState`.
Consulta [ViewModel e intents](https://docs.keltam.com/kore/es/guides/viewmodel/) para conectar el contador a la interfaz.
