# Red

## Declara la fuente HTTP

En el bloque `kore`, llama a `networking()` para agregar la dependencia `kore-networking`. Para
registrar el cliente de Ktor, marca `taskClient` con `@HttpClientInstance`. Koin busca el motor HTTP
por su tipo (`HttpClientEngine`). Para la URL base usa el tipo `String` y el calificador
`tasks-base-url`.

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

`TasksRemoteDS` declara las rutas HTTP y sus métodos devuelven `NetworkOutput`. Kore genera
`TasksRemoteDSImpl` y usa los mapeadores de DTO con `@DtoMapper` para convertir cada `TaskPayload` en
una tarea de tipo `Task`. Al agregar o editar una tarea, otro mapeador convierte `TaskDraft` en
`TaskTitle` para enviarlo como cuerpo de la solicitud en JSON.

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

El repositorio devuelve el resultado de la fuente de datos. `SaveTaskUC` usa `TitlePolicy` para
quitar los espacios al inicio y al final del título. Si queda vacío, devuelve `Output.Success(data = null)` sin enviar la solicitud. Si el título es válido y la tarea se guarda, usa `map` para
devolverla dentro de un `SaveTaskResult`.

Si falla la solicitud, `request` activa `Failure` y la lista queda intacta. Si intentabas editar una
tarea, el formulario sigue abierto. Si intentabas eliminarla, el diálogo de confirmación queda
abierto.

Al agregar una tarea, `Add` vacía el borrador justo antes de enviar la solicitud. Si la solicitud
falla, la acción recupera el título sin los espacios de los extremos solo si el campo sigue vacío.
Así conservas lo que hayas escrito mientras esperabas.

```kotlin
private suspend fun <T> request(send: suspend () -> NetworkOutput<T>): T? {
    disableUiSubstate<Failure>()
    return send()
        .onFailure { Failure(message = "Could not complete the request").enableOrReplace() }
        .getOrNull()
}
```

Al ejecutar la app, `withDevServer` inicia un servidor HTTP local y le pasa a `main` el motor CIO del
cliente y la URL base del servidor para que los registre en Koin.

## Pruébalo

Sigue la solicitud simulada desde `http-loading` hasta `http-error`. La prueba responde con el código
HTTP 503 y se activa `Failure`. En `http-retry`, la app cierra el aviso y carga las tareas.

EventoCarga, error y reintento · http-loadingCarga, error y reintento · http-errorCarga, error y reintento · http-retryRecarga desde otra pantalla · open-refreshRecarga desde otra pantalla · send-refreshRecarga desde otra pantalla · receive-refreshRecarga desde otra pantalla · back-to-tasksAgrega, edita y elimina tareas · local-initAgrega, edita y elimina tareas · draftAgrega, edita y elimina tareas · addAgrega, edita y elimina tareas · notice-expiresAgrega, edita y elimina tareas · empty-addAgrega, edita y elimina tareas · editAgrega, edita y elimina tareas · replace-editAgrega, edita y elimina tareas · saveAgrega, edita y elimina tareas · ask-deleteAgrega, edita y elimina tareas · delete

Carga, error y reintento · `http-loading`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `reload`

Evento relacionado `http-error`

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

Carga, error y reintento · `http-error`

HTTP simulado · `TasksViewModel` · `HTTP 503`

Evento relacionado `http-loading`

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

Carga, error y reintento · `http-retry`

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

UI · `RefreshViewModel`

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

## Archivos del proyecto

Archivos del proyecto`12-networking/`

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

Respecto de `11-injection`: 3 nuevos, 8 cambian, 2 se quitan.

## Punto de control

Punto de control

Las pruebas usan `fakeHttpClient` para verificar `GET /tasks` y la conversión de la respuesta en
tareas. También verifican que los títulos se conserven al codificar y decodificar el JSON y que la app
se recupere tras un error.

`./gradlew -p site/tutorial/12-networking -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué tipo devuelve TasksRemoteDS.list()?
NetworkOutput\<List\<Task\>\>List\<TaskPayload\>HttpResponse

Red

0 de 13 completados

[Paso 13MultimóduloSepara la app, las features y la red, y arranca con startKore().](https://docs.keltam.com/kore/es/tutorial/13-multimodule/)
