# Capas

¿Qué pasa cuando editas el título de una tarea? Sigue el cambio desde `TasksViewModel` hasta la
fuente de datos y de vuelta a la pantalla.

## Delega en cada capa

Al pulsar «Save», la acción de `Save` pasa el título y el identificador de la tarea a `SaveTaskUC`.
Si el caso de uso devuelve un `SaveTaskResult`, la acción toma la tarea de la propiedad `task` y
reemplaza la que tiene el mismo identificador en el estado de la interfaz.

```kotlin
@Action(TasksIntent.Save::class)
suspend fun save(intent: TasksIntent.Save) {
    val task = saveTask(
        title = intent.title,
        id = intent.id,
    )?.task ?: return
    setUiState { copy(tasks = tasks.map { if (it.id == task.id) task else it }) }
    disableUiSubstate<EditTask>()
    Notice(message = "Task updated").enable(duration = 3.seconds)
}
```

`SaveTaskUC` quita los espacios al inicio y al final del título. Si queda vacío, devuelve `null`.
Para guardar un título válido, el caso de uso llama a `TasksRepository.edit` si le pasas un
identificador y a `TasksRepository.add` si lo omites. Como la clase del resultado está en el mismo
paquete que `SaveTaskUC`, Kore exige que se llame `SaveTaskResult`.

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

Con `@Repository`, Kore registra `TasksRepositoryImpl` en Koin para que puedas pedir una instancia de
`TasksRepository`. El repositorio delega la edición en `TasksRemoteDS` y devuelve la tarea actualizada.
En este paso, la fuente de datos guarda las tareas en memoria.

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

`Add` llama a `SaveTaskUC` sin pasarle un identificador. Al recibir la tarea guardada, actualiza la
lista y vacía el borrador en un solo paso. `Delete` llama directamente a `repository.delete` y luego
quita del estado la tarea con ese identificador.

## Pruébalo

Como `buildTask` asigna un identificador predeterminado, en `SnackbarTest` basta con indicar el título.
La prueba usa Mokkery para crear un mock de `TasksRepository` y define con `everySuspend` qué devuelven
`reload` y `add`. Tanto `TasksViewModel` como `SaveTaskUC` ejecutan su código real.

Después de `awaitIdle`, la prueba usa `verifySuspend` para verificar que el repositorio recibió el
título sin espacios en los extremos. También revisa la tarea guardada, el borrador vacío y el efecto
`FocusDraft`.

```kotlin
@Test
fun addingTaskFocusesDraftAndDismissesNoticeAfterThreeSeconds() = runKoreTest {
    val repository = mock<TasksRepository>()
    val added = buildTask(title = "Clear the table")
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
        vm.execUiIntent(intent = TasksIntent.Draft(title = "  Clear the table  "))
        vm.execUiIntent(intent = TasksIntent.Add)
        runCurrent()
        assertEquals(
            expected = Notice(message = "Task added"),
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

El escenario `editing` verifica las llamadas al repositorio para agregar, editar y eliminar tareas. En
`reload`, la primera consulta falla y el reintento devuelve la lista inicial.

EventoAgrega, edita y elimina tareas · local-initAgrega, edita y elimina tareas · draftAgrega, edita y elimina tareas · addAgrega, edita y elimina tareas · notice-pendingAgrega, edita y elimina tareas · notice-expiresAgrega, edita y elimina tareas · empty-addAgrega, edita y elimina tareas · editAgrega, edita y elimina tareas · replace-editAgrega, edita y elimina tareas · saveAgrega, edita y elimina tareas · ask-deleteAgrega, edita y elimina tareas · deleteCarga, error y reintento · loadingCarga, error y reintento · errorCarga, error y reintento · retryRecarga desde otra pantalla · signal-initRecarga desde otra pantalla · open-refreshRecarga desde otra pantalla · send-refreshRecarga desde otra pantalla · receive-refreshRecarga desde otra pantalla · back-to-tasks

Agrega, edita y elimina tareas · `local-init`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `reload`

Nuevo estado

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
  "loading": false,
  "tasks": []
}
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

Agrega, edita y elimina tareas · `draft`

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

`loading`

```
false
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
  "loading": false,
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

Agrega, edita y elimina tareas · `add`

UI · `TasksViewModel`

`Add` → `add`

Nuevo estado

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
  "loading": false,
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

- `Notice` · Abierto

  ```
  null → {
    "message": "Task added"
  }
  ```

Agrega, edita y elimina tareas · `notice-pending`

Temporizador · `TasksViewModel`

Evento relacionado `notice-expires`

Nuevo estado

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
  "loading": false,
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

Agrega, edita y elimina tareas · `notice-expires`

Temporizador · `TasksViewModel` · `enable(3.seconds)`

Evento relacionado `add`

Nuevo estado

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
  "loading": false,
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

- `Notice` · Cerrado

  ```
  {
    "message": "Task added"
  } → null
  ```

Agrega, edita y elimina tareas · `empty-add`

UI · `TasksViewModel`

`Add` → `add`

Nuevo estado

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
  "loading": false,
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

Agrega, edita y elimina tareas · `edit`

UI · `TasksViewModel`

`Edit` → `edit`

```
{
  "task": {
    "id": 1,
    "title": "Buy bread"
  }
}
```

