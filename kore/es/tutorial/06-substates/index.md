# Substates

La confirmación de borrado y el aviso tienen su propio slot de `UiSubstate`.

## Abre y cierra una confirmación

`AskDelete` abre la confirmación con `enableOrReplace()`. Si el usuario confirma,
`Delete` quita la tarea, cierra el slot y muestra un aviso que vence en tres segundos.

```kotlin
@Action(TasksIntent.AskDelete::class)
fun askDelete(intent: TasksIntent.AskDelete) {
    ConfirmDelete(task = intent.task).enableOrReplace()
}

@Action(TasksIntent.Delete::class)
fun delete(intent: TasksIntent.Delete) {
    setUiState { copy(tasks = tasks.filterNot { it.id == intent.id }) }
    disableUiSubstate<ConfirmDelete>()
    Notice(message = "Task deleted").enable(duration = 3.seconds)
}
```

`DialogUiSubstate` muestra el diálogo mientras el slot está abierto. «Cancel» lo cierra
con `dismiss()`. La edición usa el mismo patrón en una hoja.

```kotlin
DialogUiSubstate<ConfirmDelete> { confirm ->
    Surface {
        Column(modifier = Modifier.padding(all = 20.dp)) {
            Text(text = "Delete “${confirm.task.title}”?")
            Button(onClick = ::dismiss) {
                Text(text = "Cancel")
            }
            Button(onClick = { execUiIntent(intent = TasksIntent.Delete(id = confirm.task.id)) }) {
                Text(text = "Delete")
            }
        }
    }
}
```

## Pruébalo

Compara `ask-delete` y `delete` para ver cómo se abre y se cierra la confirmación. En `add` y `notice-expires` puedes observar el aviso temporizado.

EventoAgrega, edita y elimina tareas · local-initAgrega, edita y elimina tareas · draftAgrega, edita y elimina tareas · addAgrega, edita y elimina tareas · notice-expiresAgrega, edita y elimina tareas · empty-addAgrega, edita y elimina tareas · editAgrega, edita y elimina tareas · replace-editAgrega, edita y elimina tareas · saveAgrega, edita y elimina tareas · ask-deleteAgrega, edita y elimina tareas · delete

Agrega, edita y elimina tareas · `local-init`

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

Agrega, edita y elimina tareas · `add`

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
  "ready": true,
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
  "ready": true,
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
  "ready": true,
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
  "ready": true,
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
  "ready": true,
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
  "ready": true,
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

`ready`

```
true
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
  "ready": true,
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

Archivos del proyecto`06-substates/`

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

Respecto de `05-compose`: 0 nuevos, 6 cambian.

## Punto de control

Punto de control

La prueba verifica apertura, reemplazo y cierre, y comprueba que guardar y borrar modifican la lista.

`./gradlew -p site/tutorial/06-substates -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué llamada cierra la confirmación después de borrar?
disableUiSubstate\<ConfirmDelete\>()enableOrReplace()Notice.enable(3.seconds)

Substates

0 de 13 completados

[Paso 7Carga y erroresMuestra la carga global y permite reintentar una recarga fallida.](https://docs.keltam.com/kore/es/tutorial/07-loading-errors/)
