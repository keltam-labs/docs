# Multiple modules

`:app` depends on `:tasks`, which depends on `:network`. The feature keeps its layers and registers
the Tasks and Sync destinations. `:network` registers the HTTP client and contains the DTOs that the
development server uses. `:tasks` declares the remote interface and mappers.

## Follow module discovery from the app

```kotlin
implementation(project("${project.path.substringBeforeLast(':')}:tasks"))
```

```kotlin
implementation(project("${project.path.substringBeforeLast(':')}:network"))
```

The entry point calls `startKore`, which loads the generated modules. The app supplies the HTTP engine and base URL.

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

`:network` supplies the default HTTP client for the feature. `startKore()` loads its registrations
at startup. The project includes a development server so you can run it without a backend.

## Try it

Open Sync and go back to Tasks to follow the back stack. On the timeline, select the events that send
and receive the signal. Both ViewModels remain connected within the feature. The `:app` test checks
that startup discovers the layers and that `Init` reaches the API.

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

The tests verify Koin resolution and Init dispatch along with the feature scenarios.

`./gradlew -p site/tutorial/13-multimodule -Pkore.ios=false :app:test :tasks:test`

Check your understandingWhy can the app load the networking module?
The app loads registrations from indirect dependenciesThe screen creates the clientKoin reads the Gradle project names

Multimodule

0 of 13 completed

[TutorialView all stepsReturn to the index to review the tutorial.](https://docs.keltam.com/kore/tutorial/)
