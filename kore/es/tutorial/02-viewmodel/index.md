# ViewModel y acciones

`TasksState` describe lo que pinta la ventana y `TasksIntent.Init` describe lo que ocurre al montarla.
`@KoreModel` identifica el ViewModel. `@Action(TasksIntent.Init::class)` asocia el intent con
`initialize`, que deja una lista con dos tareas en el estado.

## Del intent a la acción

```kotlin
@KoreModel
class TasksViewModel(
    handle: SavedStateHandle,
) : KoreViewModel<TasksState, TasksIntent, TasksEffect>(
    savedStateHandle = handle,
    defaultUiState = { TasksState() },
) {
    @Action(TasksIntent.Init::class)
    fun initialize() {
        setUiState {
            copy(
                ready = true,
                tasks = listOf(
                    Task(
                        id = 1,
                        label = "Buy bread",
                    ),
                    Task(
                        id = 2,
                        label = "Water the plants",
                    ),
                ),
            )
        }
    }
}
```

Al enviar `Init`, Kore llama a `initialize()`.

## Pruébalo

Compara `tasks` antes y después del despacho de `Init`.

EventoInicializa la pantalla · init

Inicializa la pantalla · `init`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `initialize`

Nuevo estado

`ready`Modificado

```
true
```

`tasks`Modificado

```
[
  {
    "id": 1,
    "label": "Buy bread"
  },
  {
    "id": 2,
    "label": "Water the plants"
  }
]
```

Estado anterior y cambios

```
{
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
      "label": "Buy bread"
    },
    {
      "id": 2,
      "label": "Water the plants"
    }
  ]
  ```

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

## Archivos del proyecto

Archivos del proyecto`02-viewmodel/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.kt
        - TasksViewModel.ktcambia
    - test/

      - kotlin/

        - TasksTest.ktcambia
  - build.gradle.ktscambia
- gradle.properties
- README.mdcambia
- settings.gradle.ktscambia

Respecto de `01-installation`: 0 nuevos, 5 cambian.

## Punto de control

Punto de control

La prueba comprueba que el primer intent deja las dos tareas con sus identificadores fijos.

`./gradlew -p site/tutorial/02-viewmodel -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué función ejecuta el despacho para Init?
initializesetUiState directamentemain

ViewModel y acciones

0 de 13 completados

[Paso 3Estado e intentsEdita el borrador y agrega tareas.](https://docs.keltam.com/kore/es/tutorial/03-state-intents/)
