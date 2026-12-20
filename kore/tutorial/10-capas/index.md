# Capas

Sigue una edición desde el ViewModel hasta el origen de datos.

## Delega en cada capa

La acción `Save` llama a `SaveTaskUC` y reemplaza por id la tarea editada en el estado.

```kotlin
@Action(TasksIntent.Save::class)
suspend fun save(intent: TasksIntent.Save) {
    val task = saveTask(
        title = intent.title,
        id = intent.id,
    )?.task ?: return
    setUiState { copy(tasks = tasks.map { if (it.id == task.id) task else it }) }
    disableUiSubstate<EditTask>()
    Notice(message = "Tarea editada").enable(duration = 3.seconds)
}
```

El caso de uso valida el título y delega en `TasksRepository`. Kore exige el nombre
`SaveTaskResult` para el tipo de resultado del mismo paquete que `SaveTaskUC`.

```kotlin
data class SaveTaskResult(
    val task: Task,
)

@UseCase
class SaveTaskUC(
    private val repository: TasksRepository,
) {
    suspend operator fun invoke(
        title: String,
        id: Int? = null,
    ): SaveTaskResult? {
        val normalized = title.trim()
        if (normalized.isBlank()) {
            return null
        }
        val task = if (id == null) {
            repository.add(title = normalized)
        } else {
            repository.edit(
                id = id,
                title = normalized,
            )
        }
        return SaveTaskResult(task = task)
    }
}
```

`@Repository` registra la implementación por su interfaz. Para editar, el repositorio
delega en `TasksRemoteDS` y devuelve la tarea editada. En este paso, la fuente
mantiene las tareas en memoria.

```kotlin
@Repository
class TasksRepositoryImpl(
    private val remote: TasksRemoteDS,
) : TasksRepository {
    override suspend fun reload(): List<Task> = remote.list()

    override suspend fun add(title: String): Task = remote.add(title = title)

    override suspend fun edit(
        id: Int,
        title: String,
    ): Task = remote.edit(
        id = id,
        title = title,
    )
```

```kotlin
fun edit(
    id: Int,
    title: String,
): Task {
    val task = Task(
        id = id,
        title = title,
    )
    tasks = tasks.map { if (it.id == id) task else it }
    return task
}
```

Al agregar, la acción llama a `SaveTaskUC` y actualiza la lista y el borrador juntos
cuando recibe la tarea guardada. Al borrar, quita del estado la tarea con el id solicitado.

## Pruébalo

`buildTask` da valores por defecto para que el test solo indique el título de la tarea.
El test crea un mock de `TasksRepository` con Mokkery. `everySuspend` define cómo responde al cargar y
agregar. El ViewModel y `SaveTaskUC` son reales. Después de `awaitIdle`, `verifySuspend` comprueba que
el repositorio recibe el título sin espacios en los extremos. El test comprueba también el estado y el efecto.

```kotlin
@Test
fun addingTaskFocusesDraftAndDismissesNoticeAfterThreeSeconds() = runKoreTest {
    val repository = mock<TasksRepository>()
    val added = buildTask(title = "Ordenar la mesa")
    everySuspend { repository.reload() } returns emptyList()
    everySuspend { repository.add(title = added.title) } returns added
    val vm = TasksViewModel(
        handle = SavedStateHandle(),
        repository = repository,
    )
    vm.bindKoreIntents {
        dispatchTasksViewModelIntent(
            viewModel = vm,
            intent = it,
        )
    }
    val effects = collectUiEffects(handler = vm)
    try {
        vm.execUiIntent(intent = TasksIntent.Init)
        awaitIdle(owner = vm)
        vm.execUiIntent(intent = TasksIntent.Draft(title = "  Ordenar la mesa  "))
        vm.execUiIntent(intent = TasksIntent.Add)
        runCurrent()
        assertEquals(
            expected = Notice(message = "Tarea agregada"),
            actual = vm.getUiSubstate<Notice>(),
        )
        awaitIdle(owner = vm)
        verifySuspend { repository.add(title = added.title) }
        assertEquals(
            expected = added,
            actual = vm.uiState.tasks.last(),
        )
        assertEquals(
            expected = "",
            actual = vm.uiState.draft,
        )
        assertEquals(
            expected = listOf(element = TasksEffect.FocusDraft),
            actual = effects,
        )
```

El escenario `editing` comprueba las llamadas al agregar, editar y borrar. En `reload`, la primera
consulta falla y la segunda devuelve las tareas iniciales.

