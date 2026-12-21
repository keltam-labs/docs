# Pruebas

Verifica que al agregar una tarea el ViewModel emita `FocusDraft` y que el subestado `Notice`
siga activo durante tres segundos de tiempo virtual.

## Controla el reloj

`runKoreTest` configura un dispatcher de prueba para Kore. Crea `TasksViewModel` dentro del bloque
para que use el reloj de la prueba. Como `SnackbarTest` crea el ViewModel directamente, llama
a `bindKoreIntents` para conectarlo con la función que genera Kore, `dispatchTasksViewModelIntent`.

Llama a `collectUiEffects` para empezar a registrar los efectos antes de despachar los intents.
Después de despachar `Add`, busca `FocusDraft` entre los efectos y consulta el subestado `Notice`
con `getUiSubstate`.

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
        vm.execUiIntent(intent = TasksIntent.Draft(title = "  Clear the table  "))
        vm.execUiIntent(intent = TasksIntent.Add)
        runCurrent()
        assertEquals(
            expected = Notice(message = "Task added"),
            actual = vm.getUiSubstate<Notice>(),
        )
        awaitIdle(owner = vm)
        assertEquals(
            expected = listOf(element = TasksEffect.FocusDraft),
            actual = effects,
        )

        advanceTimeBy(delayTimeMillis = 2_999)
        assertEquals(
            expected = Notice(message = "Task added"),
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

Con `advanceTimeBy` adelantas el reloj virtual. A los 2999 ms, `Notice` sigue activo. Avanza un
milisegundo más y llama a `runCurrent()` para ejecutar la tarea que cierra el aviso justo a los 3000 ms.

La prueba de señales recoge las órdenes de navegación de ambos ViewModels. Con
`assertNavigated(route = RefreshRoute)` comprueba que `TasksViewModel` pidió abrir Sincronización y
con `assertBack()`, que `RefreshViewModel` pidió volver. La prueba de Compose de la siguiente
sección comprueba qué aparece en pantalla. Consulta [Pruebas unitarias, de UI y de
integración](https://docs.keltam.com/kore/es/guides/testing/#navegaci%C3%B3n).

En este paso, `TasksViewModel` guarda las tareas en su estado. En [Capas](https://docs.keltam.com/kore/es/tutorial/10-layers/)
definirás la interfaz del repositorio y usarás Mokkery para controlar sus respuestas. Así podrás probar
el ViewModel y el caso de uso reales.

## Comprueba el destino visible

`TasksScreenTest` inicia Kore y muestra `TasksApp` con el registro generado. Busca el botón «Open sync»
por la etiqueta `tasks.refresh` que define `TasksTags` en el archivo de la pantalla. Tras pulsar el
botón, espera a que aparezca «Reload tasks» y verifica que esté visible. Al terminar, la función con
`@AfterTest` llama a `stopKoin()`.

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
            Text(text = "Reload tasks")
```

```kotlin
@Test
fun `openingSyncFromTasksShowsReloadButton`() = runComposeUiTest {
    startKore()
    setContent {
        TasksApp()
    }

    onNodeWithTag(testTag = TasksTags.REFRESH).performClick()

    waitUntilExactlyOneExists(
        matcher = hasText(text = "Reload tasks"),
        timeoutMillis = 5_000,
    )
    onNodeWithText(text = "Reload tasks").assertIsDisplayed()
}
```

## Pruébalo

Compara `add`, `notice-pending` y `notice-expires`. En los dos últimos eventos, la prueba adelanta el
reloj sin enviar otro intent.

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

Respecto de `08-signals`: 4 nuevos, 5 cambian.

## Punto de control

Punto de control

`SnackbarTest` verifica el efecto de foco y comprueba que el aviso siga activo a los 2999 ms y
desaparezca a los 3000 ms. `TasksScreenTest` abre Sincronización y verifica que se vea «Reload tasks».

`./gradlew -p site/tutorial/09-tests -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué ejecuta las tareas programadas para el instante exacto al que acabas de avanzar?
runCurrent()collectUiEffects()bindKoreIntents()

Pruebas

0 de 13 completados

[Paso 10CapasExtrae casos de uso, repositorios y fuentes de datos.](https://docs.keltam.com/kore/es/tutorial/10-layers/)
