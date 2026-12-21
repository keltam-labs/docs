# Estado e intents

En el campo de texto, `onValueChange` envía `TasksIntent.Draft(title = it)` cada vez que escribes.
Al pulsar «Add», la pantalla envía `Add` sin el título porque la acción lo lee del estado.

## Actualiza el estado

```kotlin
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
```

La acción de `Draft` copia el texto en `TasksState.draft` sin modificar la lista.

```kotlin
@Action(TasksIntent.Draft::class)
fun draft(intent: TasksIntent.Draft) {
    setUiState { copy(draft = intent.title) }
}
```

La acción de `Add` quita los espacios al inicio y al final del título. Si queda vacío, la acción
termina sin modificar el borrador. Si el título es válido, asigna un identificador a la tarea y
llama una sola vez a `setUiState` para agregarla a la lista y vaciar el borrador.

El reductor de `setUiState` debe ser puro porque Kore puede volver a ejecutarlo si el estado cambia al
mismo tiempo. Al incrementar `nextId` fuera del reductor, evitas consumir varios identificadores para
una misma tarea.

```kotlin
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
```

## Pruébalo

Selecciona `draft` para ver cómo cambia el texto sin que cambie la lista. En `add` verás la tercera
tarea y el borrador vacío.

EventoEscribe y agrega una tarea · local-initEscribe y agrega una tarea · draftEscribe y agrega una tarea · add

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

Ninguno.

Cambios de subestado

Ninguno.

## Archivos del proyecto

Archivos del proyecto`03-state-intents/`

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

Respecto de `02-viewmodel`: 0 nuevos, 6 cambian.

## Punto de control

Punto de control

La prueba verifica que la lista se mantiene intacta mientras escribes y que `Add` agrega la tarea y
vacía el borrador.

`./gradlew -p site/tutorial/03-state-intents -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Dónde vive el texto que estás escribiendo?
En TasksState.draftEn el intent AddEn un efecto

Estado e intents

0 de 13 completados

[Paso 4EfectosDevuelve el foco al campo de entrada después de agregar una tarea.](https://docs.keltam.com/kore/es/tutorial/04-effects/)
