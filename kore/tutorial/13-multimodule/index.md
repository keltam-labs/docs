# Multiple modules

The app has three modules. `:app` starts the desktop app and the development server. `:tasks`
contains the presentation, domain and data layers. It registers the Tasks and Sync destinations and
declares the remote data source interface and DTO mappers. `:network` registers the HTTP client and
defines the DTOs.

## Follow module discovery from the app

```kotlin
implementation(project("${project.path.substringBeforeLast(':')}:tasks"))
```

```kotlin
implementation(project("${project.path.substringBeforeLast(':')}:network"))
```

`:app` depends on `:tasks`, which depends on `:network`. Open `app/build.gradle.kts` to see the
other dependency. `:app` also depends directly on `:network` because its development server uses
`TaskPayload` and `TaskTitle` from that module.

At compile time, Kore’s KSP processor discovers the modules on the compile classpath and generates
`koreModules`. At startup, `main` calls `startKore()` with a configuration that registers the HTTP
engine and base URL in Koin. Kore then loads `koreModules`.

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

The feature uses the default HTTP client from `:network`. The development server runs locally, so you
can try the app without setting up a separate backend.

## Try it

In the window, click “Open sync”, then “Reload tasks” and “Back to tasks” to return to the previous back
stack entry. In the timeline, compare `send-refresh` and `receive-refresh` to see how the two view
models in `:tasks` communicate.

In `:app`, `DiscoveryTest` checks that Koin reuses the HTTP client and creates separate instances of
the data source, repository, use case and title policy. It then dispatches `Init` and checks the two
tasks that a Ktor `MockEngine` returns without starting the server.

EventReload from another screen · send-refreshReload from another screen · receive-refresh

Reload from another screen · `send-refresh`

UI · `RefreshViewModel`

`Request` → `refresh`

Related event `receive-refresh`

New state

Previous state and changes

```
{}
```

No changes.

Effects in order

None.

Substate changes

None.

Reload from another screen · `receive-refresh`

Signal · `TasksViewModel` · `onSignal`

`ReloadFromSignal` → `reloadFromSignal`

Related event `send-refresh`

New state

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

Previous state and changes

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

No changes.

Effects in order

None.

Substate changes

None.

## Project files

Project files`13-multimodule/`

- app/

  - src/

    - main/

      - kotlin/

        - DevServer.kt
        - Main.kt
        - Network.ktremoved
        - TasksData.ktremoved
        - TasksRoutes.ktremoved
        - TasksScreen.ktremoved
        - TasksViewModel.ktremoved
    - test/

      - kotlin/

        - support/

          - TaskResponses.ktremoved
        - DiscoveryTest.ktnew
        - TasksTest.ktremoved
  - build.gradle.ktschanged
- network/

  - src/

    - main/

      - kotlin/

        - Network.ktnew
  - build.gradle.ktsnew
- tasks/

  - src/

    - main/

      - kotlin/

        - TasksData.ktnew
        - TasksRoutes.ktnew
        - TasksScreen.ktnew
        - TasksViewModel.ktnew
    - test/

      - kotlin/

        - support/

          - TaskResponses.ktnew
        - TasksTest.ktnew
  - build.gradle.ktsnew
- build.gradle.ktsnew
- gradle.properties
- README.mdchanged
- settings.gradle.ktschanged

Compared with `12-networking`: 11 new, 3 changed, 7 removed.

## Checkpoint

Checkpoint

`:app:test` checks the Koin registrations and the result of dispatching `Init`. `:tasks:test` runs the
feature scenarios, including HTTP retries, edits and signals.

`./gradlew -p site/tutorial/13-multimodule -Pkore.ios=false :app:test :tasks:test`

Check your understandingWhy can the app load the networking module?
The app depends directly on `:network`, and `startKore()` loads the registrations of its dependenciesThe screen creates the clientKoin reads the Gradle project names

Multimodule

0 of 13 completed

[TutorialView all stepsReturn to the index to review the tutorial.](https://docs.keltam.com/kore/tutorial/)
