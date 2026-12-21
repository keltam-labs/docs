# Efectos

Al agregar una tarea, conviene que el cursor vuelva al campo para que puedas escribir el siguiente
título. Para eso, el ViewModel emite `FocusDraft` una sola vez. En este paso, `OnUiEffect` recibe
el efecto sin mover el foco. En el paso 5 lo conectarás con el campo.

## Emite después de guardar

`TasksEffect` define `FocusDraft`. Si el título contiene algo más que espacios, la acción de `Add`
actualiza la lista, vacía el borrador y luego llama a `TasksEffect.FocusDraft.send()`. Compose puede
volver a mostrar la lista y el borrador a partir del estado sin volver a pedir el foco.

Cambios respecto de 03-state-intents+4−1

```kotlin
29 collapsed lines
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
44 collapsed lines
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
                        title = "Buy bread",
                    ),
                    Task(
                        id = 2,
                        title = "Water the plants",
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

La [guía de conceptos MVI](https://docs.keltam.com/kore/es/guides/concepts/) describe el papel de los efectos.

## Pruébalo

Compara `add` con `empty-add`. En el primero, la app agrega una tarea y emite `FocusDraft`. En el
segundo, la lista queda igual y la app no emite ningún efecto. Selecciona `second-add` para ver qué
pasa con otro título válido.

EventoEscribe y agrega una tarea · local-initEscribe y agrega una tarea · draftEscribe y agrega una tarea · addEscribe y agrega una tarea · empty-addEscribe y agrega una tarea · second-draftEscribe y agrega una tarea · second-add

Escribe y agrega una tarea · `local-init`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `initialize`

Nuevo estado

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
    "title": "Buy bread"
  },
  {
    "id": 2,
    "title": "Water the plants"
  }
]
```

Estado anterior y cambios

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
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    }
  ]
  ```

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

Escribe y agrega una tarea · `draft`

UI · `TasksViewModel`

`Draft` → `draft`

```
{
  "title": "Tidy the desk"
}
```

Nuevo estado

`draft`Modificado

```
"Tidy the desk"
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
    "title": "Buy bread"
  },
  {
    "id": 2,
    "title": "Water the plants"
  }
]
```

Estado anterior y cambios

```
{
  "draft": "",
  "ready": true,
  "tasks": [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    }
  ]
}
```

- Modificado · `draft`

  ```
  "" → "Tidy the desk"
  ```

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

Escribe y agrega una tarea · `add`

UI · `TasksViewModel`

`Add` → `add`

Nuevo estado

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
    "title": "Buy bread"
  },
  {
    "id": 2,
    "title": "Water the plants"
  },
  {
    "id": 3,
    "title": "Tidy the desk"
  }
]
```

Estado anterior y cambios

```
{
  "draft": "Tidy the desk",
  "ready": true,
  "tasks": [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    }
  ]
}
```

- Modificado · `draft`

  ```
  "Tidy the desk" → ""
  ```
- Modificado · `tasks`

  ```
  [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    }
  ] → [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    }
  ]
  ```

Efectos en orden

1. ```
   {
     "type": "FocusDraft"
   }
   ```

Cambios de subestado

Ninguno.

Escribe y agrega una tarea · `empty-add`

UI · `TasksViewModel`

`Add` → `add`

Nuevo estado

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
    "title": "Buy bread"
  },
  {
    "id": 2,
    "title": "Water the plants"
  },
  {
    "id": 3,
    "title": "Tidy the desk"
  }
]
```

Estado anterior y cambios

```
{
  "draft": "",
  "ready": true,
  "tasks": [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    }
  ]
}
```

Sin cambios.

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

Escribe y agrega una tarea · `second-draft`

UI · `TasksViewModel`

`Draft` → `draft`

```
{
  "title": "Hang up the laundry"
}
```

Nuevo estado

`draft`Modificado

```
"Hang up the laundry"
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
    "title": "Buy bread"
  },
  {
    "id": 2,
    "title": "Water the plants"
  },
  {
    "id": 3,
    "title": "Tidy the desk"
  }
]
```

Estado anterior y cambios

```
{
  "draft": "",
  "ready": true,
  "tasks": [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    }
  ]
}
```

- Modificado · `draft`

  ```
  "" → "Hang up the laundry"
  ```

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

Escribe y agrega una tarea · `second-add`

UI · `TasksViewModel`

`Add` → `add`

Nuevo estado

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
    "title": "Buy bread"
  },
  {
    "id": 2,
    "title": "Water the plants"
  },
  {
    "id": 3,
    "title": "Tidy the desk"
  },
  {
    "id": 4,
    "title": "Hang up the laundry"
  }
]
```

Estado anterior y cambios

```
{
  "draft": "Hang up the laundry",
  "ready": true,
  "tasks": [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    }
  ]
}
```

- Modificado · `draft`

  ```
  "Hang up the laundry" → ""
  ```
- Modificado · `tasks`

  ```
  [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    }
  ] → [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    },
    {
      "id": 4,
      "title": "Hang up the laundry"
    }
  ]
  ```

Efectos en orden

1. ```
   {
     "type": "FocusDraft"
   }
   ```

Cambios de subestado

Ninguno.

## Archivos del proyecto

Archivos del proyecto`04-effects/`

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

Respecto de `03-state-intents`: 0 nuevos, 6 cambian.

## Punto de control

Punto de control

La prueba despacha `Add` tres veces. Cada uno de los dos títulos válidos genera un efecto y el
borrador vacío no genera ninguno.

`./gradlew -p site/tutorial/04-effects -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Cuándo se envía FocusDraft?
Después de guardar una tarea válidaEn cada cambio del borradorCada vez que Compose vuelve a dibujar

Efectos

0 de 13 completados

[Paso 5ComposeConecta el estado, los gestos y los efectos a la pantalla con Stateful.](https://docs.keltam.com/kore/es/tutorial/05-compose/)