Nuevo estado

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
  "loading": false,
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

- `EditTask` · Abierto

  ```
  null → {
    "id": 1,
    "title": "Buy bread"
  }
  ```

Agrega, edita y elimina tareas · `replace-edit`

UI · `TasksViewModel`

`Edit` → `edit`

```
{
  "task": {
    "id": 2,
    "title": "Water the plants"
  }
}
```

Nuevo estado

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
  "loading": false,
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

- `EditTask` · Reemplazado

  ```
  {
    "id": 1,
    "title": "Buy bread"
  } → {
    "id": 2,
    "title": "Water the plants"
  }
  ```

Agrega, edita y elimina tareas · `save`

UI · `TasksViewModel`

`Save` → `save`

```
{
  "id": 2,
  "title": "Water the garden"
}
```

Nuevo estado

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
    "title": "Buy bread"
  },
  {
    "id": 2,
    "title": "Water the garden"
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
  "loading": false,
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
      "title": "Water the garden"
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

- `EditTask` · Cerrado

  ```
  {
    "id": 2,
    "title": "Water the plants"
  } → null
  ```
- `Notice` · Abierto

  ```
  null → {
    "message": "Task updated"
  }
  ```

Agrega, edita y elimina tareas · `ask-delete`

UI · `TasksViewModel`

`AskDelete` → `askDelete`

```
{
  "task": {
    "id": 1,
    "title": "Buy bread"
  }
}
```

Nuevo estado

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
    "title": "Buy bread"
  },
  {
    "id": 2,
    "title": "Water the garden"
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
  "loading": false,
  "tasks": [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the garden"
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

- `ConfirmDelete` · Abierto

  ```
  null → {
    "id": 1,
    "title": "Buy bread"
  }
  ```

Agrega, edita y elimina tareas · `delete`

UI · `TasksViewModel`

`Delete` → `delete`

```
{
  "id": 1
}
```

Nuevo estado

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
    "title": "Water the garden"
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
  "loading": false,
  "tasks": [
    {
      "id": 1,
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the garden"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    }
  ]
}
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
      "title": "Water the garden"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    }
  ] → [
    {
      "id": 2,
      "title": "Water the garden"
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

- `ConfirmDelete` · Cerrado

  ```
  {
    "id": 1,
    "title": "Buy bread"
  } → null
  ```
- `Notice` · Reemplazado

  ```
  {
    "message": "Task updated"
  } → {
    "message": "Task deleted"
  }
  ```

Carga, error y reintento · `loading`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `reload`

Evento relacionado `error`

Nuevo estado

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

Estado anterior y cambios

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

Cambios de subestado

Ninguno.

Carga, error y reintento · `error`

UI · `TasksViewModel`

Evento relacionado `loading`

Nuevo estado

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

Estado anterior y cambios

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

Cambios de subestado

- `Failure` · Abierto

  ```
  null → {
    "message": "Could not complete the request"
  }
  ```

Carga, error y reintento · `retry`

UI · `TasksViewModel`

`Reload` → `reload`

Nuevo estado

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
  "loading": false,
  "tasks": []
}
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

- `Failure` · Cerrado

  ```
  {
    "message": "Could not complete the request"
  } → null
  ```

Recarga desde otra pantalla · `signal-init`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `reload`

Nuevo estado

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
  "loading": false,
  "tasks": []
}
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

Recarga desde otra pantalla · `open-refresh`

UI · `TasksViewModel`

`OpenRefresh` → `openRefresh`

Nuevo estado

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
  "loading": false,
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

Sin cambios.

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

Recarga desde otra pantalla · `send-refresh`

UI · `RefreshViewModel` · `AppSignal.send`

`Request` → `refresh`

Evento relacionado `receive-refresh`

Nuevo estado

Estado anterior y cambios

```
{}
```

Sin cambios.

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

Recarga desde otra pantalla · `receive-refresh`

Señal · `TasksViewModel` · `onSignal`

`ReloadFromSignal` → `reloadFromSignal`

Evento relacionado `send-refresh`

Nuevo estado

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
    "title": "Buy bread"
  },
  {
    "id": 2,
    "title": "Water the plants"
  },
  {
    "id": 3,
    "title": "Fold the laundry"
  }
]
```

Estado anterior y cambios

```
{
  "draft": "",
  "loading": false,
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
      "title": "Fold the laundry"
    }
  ]
  ```

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

Recarga desde otra pantalla · `back-to-tasks`

UI · `RefreshViewModel`

`Back` → `back`

Nuevo estado

Estado anterior y cambios

```
{}
```

Sin cambios.

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

## Archivos del proyecto

Archivos del proyecto`10-layers/`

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

Las pruebas inyectan un mock de `TasksRepository` y verifican el contrato de pantalla al agregar,
editar o eliminar tareas y al reintentar una carga.

`./gradlew -p site/tutorial/10-layers -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué recibe el ViewModel para poder sustituir los datos en el test?
La interfaz TasksRepositoryUn TasksRemoteDS construido dentro de la acciónLa lista que pinta Compose

Capas

0 de 13 completados

[Paso 11InyecciónDeclara registros con @Single, @Factory y @Named.](https://docs.keltam.com/kore/es/tutorial/11-injection/)
