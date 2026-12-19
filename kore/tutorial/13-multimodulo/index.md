# Multimódulo

`:app` depende de `:tasks`, que depende de `:network`. La feature conserva las capas y registra los destinos de Tareas y Sincronización. `:network` registra el cliente HTTP y contiene los DTO que usa el servidor de desarrollo. `:tasks` declara la interfaz remota y los mappers.

## Sigue el descubrimiento desde la app

```kotlin
implementation(project("${project.path.substringBeforeLast(':')}:tasks"))
```

```kotlin
implementation(project("${project.path.substringBeforeLast(':')}:network"))
```

El punto de entrada llama a `startKore`, que carga los módulos generados. La app aporta el motor HTTP y la URL base.

```kotlin
fun main() = withDevServer { engine, url ->
    startKore {
        modules(
            modules = module {
                single { engine }
                single(qualifier = named(name = "tasks-base-url")) { url }
            },
        )
    }
    try {
        application {
            Window(
                onCloseRequest = ::exitApplication,
                title = "Tareas · Kore",
            ) {
                MaterialTheme { TasksApp() }
            }
        }
    } finally {
        stopKoin()
    }
}
```

`:network` aporta el cliente HTTP por defecto que usa la feature. `startKore()` carga sus registros
al iniciar la app. Para ejecutar sin backend, el proyecto trae un servidor de desarrollo.

## Pruébalo

Abre Sincronización y vuelve a Tareas para recorrer la pila. En la línea de tiempo, selecciona el envío y la recepción de la señal. Los dos ViewModels siguen conectados
dentro de la feature. El test de `:app` comprueba que el arranque descubre las capas
y que `Init` llega hasta la API.

EventoRecargar desde otra pantalla · send-refreshRecargar desde otra pantalla · receive-refresh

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

## Archivos del proyecto

Archivos del proyecto`13-multimodulo/`

- app/

  - src/

    - main/

      - kotlin/

        - DevServer.kt
        - Main.kt
        - Network.ktse quita
        - TasksData.ktse quita
        - TasksRoutes.ktse quita
        - TasksScreen.ktse quita
        - TasksViewModel.ktse quita
    - test/

      - kotlin/

        - support/

          - TaskResponses.ktse quita
        - DiscoveryTest.ktnuevo
        - TasksTest.ktse quita
  - build.gradle.ktscambia
- network/

  - src/

    - main/

      - kotlin/

        - Network.ktnuevo
  - build.gradle.ktsnuevo
- tasks/

  - src/

    - main/

      - kotlin/

        - TasksData.ktnuevo
        - TasksRoutes.ktnuevo
        - TasksScreen.ktnuevo
        - TasksViewModel.ktnuevo
    - test/

      - kotlin/

        - support/

          - TaskResponses.ktnuevo
        - TasksTest.ktnuevo
  - build.gradle.ktsnuevo
- build.gradle.ktsnuevo
- gradle.properties
- README.mdcambia
- settings.gradle.ktscambia

Respecto de `12-red`: 11 nuevos, 3 cambian, 7 se quitan.

## Punto de control

Punto de control

Las pruebas verifican la resolución de Koin y el despacho de Init, además de los escenarios de la feature.

`./gradlew -p site/tutorial/13-multimodulo -Pkore.ios=false :app:test :tasks:test`

Comprueba lo que aprendiste¿Por qué puede cargarse la red desde la app?
La app carga los registros de sus dependencias indirectasLa pantalla crea el clienteKoin lee los nombres de los proyectos Gradle

Multimódulo

0 de 13 completados

[TutorialVer todos los pasosVuelve al índice para repasar el recorrido.](https://docs.keltam.com/kore/tutorial/)
