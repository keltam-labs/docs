# Pruebas

Prueba el efecto de foco y el tiempo de vida del snackbar.

## Controla el reloj

`runKoreTest` instala un dispatcher de prueba. El test conecta el despacho generado,
envía los intents y observa `FocusDraft` y `Notice`.

```kotlin
@Test
fun addingTaskFocusesDraftAndDismissesNoticeAfterThreeSeconds() = runKoreTest {
    val vm = TasksViewModel(handle = SavedStateHandle())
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
        assertEquals(
            expected = listOf(element = TasksEffect.FocusDraft),
            actual = effects,
        )

        advanceTimeBy(delayTimeMillis = 2_999)
        assertEquals(
            expected = Notice(message = "Tarea agregada"),
            actual = vm.getUiSubstate<Notice>(),
        )
        advanceTimeBy(delayTimeMillis = 1)
        runCurrent()
        assertNull(actual = vm.getUiSubstate<Notice>())
    } finally {
        vm.viewModelScope.cancel()
    }
}
```

`advanceTimeBy` mueve el reloj virtual. A los 2 999 ms el aviso sigue abierto.
`runCurrent()` ejecuta el vencimiento al llegar a los 3 000 ms.

La prueba del escenario de señales también recoge las órdenes del ViewModel.
`assertNavigated(route = RefreshRoute)` comprueba la apertura y `assertBack()` comprueba la vuelta.
Consulta [Pruebas unitarias, de UI y de integración](https://docs.keltam.com/kore/guias/pruebas/#navegaci%C3%B3n).

Este ViewModel guarda las tareas en su estado. En [Capas](https://docs.keltam.com/kore/tutorial/10-capas/) aparece
la interfaz del repositorio y el test usa Mokkery para controlar sus respuestas. El ViewModel
y el caso de uso siguen siendo reales.

## Comprueba el destino visible

`TasksScreenTest` monta la app con el registro generado. El botón lleva el tag `tasks.refresh`,
definido en `TasksTags` junto a la pantalla. Tras el clic, el test espera al destino y comprueba su texto.
`@AfterTest` cierra Koin.

```kotlin
@Composable
fun TasksApp() {
    KoreNavHost(start = TasksRoute)
}
```

```kotlin
internal object TasksTags {
    const val REFRESH = "tasks.refresh"
}
```

```kotlin
@KoreScreen(
    route = RefreshRoute::class,
    deepLink = KoreScreen.NO_LINK,
)
@Composable
internal fun RefreshScreen() = Stateful<RefreshViewModel> {
    Column(
        modifier = Modifier.padding(all = 16.dp),
        verticalArrangement = Arrangement.spacedBy(space = 12.dp),
    ) {
        Button(onClick = { execUiIntent(intent = RefreshIntent.Request) }) {
            Text(text = "Recargar tareas")
```

```kotlin
@Test
fun `Dadas las tareas cuando se abre la sincronizacion entonces aparece la recarga`() = runComposeUiTest {
    startKore()
    setContent {
        TasksApp()
    }

    onNodeWithTag(testTag = TasksTags.REFRESH).performClick()

    waitUntilExactlyOneExists(
        matcher = hasText(text = "Recargar tareas"),
        timeoutMillis = 5_000,
    )
    onNodeWithText(text = "Recargar tareas").assertIsDisplayed()
}
```

## Pruébalo

Compara `add`, `notice-pending` y `notice-expires`. En los dos últimos eventos el reloj avanza sin enviar otro intent.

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

Archivos del proyecto`09-tests/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.kt
        - RefreshScreen.ktnuevo
        - TasksApp.ktnuevo
        - TasksRoutes.kt
        - TasksScreen.ktcambia
        - TasksViewModel.kt
    - test/

      - kotlin/

        - SnackbarTest.ktnuevo
        - TasksScreenTest.ktnuevo
        - TasksTest.ktcambia
  - build.gradle.ktscambia
- gradle.properties
- README.mdcambia
- settings.gradle.ktscambia

Respecto de `08-senales`: 4 nuevos, 5 cambian.

## Punto de control

Punto de control

La prueba comprueba el efecto de foco, el aviso antes del plazo y su cierre justo al vencer. La prueba de UI abre la sincronización.

`./gradlew -p site/tutorial/09-tests -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué ejecuta las tareas programadas para el instante exacto al que acabas de avanzar?
runCurrent()collectUiEffects()bindKoreIntents()

Pruebas

0 de 13 completados

[Paso 10CapasExtrae casos de uso, repositorios y fuentes de datos.](https://docs.keltam.com/kore/tutorial/10-capas/)
