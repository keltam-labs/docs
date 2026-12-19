# Efectos

Después de agregar una tarea, queremos devolver el foco al campo. El ViewModel solicita esa operación
con `FocusDraft` una vez que la tarea ya está en la lista. En el próximo paso la ventana atenderá el efecto.

## Emite después de guardar

`TasksEffect` declara el mensaje que recibe la pantalla. La acción lo envía con `send()` cuando acepta
el título. El borrador y la lista siguen en el estado para que Compose pueda volver a dibujarlos.

Cambios respecto de 03-estado-intents+4−1

```kotlin
29 líneas sin cambios
package tutorial

import androidx.lifecycle.SavedStateHandle
import com.keltam.kore.Action
import com.keltam.kore.KoreModel
import com.keltam.kore.KoreViewModel
import com.keltam.kore.UiEffect
import com.keltam.kore.UiIntent
import com.keltam.kore.UiState

data class Task(
    val id: Int,
    val title: String,
)

data class TasksState(
    val ready: Boolean = false,
    val tasks: List<Task> = emptyList(),
    val draft: String = "",
) : UiState

sealed interface TasksIntent : UiIntent {
    data object Init : TasksIntent

    data class Draft(
        val title: String,
    ) : TasksIntent

    data object Add : TasksIntent
}

sealed interface TasksEffect : UiEffect
sealed interface TasksEffect : UiEffect {
    data object FocusDraft : TasksEffect
}

@KoreModel
44 líneas sin cambios
class TasksViewModel(
    handle: SavedStateHandle,
) : KoreViewModel<TasksState, TasksIntent, TasksEffect>(
    savedStateHandle = handle,
    defaultUiState = { TasksState() },
) {
    private var nextId = 3

    @Action(TasksIntent.Init::class)
    fun initialize() {
        setUiState {
            copy(
                ready = true,
                tasks = listOf(
                    Task(
                        id = 1,
                        title = "Comprar pan",
                    ),
                    Task(
                        id = 2,
                        title = "Regar las plantas",
                    ),
                ),
            )
        }
    }

    @Action(TasksIntent.Draft::class)
    fun draft(intent: TasksIntent.Draft) {
        setUiState { copy(draft = intent.title) }
    }

    @Action(TasksIntent.Add::class)
    fun add() {
        val title = uiState.draft.trim()
        if (title.isNotEmpty()) {
            val task = Task(
                id = nextId++,
                title = title,
            )
            setUiState {
                copy(
                    tasks = tasks + task,
                    draft = "",
                )
            }
            TasksEffect.FocusDraft.send()
        }
    }
}
```

