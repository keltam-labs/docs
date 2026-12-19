# Compose

`Main.kt` se encarga de Koin, la ventana y el tema. La pantalla `TasksApp` concentra ahora la
conexión con el ViewModel en el paquete `tutorial.tasks`.

## Conecta el foco

`Stateful<TasksViewModel>` toma el ViewModel de Koin. `uiState()` alimenta el texto y la lista,
`OnInit` envía `Init` una vez por ViewModel, y los gestos envían `Draft` y `Add` con `execUiIntent`.
`OnUiEffect` recibe `FocusDraft` y usa el `FocusRequester` asociado al campo.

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
        Text(text = "Nueva tarea")
    },
    singleLine = true,
    modifier = Modifier.focusRequester(focusRequester = draftFocus),
)
Button(
    enabled = state.draft.isNotBlank(),
    onClick = { execUiIntent(intent = TasksIntent.Add) },
) {
    Text(text = "Agregar")
}
```

La [guía de Compose](https://docs.keltam.com/kore/guias/compose/) reúne los interactores de `Stateful`.

## Pruébalo

En `add` puedes ver el contrato que consume la pantalla. Para probar el foco en la ventana, corre `:app:run` como indica el README y agrega una tarea con el botón.

EventoEscribir y agregar una tarea · local-initEscribir y agregar una tarea · draftEscribir y agregar una tarea · addEscribir y agregar una tarea · empty-addEscribir y agregar una tarea · second-draftEscribir y agregar una tarea · second-add

Escribir y agregar una tarea · `local-init`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `initialize`

Estado nuevo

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

Escribir y agregar una tarea · `draft`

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

`ready`

```
true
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
  "ready": true,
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

Escribir y agregar una tarea · `add`

Interfaz · `TasksViewModel`

`Add` → `add`

Estado nuevo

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
  "ready": true,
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

Ninguno.

Escribir y agregar una tarea · `empty-add`

Interfaz · `TasksViewModel`

`Add` → `add`

Estado nuevo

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
  "ready": true,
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

Escribir y agregar una tarea · `second-draft`

Interfaz · `TasksViewModel`

`Draft` → `draft`

```
{
  "title": "Tender la ropa"
}
```

Estado nuevo

`draft`Modificado

```
"Tender la ropa"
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
  "ready": true,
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

- Modificado · `draft`

  ```
  "" → "Tender la ropa"
  ```

Efectos en orden

Ninguno.

Cambios de substates

Ninguno.

Escribir y agregar una tarea · `second-add`

Interfaz · `TasksViewModel`

`Add` → `add`

Estado nuevo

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
    "title": "Comprar pan"
  },
  {
    "id": 2,
    "title": "Regar las plantas"
  },
  {
    "id": 3,
    "title": "Ordenar el escritorio"
  },
  {
    "id": 4,
    "title": "Tender la ropa"
  }
]
```

Estado anterior y diferencias

```
{
  "draft": "Tender la ropa",
  "ready": true,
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

- Modificado · `draft`

  ```
  "Tender la ropa" → ""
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
      "title": "Regar las plantas"
    },
    {
      "id": 3,
      "title": "Ordenar el escritorio"
    },
    {
      "id": 4,
      "title": "Tender la ropa"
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

Respecto de `04-efectos`: 1 nuevo, 6 cambian.

## Punto de control

Punto de control

La prueba JVM comprueba el estado y el efecto que consume Compose. El foco se comprueba en la ventana.

`./gradlew -p site/tutorial/05-compose -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué ejecuta requestFocus?
OnUiEffect en TasksAppLa acción Add del ViewModelOnInit al cargar la lista

Compose

0 de 13 completados

[Paso 6SubstatesConfirma con un diálogo, edita en un panel inferior y avisa con un snackbar.](https://docs.keltam.com/kore/tutorial/06-substates/)
