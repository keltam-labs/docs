# Inyección de dependencias

Koin le pasa a `TasksViewModel` tanto el repositorio `TasksRepository` como el caso de uso
`SaveTaskUC`. Las instancias de `TasksRemoteDS` comparten un mismo `TaskStore`, así que puedes
guardar una tarea con una instancia y leerla con otra. El caso de uso recibe una `TitlePolicy` que
quita los espacios al inicio y al final del título.

## Registra el almacén y la política

Con `@Single`, Koin reutiliza un único `TaskStore`. Con `@Factory(name = "task-title")`, registra la
función `taskTitlePolicy` y la llama cada vez que alguien pide una `TitlePolicy` con ese calificador. En
el constructor de `SaveTaskUC`, `@Named(value = "task-title")` indica qué función usar para crear
`policy`.

```kotlin
@Single
class TaskStore {
    internal var tasks = listOf(
        Task(
            id = 1,
            title = "Buy bread",
        ),
        Task(
            id = 2,
            title = "Water the plants",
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

Compara `draft` con `add` en la línea de tiempo. La pantalla envía los mismos intents y muestra los
mismos cambios de estado que en el paso 10. La prueba que genera la grabación usa un mock del
repositorio.

`InjectionTest` inicia Koin y agrega una tarea con espacios al inicio y al final del título. Luego
lee la tarea con otra instancia de la fuente de datos y comprueba que el título quedó sin esos
espacios.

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

Archivos del proyecto`11-injection/`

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

Respecto de `10-layers`: 1 nuevo, 7 cambian.

## Punto de control

Punto de control

La prueba pide dos veces `TitlePolicy` por nombre y obtiene instancias distintas. Verifica que las
fuentes de datos compartan el almacén y que el ViewModel que crea Koin pueda agregar una tarea y
volver a cargar la lista.

`./gradlew -p site/tutorial/11-injection -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué registro satisface el parámetro @Named(value = "task-title") de SaveTaskUC?
La factory taskTitlePolicy registrada con ese nombreEl singleton TaskStoreCualquier TitlePolicy elegida por orden de registro

Inyección

0 de 13 completados

[Paso 12RedConecta una API y prueba sus respuestas con un motor HTTP simulado.](https://docs.keltam.com/kore/es/tutorial/12-networking/)
