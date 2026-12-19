# Carga y errores

`Init` y `Reload` ejecutan la misma carga.

## Muestra el progreso y permite reintentar

`load()` activa `isLoading`, obtiene las tareas y publica el resultado. Si falla, abre
`Failure`. Si la corrutina se cancela, propaga la cancelación. `finally` apaga el
indicador al salir.

```kotlin
@Action(TasksIntent.Init::class, TasksIntent.Reload::class)
suspend fun reload() = load()

private suspend fun load() {
    disableUiSubstate<Failure>()
    isLoading = true
    try {
        val loaded = loadTasks(tasks)
        tasks = loaded
        setUiState { copy(tasks = loaded) }
    } catch (error: CancellationException) {
        throw error
    } catch (_: Exception) {
        Failure(message = "No se pudo completar la petición").enableOrReplace()
    } finally {
        isLoading = false
    }
}
```

Compose observa `isLoading()` para mostrar la barra. Reintentar envía `Reload` y Cerrar
descarta el aviso.

```kotlin
val loading by isLoading()
```

```kotlin
if (loading) {
    LinearProgressIndicator(modifier = Modifier.fillMaxWidth())
}
UiSubstateIsEnabled<Failure> { failure ->
    Text(text = failure.message)
    Button(onClick = { execUiIntent(intent = TasksIntent.Reload) }) {
        Text(text = "Reintentar")
    }
    Button(onClick = { disableUiSubstate<Failure>() }) {
        Text(text = "Cerrar")
    }
}
```

## Pruébalo

En `loading` la respuesta sigue pendiente. `error` apaga el indicador y abre `Failure`. `retry` termina con la lista y cierra el aviso.

EventoAgregar, editar y borrar tareas · local-initAgregar, editar y borrar tareas · draftAgregar, editar y borrar tareas · addAgregar, editar y borrar tareas · notice-expiresAgregar, editar y borrar tareas · empty-addAgregar, editar y borrar tareas · editAgregar, editar y borrar tareas · replace-editAgregar, editar y borrar tareas · saveAgregar, editar y borrar tareas · ask-deleteAgregar, editar y borrar tareas · deleteCarga, error y reintento · loadingCarga, error y reintento · errorCarga, error y reintento · retry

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

## Archivos del proyecto

Archivos del proyecto`07-carga-errores/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.kt
        - TasksScreen.ktcambia
        - TasksViewModel.ktcambia
    - test/

      - kotlin/

        - TasksTest.ktcambia
  - build.gradle.ktscambia
- gradle.properties
- README.mdcambia
- settings.gradle.ktscambia

Respecto de `06-substates`: 0 nuevos, 6 cambian.

## Punto de control

Punto de control

La prueba retiene la primera respuesta, verifica el aviso tras el fallo y comprueba que el reintento recupera la lista.

`./gradlew -p site/tutorial/07-carga-errores -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué intent vuelve a iniciar la carga después de un fallo?
ReloadDraftAdd

Carga y errores

0 de 13 completados

[Paso 8SeñalesPide a otra pantalla que recargue sus datos con AppSignal.](https://docs.keltam.com/kore/tutorial/08-senales/)
