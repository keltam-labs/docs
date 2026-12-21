# ViewModel and actions

`TasksState` holds the data the window displays. When the screen first appears, it dispatches
`TasksIntent.Init`. Kore uses `@KoreModel` to identify `TasksViewModel` and
`@Action(TasksIntent.Init::class)` to route that intent to `initialize()`.

## From intent to action

```kotlin
@KoreModel
class TasksViewModel(
    handle: SavedStateHandle,
) : KoreViewModel<TasksState, TasksIntent, TasksEffect>(
    savedStateHandle = handle,
    defaultUiState = { TasksState() },
) {
    @Action(TasksIntent.Init::class)
    fun initialize() {
        setUiState {
            copy(
                ready = true,
                tasks = listOf(
                    Task(
                        id = 1,
                        label = "Buy bread",
                    ),
                    Task(
                        id = 2,
                        label = "Water the plants",
                    ),
                ),
            )
        }
    }
}
```

With one call to `setUiState`, `initialize()` sets `ready` to `true` and adds “Buy bread” and “Water
the plants” to `tasks`.

## Try it

Select `init` to compare the empty list in `tasks` with the two tasks that `initialize()` adds.

EventInitialize the screen · init

Initialize the screen · `init`

Initialization · `TasksViewModel` · `OnInit`

`Init` → `initialize`

New state

`ready`Changed

```
true
```

`tasks`Changed

```
[
  {
    "id": 1,
    "label": "Buy bread"
  },
  {
    "id": 2,
    "label": "Water the plants"
  }
]
```

Previous state and changes

```
{
  "ready": false,
  "tasks": []
}
```

- Changed · `ready`

  ```
  false → true
  ```
- Changed · `tasks`

  ```
  [] → [
    {
      "id": 1,
      "label": "Buy bread"
    },
    {
      "id": 2,
      "label": "Water the plants"
    }
  ]
  ```

Effects in order

None.

Substate changes

None.

## Project files

Project files`02-viewmodel/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.kt
        - TasksViewModel.ktchanged
    - test/

      - kotlin/

        - TasksTest.ktchanged
  - build.gradle.ktschanged
- gradle.properties
- README.mdchanged
- settings.gradle.ktschanged

Compared with `01-installation`: 0 new, 5 changed.

## Checkpoint

Checkpoint

The test checks both task labels and their IDs, `1` and `2`, after `Init`.

`./gradlew -p site/tutorial/02-viewmodel -Pkore.ios=false :app:test`

Check your understandingWhich function runs when you dispatch Init?
initializesetUiState directlymain

ViewModel and actions

0 of 13 completed

[Step 3State and intentsEdit the draft and add tasks.](https://docs.keltam.com/kore/tutorial/03-state-intents/)
