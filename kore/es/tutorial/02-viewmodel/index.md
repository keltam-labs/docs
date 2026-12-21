# ViewModel y acciones

`TasksState` contiene los datos que muestra la ventana. Al abrirse, la pantalla despacha
`TasksIntent.Init`. Kore identifica el ViewModel `TasksViewModel` por la anotación `@KoreModel` y
usa `@Action(TasksIntent.Init::class)` para asociar el intent con `initialize()`.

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

`initialize()` llama una sola vez a `setUiState` para cambiar `ready` a `true` y agregar «Buy bread»
y «Water the plants» a `tasks`.

## Pruébalo

Selecciona `init` y fíjate en `tasks`. La lista empieza vacía y termina con dos tareas.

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

La prueba verifica que `Init` carga las dos tareas con el texto esperado y los identificadores `1` y
`2`.

`./gradlew -p site/tutorial/02-viewmodel -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué función ejecuta el despacho para Init?
initializesetUiState directamentemain

ViewModel y acciones

0 de 13 completados

[Paso 3Estado e intentsEdita el borrador y agrega tareas.](https://docs.keltam.com/kore/es/tutorial/03-state-intents/)
