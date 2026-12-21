# Multimódulo

La app tiene tres módulos. `:app` inicia la aplicación de escritorio y el servidor de desarrollo.
`:tasks` reúne las capas de presentación, dominio y datos, registra los destinos de Tareas y
Sincronización y declara la interfaz de la fuente de datos remota y los mapeadores de DTO.
`:network` registra el cliente HTTP y define los DTO.

## Sigue el descubrimiento desde la app

```kotlin
implementation(project("${project.path.substringBeforeLast(':')}:tasks"))
```

```kotlin
implementation(project("${project.path.substringBeforeLast(':')}:network"))
```

`:app` depende de `:tasks` y, a su vez, `:tasks` depende de `:network`. En `app/build.gradle.kts`
verás que `:app` también depende directamente de `:network` porque el servidor de desarrollo usa los
DTO `TaskPayload` y `TaskTitle` de ese módulo.

Al compilar la app, el procesador de KSP de Kore descubre los módulos disponibles en el classpath de
compilación y genera `koreModules`. Al arrancar, `main` llama a `startKore()` con una configuración
que registra el motor HTTP y la URL base en Koin. Luego Kore carga `koreModules`.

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
                title = "Tasks · Kore",
            ) {
                MaterialTheme { TasksApp() }
            }
        }
    } finally {
        stopKoin()
    }
}
```

El módulo de tareas usa el cliente HTTP predeterminado de `:network`. El servidor de desarrollo se
ejecuta en tu equipo, así que puedes probar la app sin configurar un servidor aparte.

## Pruébalo

En la ventana, pulsa «Open sync» y luego «Reload tasks». Con «Back to tasks» vuelves a la entrada de
Tareas en la pila de navegación. En la línea de tiempo, compara `send-refresh` con `receive-refresh`
para ver cómo se comunican los dos ViewModels de `:tasks`.

En `:app`, `DiscoveryTest` comprueba que Koin reutilice el cliente HTTP y cree instancias distintas
de la fuente de datos, el repositorio, el caso de uso y la política de títulos. Luego despacha
`Init` y comprueba que la lista contenga las dos tareas que devuelve un `MockEngine` de Ktor sin
iniciar el servidor.

EventoRecarga desde otra pantalla · send-refreshRecarga desde otra pantalla · receive-refresh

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

## Archivos del proyecto

Archivos del proyecto`13-multimodule/`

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

Respecto de `12-networking`: 11 nuevos, 3 cambian, 7 se quitan.

## Punto de control

Punto de control

`:app:test` verifica los registros de Koin y el resultado de despachar `Init`. `:tasks:test` ejecuta
los escenarios del módulo de tareas, incluidos los reintentos de solicitudes HTTP, la edición y las
señales.

`./gradlew -p site/tutorial/13-multimodule -Pkore.ios=false :app:test :tasks:test`

Comprueba lo que aprendiste¿Por qué la app puede cargar el módulo de red?
La app depende directamente de `:network` y `startKore()` carga los registros de sus dependenciasLa pantalla crea el clienteKoin lee los nombres de los proyectos Gradle

Multimódulo

0 de 13 completados

[TutorialVer todos los pasosVuelve al índice para repasar el recorrido.](https://docs.keltam.com/kore/es/tutorial/)
