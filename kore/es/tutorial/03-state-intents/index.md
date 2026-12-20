# Estado e intents

`Draft(title = title)` lleva el texto del campo al estado y `Add` agrega la tarea.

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

`Draft` actualiza `TasksState.draft`.

```kotlin
@Action(TasksIntent.Draft::class)
fun draft(intent: TasksIntent.Draft) {
    setUiState { copy(draft = intent.title) }
}
```

En `Add`, la lista y el borrador cambian juntos. La tarea ya tiene un identificador al entrar
en `setUiState`, cuyo reductor debe ser puro porque puede volver a ejecutarse.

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

Abre `draft` para ver el texto nuevo con la lista intacta. En `add` aparece la tercera tarea y se vacía el borrador.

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

La prueba comprueba que escribir conserva la lista y que agregar guarda una tarea y limpia el borrador.

`./gradlew -p site/tutorial/03-state-intents -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Dónde vive el texto que estás escribiendo?
En TasksState.draftEn el intent AddEn un efecto

Estado e intents

0 de 13 completados

[Paso 4EfectosDevuelve el foco al campo de entrada después de agregar una tarea.](https://docs.keltam.com/kore/es/tutorial/04-effects/)