EventoAgregar, editar y borrar tareas · local-initAgregar, editar y borrar tareas · draftAgregar, editar y borrar tareas · addAgregar, editar y borrar tareas · notice-pendingAgregar, editar y borrar tareas · notice-expiresAgregar, editar y borrar tareas · empty-addAgregar, editar y borrar tareas · editAgregar, editar y borrar tareas · replace-editAgregar, editar y borrar tareas · saveAgregar, editar y borrar tareas · ask-deleteAgregar, editar y borrar tareas · deleteCarga, error y reintento · loadingCarga, error y reintento · errorCarga, error y reintento · retryRecargar desde otra pantalla · signal-initRecargar desde otra pantalla · open-refreshRecargar desde otra pantalla · send-refreshRecargar desde otra pantalla · receive-refreshRecargar desde otra pantalla · back-to-tasks

Agregar, editar y borrar tareas · `local-init`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `reload`

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
  "tasks": []
}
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

Agregar, editar y borrar tareas · `draft`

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

`loading`

```
false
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
  "loading": false,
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

Agregar, editar y borrar tareas · `add`

Interfaz · `TasksViewModel`

`Add` → `add`

Estado nuevo

`draft`Modificado

```
""
```

`loading`

```
false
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
  "loading": false,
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

- `Notice` · Abierto

  ```
  null → {
    "message": "Tarea agregada"
  }
  ```

Agregar, editar y borrar tareas · `notice-pending`

Temporizador · `TasksViewModel`

Evento relacionado `notice-expires`

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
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

Agregar, editar y borrar tareas · `notice-expires`

Temporizador · `TasksViewModel` · `enable(3.seconds)`

Evento relacionado `add`

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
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

- `Notice` · Cerrado

  ```
  {
    "message": "Tarea agregada"
  } → null
  ```

Agregar, editar y borrar tareas · `empty-add`

Interfaz · `TasksViewModel`

`Add` → `add`

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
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

Agregar, editar y borrar tareas · `edit`

Interfaz · `TasksViewModel`

`Edit` → `edit`

```
{
  "task": {
    "id": 1,
    "title": "Comprar pan"
  }
}
```

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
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

- `EditTask` · Abierto

  ```
  null → {
    "id": 1,
    "title": "Comprar pan"
  }
  ```

Agregar, editar y borrar tareas · `replace-edit`

Interfaz · `TasksViewModel`

`Edit` → `edit`

```
{
  "task": {
    "id": 2,
    "title": "Regar las plantas"
  }
}
```

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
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

- `EditTask` · Reemplazado

  ```
  {
    "id": 1,
    "title": "Comprar pan"
  } → {
    "id": 2,
    "title": "Regar las plantas"
  }
  ```

Agregar, editar y borrar tareas · `save`

Interfaz · `TasksViewModel`

`Save` → `save`

