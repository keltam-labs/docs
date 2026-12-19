# Red

## Declara la fuente HTTP

`networking()` habilita las fuentes remotas. La función `@HttpClientInstance` recibe
un motor y la URL base `tasks-base-url` de Koin.

```kotlin
@HttpClientInstance
fun taskClient(
    engine: HttpClientEngine,
    @Named(value = "tasks-base-url") baseUrl: String,
): HttpClient = HttpClient(engine = engine) {
    expectSuccess = true
    defaultRequest { url(urlString = baseUrl) }
    install(plugin = ContentNegotiation) { json() }
}
```

`TasksRemoteDS` declara las rutas y devuelve `NetworkOutput`. Kore genera
`TasksRemoteDSImpl`. Los mappers convierten el DTO de respuesta en una tarea y
el borrador en un cuerpo serializable.

```kotlin
data class Task(
    val id: Int,
    val title: String,
)

data class TaskDraft(
    val title: String,
)

@DtoMapper
fun TaskPayload.toTask(): Task = Task(
    id = id,
    title = title,
)

@DtoMapper
fun TaskDraft.toTaskTitle(): TaskTitle = TaskTitle(title = title)

@RemoteDS
interface TasksRemoteDS {
    @Get(path = "tasks")
    suspend fun list(): NetworkOutput<List<Task>>

    @Post(path = "tasks")
    suspend fun add(
        @Body draft: TaskDraft,
    ): NetworkOutput<Task>

    @Put(path = "tasks/{id}")
    suspend fun edit(
        @Path id: Int,
        @Body draft: TaskDraft,
    ): NetworkOutput<Task>

    @Delete(path = "tasks/{id}")
    suspend fun delete(
        @Path id: Int,
    ): NetworkOutput<Unit>
}
```

El repositorio transmite el resultado. `SaveTaskUC` normaliza el título y aplica
`map` al éxito. El ViewModel muestra `Failure` si falla la operación y conserva la
lista. Si falla un alta, recupera el título cuando el borrador sigue vacío.

```kotlin
private suspend fun <T> request(send: suspend () -> NetworkOutput<T>): T? {
    disableUiSubstate<Failure>()
    return send()
        .onFailure { Failure(message = "No se pudo completar la petición").enableOrReplace() }
        .getOrNull()
}
```

El servidor de desarrollo aporta un motor CIO y una URL local para ejecutar la app.

## Pruébalo

Avanza desde `http-loading` hasta `http-error` para ver cómo el HTTP 503 abre el aviso.
El reintento cierra el aviso y carga las tareas.

EventoCarga, error y reintento · http-loadingCarga, error y reintento · http-errorCarga, error y reintento · http-retryRecargar desde otra pantalla · open-refreshRecargar desde otra pantalla · send-refreshRecargar desde otra pantalla · receive-refreshRecargar desde otra pantalla · back-to-tasksAgregar, editar y borrar tareas · local-initAgregar, editar y borrar tareas · draftAgregar, editar y borrar tareas · addAgregar, editar y borrar tareas · notice-expiresAgregar, editar y borrar tareas · empty-addAgregar, editar y borrar tareas · editAgregar, editar y borrar tareas · replace-editAgregar, editar y borrar tareas · saveAgregar, editar y borrar tareas · ask-deleteAgregar, editar y borrar tareas · delete

Carga, error y reintento · `http-loading`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `reload`

Evento relacionado `http-error`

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

Carga, error y reintento · `http-error`

HTTP simulado · `TasksViewModel` · `HTTP 503`

Evento relacionado `http-loading`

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

Carga, error y reintento · `http-retry`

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

Interfaz · `RefreshViewModel`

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

## Archivos del proyecto

Archivos del proyecto`12-red/`

- app/

  - src/

    - main/

      - kotlin/

        - DevServer.ktnuevo
        - Main.ktcambia
        - Network.ktnuevo
        - TasksData.ktcambia
        - TasksRoutes.kt
        - TasksScreen.ktcambia
        - TasksViewModel.ktcambia
    - test/

      - kotlin/

        - support/

          - TaskResponses.ktnuevo
        - InjectionTest.ktse quita
        - SnackbarTest.ktse quita
        - TasksTest.ktcambia
  - build.gradle.ktscambia
- gradle.properties
- README.mdcambia
- settings.gradle.ktscambia

Respecto de `11-inyeccion`: 3 nuevos, 8 cambian, 2 se quitan.

## Punto de control

Punto de control

Las pruebas comprueban la petición y el mapeo con `fakeHttpClient`, los títulos JSON y la recuperación tras un fallo.

`./gradlew -p site/tutorial/12-red -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué tipo devuelve TasksRemoteDS.list()?
NetworkOutput\<List\<Task\>\>List\<TaskPayload\>HttpResponse

Red

0 de 13 completados

[Paso 13MultimóduloSepara la app, las features y la red, y arranca con startKore().](https://docs.keltam.com/kore/tutorial/13-multimodulo/)
