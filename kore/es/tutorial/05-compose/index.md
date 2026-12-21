# Compose

`Main.kt` inicia Koin, abre la ventana y aplica el tema. En el paquete `tutorial.tasks`, `TasksApp`
conecta la interfaz con `TasksViewModel`.

## Conecta el foco

`Stateful<TasksViewModel>` obtiene el ViewModel de Koin. `OnInit` envía `Init` una vez por cada
instancia del ViewModel. La pantalla lee el borrador y la lista con `uiState()`.

Cada vez que escribes, el campo llama a `execUiIntent` para despachar `Draft`. Al pulsar «Add», el
botón usa la misma función para despachar `Add`. Cuando `OnUiEffect` recibe `FocusDraft`, llama a
`requestFocus()` en el `FocusRequester` del campo.

```kotlin
@Composable
fun TasksApp() = Stateful<TasksViewModel> {
    val state by uiState()
    val draftFocus = remember {
        FocusRequester()
    }

    OnInit { execUiIntent(intent = TasksIntent.Init) }
    OnUiEffect { effect ->
        when (effect) {
            TasksEffect.FocusDraft -> draftFocus.requestFocus()
        }
    }
```

```kotlin
OutlinedTextField(
    value = state.draft,
    onValueChange = { execUiIntent(intent = TasksIntent.Draft(title = it)) },
    label = {
        Text(text = "New task")
    },
    singleLine = true,
    modifier = Modifier.focusRequester(focusRequester = draftFocus),
)
Button(
    enabled = state.draft.isNotBlank(),
    onClick = { execUiIntent(intent = TasksIntent.Add) },
) {
    Text(text = "Add")
}
```

La [guía de Compose](https://docs.keltam.com/kore/es/guides/compose/) reúne los interactores de `Stateful`.

## Pruébalo

Selecciona `add` para ver el cambio de estado y el efecto. Para probar el foco, ejecuta `:app:run` como
indica el README de este paso. Escribe un título, pulsa «Add» y empieza a escribir el siguiente sin
hacer clic en el campo.

EventoEscribe y agrega una tarea · local-initEscribe y agrega una tarea · draftEscribe y agrega una tarea · addEscribe y agrega una tarea · empty-addEscribe y agrega una tarea · second-draftEscribe y agrega una tarea · second-add

Escribe y agrega una tarea · `local-init`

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

Escribe y agrega una tarea · `draft`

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

Escribe y agrega una tarea · `add`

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

Ninguno.

Escribe y agrega una tarea · `empty-add`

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

Escribe y agrega una tarea · `second-draft`

UI · `TasksViewModel`

`Draft` → `draft`

```
{
  "title": "Hang up the laundry"
}
```

Nuevo estado

`draft`Modificado

```
"Hang up the laundry"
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

- Modificado · `draft`

  ```
  "" → "Hang up the laundry"
  ```

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

Escribe y agrega una tarea · `second-add`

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
  },
  {
    "id": 4,
    "title": "Hang up the laundry"
  }
]
```

Estado anterior y cambios

```
{
  "draft": "Hang up the laundry",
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

- Modificado · `draft`

  ```
  "Hang up the laundry" → ""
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
      "title": "Water the plants"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    },
    {
      "id": 4,
      "title": "Hang up the laundry"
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

Ninguno.

## Archivos del proyecto

Archivos del proyecto`05-compose/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.ktcambia
        - TasksScreen.ktnuevo
        - TasksViewModel.ktcambia
    - test/

      - kotlin/

        - TasksTest.ktcambia
  - build.gradle.ktscambia
- gradle.properties
- README.mdcambia
- settings.gradle.ktscambia

Respecto de `04-effects`: 1 nuevo, 6 cambian.

## Punto de control

Punto de control

La prueba de la JVM verifica el estado y el efecto `FocusDraft`. Comprueba en la ventana que el campo
recupera el foco.

`./gradlew -p site/tutorial/05-compose -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué ejecuta requestFocus?
OnUiEffect en TasksAppLa acción Add del ViewModelOnInit al cargar la lista

Compose

0 de 13 completados

[Paso 6SubstatesConfirma con un diálogo, edita en un panel inferior y avisa con un snackbar.](https://docs.keltam.com/kore/es/tutorial/06-substates/)