```
{
  "id": 2,
  "title": "Regar el jardín"
}
```

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
    "title": "Regar el jardín"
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
  "loading": false,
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
      "title": "Regar el jardín"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    }
  ]
  ```

Efectos en orden

Ninguno.

Cambios de substates

- `EditTask` · Cerrado

  ```
  {
    "id": 2,
    "title": "Regar las plantas"
  } → null
  ```
- `Notice` · Abierto

  ```
  null → {
    "message": "Tarea editada"
  }
  ```

Agregar, editar y borrar tareas · `ask-delete`

Interfaz · `TasksViewModel`

`AskDelete` → `askDelete`

```
{
  "task": {
    "id": 1,
    "title": "Comprar pan"
  }
}
```

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
    "title": "Regar el jardín"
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
  "loading": false,
  "tasks": [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar el jardín"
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

- `ConfirmDelete` · Abierto

  ```
  null → {
    "id": 1,
    "title": "Comprar pan"
  }
  ```

Agregar, editar y borrar tareas · `delete`

Interfaz · `TasksViewModel`

`Delete` → `delete`

```
{
  "id": 1
}
```

Estado nuevo

`draft`

```
""
```

`loading`

```
false
```

`tasks`Modificado

```
[
  {
    "id": 2,
    "title": "Regar el jardín"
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
  "loading": false,
  "tasks": [
    {
      "id": 1,
      "title": "Comprar pan"
    },
    {
      "id": 2,
      "title": "Regar el jardín"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    }
  ]
}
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
      "title": "Regar el jardín"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    }
  ] → [
    {
      "id": 2,
      "title": "Regar el jardín"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    }
  ]
  ```

Efectos en orden

Ninguno.

Cambios de substates

- `ConfirmDelete` · Cerrado

  ```
  {
    "id": 1,
    "title": "Comprar pan"
  } → null
  ```
- `Notice` · Reemplazado

  ```
  {
    "message": "Tarea editada"
  } → {
    "message": "Tarea borrada"
  }
  ```

Carga, error y reintento · `loading`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `reload`

Evento relacionado `error`

Estado nuevo

`draft`

```
""
```

`loading`Modificado

```
true
```

`tasks`

```
[]
```

Estado anterior y diferencias

```
{
  "draft": "",
  "loading": false,
  "tasks": []
}
```

- Modificado · `loading`

  ```
  false → true
  ```

Efectos en orden

Ninguno.

Cambios de substates

Ninguno.

Carga, error y reintento · `error`

Interfaz · `TasksViewModel`

Evento relacionado `loading`

Estado nuevo

`draft`

```
""
```

`loading`Modificado

```
false
```

`tasks`

```
[]
```

Estado anterior y diferencias

```
{
  "draft": "",
  "loading": true,
  "tasks": []
}
```

- Modificado · `loading`

  ```
  true → false
  ```

Efectos en orden

Ninguno.

Cambios de substates

- `Failure` · Abierto

  ```
  null → {
    "message": "No se pudo completar la petición"
  }
  ```

Carga, error y reintento · `retry`

Interfaz · `TasksViewModel`

`Reload` → `reload`

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
  "tasks": []
}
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

- `Failure` · Cerrado

  ```
  {
    "message": "No se pudo completar la petición"
  } → null
  ```

Recargar desde otra pantalla · `signal-init`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `reload`

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
  "tasks": []
}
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

Recargar desde otra pantalla · `open-refresh`

Interfaz · `TasksViewModel`

`OpenRefresh` → `openRefresh`

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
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

Sin cambios.

Efectos en orden

Ninguno.

Cambios de substates

Ninguno.

Recargar desde otra pantalla · `send-refresh`

Interfaz · `RefreshViewModel` · `AppSignal.send`

`Request` → `refresh`

Evento relacionado `receive-refresh`

Estado nuevo

Estado anterior y diferencias

```
{}
```

Sin cambios.

Efectos en orden

Ninguno.

Cambios de substates

Ninguno.

Recargar desde otra pantalla · `receive-refresh`

Señal · `TasksViewModel` · `onSignal`

`ReloadFromSignal` → `reloadFromSignal`

Evento relacionado `send-refresh`

Estado nuevo

`draft`

```
""
```

`loading`

```
false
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
    "title": "Doblar la ropa"
  }
]
```

Estado anterior y diferencias

```
{
  "draft": "",
  "loading": false,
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
      "title": "Doblar la ropa"
    }
  ]
  ```

Efectos en orden

Ninguno.

Cambios de substates

Ninguno.

Recargar desde otra pantalla · `back-to-tasks`

Interfaz · `RefreshViewModel`

`Back` → `back`

Estado nuevo

Estado anterior y diferencias

```
{}
```

Sin cambios.

Efectos en orden

Ninguno.

Cambios de substates

Ninguno.

## Archivos del proyecto

Archivos del proyecto`10-capas/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.kt
        - RefreshScreen.ktse quita
        - TasksApp.ktse quita
        - TasksData.ktnuevo
        - TasksRoutes.kt
        - TasksScreen.ktcambia
        - TasksViewModel.ktcambia
    - test/

      - kotlin/

        - SnackbarTest.ktcambia
        - TasksScreenTest.ktse quita
        - TasksTest.ktcambia
  - build.gradle.ktscambia
- gradle.properties
- README.mdcambia
- settings.gradle.ktscambia

Respecto de `09-tests`: 1 nuevo, 7 cambian, 3 se quitan.

## Punto de control

Punto de control

Los tests inyectan TasksRepository y comprueban que agregar, editar, borrar y reintentar conservan el contrato de la pantalla.

`./gradlew -p site/tutorial/10-capas -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué recibe el ViewModel para poder sustituir los datos en el test?
La interfaz TasksRepositoryUn TasksRemoteDS construido dentro de la acciónLa lista que pinta Compose

Capas

0 de 13 completados

[Paso 11InyecciónDeclara registros con @Single, @Factory y @Named.](https://docs.keltam.com/kore/tutorial/11-inyeccion/)