La [guía de conceptos MVI](https://docs.keltam.com/kore/guias/conceptos/) describe el papel de los efectos.

## Pruébalo

Abre `add` y observa `FocusDraft` junto a la lista actualizada.

EventoEscribir y agregar una tarea · local-initEscribir y agregar una tarea · draftEscribir y agregar una tarea · addEscribir y agregar una tarea · empty-addEscribir y agregar una tarea · second-draftEscribir y agregar una tarea · second-add

Escribir y agregar una tarea · `local-init`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `initialize`

Estado nuevo

`draft`

```
""
```

`ready`Modificado

```
true
```

`tasks`Modificado

```
[
  {
    "id": 1,
    "title": "Comprar pan"
  },
  {
    "id": 2,
    "title": "Regar las plantas"
  }
]
```

Estado anterior y diferencias

```
{
  "draft": "",
  "ready": false,
  "tasks": []
}
```

- Modificado · `ready`

  ```
  false → true
  ```
- Modificado · `tasks`

  ```
  [] → [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar las plantas"
    }
  ]
  ```

Efectos en orden

Ninguno.

Cambios de substates

Ninguno.

Escribir y agregar una tarea · `draft`

Interfaz · `TasksViewModel`

`Draft` → `draft`

```
{
  "title": "Ordenar el escritorio"
}
```

Estado nuevo

`draft`Modificado

```
"Ordenar el escritorio"
```

`ready`

```
true
```

`tasks`

```
[
  {
    "id": 1,
    "title": "Comprar pan"
  },
  {
    "id": 2,
    "title": "Regar las plantas"
  }
]
```

Estado anterior y diferencias

```
{
  "draft": "",
  "ready": true,
  "tasks": [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar las plantas"
    }
  ]
}
```

- Modificado · `draft`

  ```
  "" → "Ordenar el escritorio"
  ```

Efectos en orden

Ninguno.

Cambios de substates

Ninguno.

Escribir y agregar una tarea · `add`

Interfaz · `TasksViewModel`

`Add` → `add`

Estado nuevo

`draft`Modificado

```
""
```

`ready`

```
true
```

`tasks`Modificado

```
[
  {
    "id": 1,
    "title": "Comprar pan"
  },
  {
    "id": 2,
    "title": "Regar las plantas"
  },
  {
    "id": 3,
    "title": "Ordenar el escritorio"
  }
]
```

Estado anterior y diferencias

```
{
  "draft": "Ordenar el escritorio",
  "ready": true,
  "tasks": [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar las plantas"
    }
  ]
}
```

- Modificado · `draft`

  ```
  "Ordenar el escritorio" → ""
  ```
- Modificado · `tasks`

  ```
  [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar las plantas"
    }
  ] → [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar las plantas"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    }
  ]
  ```

Efectos en orden

1. ```
   {
     "type": "FocusDraft"
   }
   ```

Cambios de substates

Ninguno.

Escribir y agregar una tarea · `empty-add`

Interfaz · `TasksViewModel`

`Add` → `add`

Estado nuevo

`draft`

```
""
```

`ready`

```
true
```

`tasks`

```
[
  {
    "id": 1,
    "title": "Comprar pan"
  },
  {
    "id": 2,
    "title": "Regar las plantas"
  },
  {
    "id": 3,
    "title": "Ordenar el escritorio"
  }
]
```

Estado anterior y diferencias

```
{
  "draft": "",
  "ready": true,
  "tasks": [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar las plantas"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    }
  ]
}
```

Sin cambios.

Efectos en orden

Ninguno.

Cambios de substates

Ninguno.

Escribir y agregar una tarea · `second-draft`

Interfaz · `TasksViewModel`

`Draft` → `draft`

```
{
  "title": "Tender la ropa"
}
```

Estado nuevo

`draft`Modificado

```
"Tender la ropa"
```

`ready`

```
true
```

`tasks`

```
[
  {
    "id": 1,
    "title": "Comprar pan"
  },
  {
    "id": 2,
    "title": "Regar las plantas"
  },
  {
    "id": 3,
    "title": "Ordenar el escritorio"
  }
]
```

Estado anterior y diferencias

```
{
  "draft": "",
  "ready": true,
  "tasks": [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar las plantas"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    }
  ]
}
```

- Modificado · `draft`

  ```
  "" → "Tender la ropa"
  ```

Efectos en orden

Ninguno.

Cambios de substates

Ninguno.

Escribir y agregar una tarea · `second-add`

Interfaz · `TasksViewModel`

`Add` → `add`

Estado nuevo

`draft`Modificado

```
""
```

`ready`

```
true
```

`tasks`Modificado

```
[
  {
    "id": 1,
    "title": "Comprar pan"
  },
  {
    "id": 2,
    "title": "Regar las plantas"
  },
  {
    "id": 3,
    "title": "Ordenar el escritorio"
  },
  {
    "id": 4,
    "title": "Tender la ropa"
  }
]
```

Estado anterior y diferencias

```
{
  "draft": "Tender la ropa",
  "ready": true,
  "tasks": [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar las plantas"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    }
  ]
}
```

- Modificado · `draft`

  ```
  "Tender la ropa" → ""
  ```
- Modificado · `tasks`

  ```
  [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar las plantas"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    }
  ] → [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar las plantas"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    },
    {
      "id": 4,
      "title": "Tender la ropa"
    }
  ]
  ```

Efectos en orden

1. ```
   {
     "type": "FocusDraft"
   }
   ```

Cambios de substates

Ninguno.

## Archivos del proyecto

Archivos del proyecto`04-efectos/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.ktcambia
        - TasksViewModel.ktcambia
    - test/

      - kotlin/

        - TasksTest.ktcambia
  - build.gradle.ktscambia
- gradle.properties
- README.mdcambia
- settings.gradle.ktscambia

Respecto de `03-estado-intents`: 0 nuevos, 6 cambian.

## Punto de control

Punto de control

La prueba envía dos altas válidas y un intento vacío, y comprueba los efectos después de cada despacho.

`./gradlew -p site/tutorial/04-efectos -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Cuándo se envía FocusDraft?
Después de guardar una tarea válidaEn cada cambio del borradorCada vez que Compose vuelve a dibujar

Efectos

0 de 13 completados

[Paso 5ComposeConecta el estado, los gestos y los efectos a la pantalla con Stateful.](https://docs.keltam.com/kore/tutorial/05-compose/)
