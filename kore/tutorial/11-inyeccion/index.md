# Inyección

Koin proporciona el almacenamiento y la política de títulos que usa el caso de uso.

## Registra el almacén y la política

`@Single` comparte un `TaskStore` entre las fuentes de datos que crea Koin.
`@Factory(name = "task-title")` crea una política por resolución.
`@Named(value = "task-title")` pide esa política al construir `SaveTaskUC`.

```kotlin
@Single
class TaskStore {
    internal var tasks = listOf(
        Task(
            id = 1,
            title = "Comprar pan",
        ),
        Task(
            id = 2,
            title = "Regar las plantas",
        ),
    )
    internal var nextId = 3
}
```

```kotlin
@Factory(name = "task-title")
fun taskTitlePolicy(): TitlePolicy = TitlePolicy()

data class SaveTaskResult(
    val task: Task,
)

@UseCase
class SaveTaskUC(
    private val repository: TasksRepository,
    @Named(value = "task-title") private val policy: TitlePolicy,
) {
    suspend operator fun invoke(
        title: String,
        id: Int? = null,
    ): SaveTaskResult? {
        val normalized = policy.normalize(title = title)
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

## Pruébalo

Revisa `draft` y `add` para ver cómo se conserva el contrato al separar las dependencias. La prueba de inyección verifica además la normalización del título y la recarga de la lista desde el almacén compartido.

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

Archivos del proyecto`11-inyeccion/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.kt
        - TasksData.ktcambia
        - TasksRoutes.kt
        - TasksScreen.kt
        - TasksViewModel.ktcambia
    - test/

      - kotlin/

        - InjectionTest.ktnuevo
        - SnackbarTest.ktcambia
        - TasksTest.ktcambia
  - build.gradle.ktscambia
- gradle.properties
- README.mdcambia
- settings.gradle.ktscambia

Respecto de `10-capas`: 1 nuevo, 7 cambian.

## Punto de control

Punto de control

La prueba resuelve dos políticas por nombre, verifica que el almacén se comparte y comprueba un alta seguida de recarga mediante el ViewModel que crea Koin.

`./gradlew -p site/tutorial/11-inyeccion -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué registro satisface el parámetro @Named(value = "task-title") de SaveTaskUC?
La factory taskTitlePolicy registrada con ese nombreEl singleton TaskStoreCualquier TitlePolicy elegida por orden de registro

Inyección

0 de 13 completados

[Paso 12RedConecta una API y prueba sus respuestas con un motor HTTP simulado.](https://docs.keltam.com/kore/tutorial/12-red/)
