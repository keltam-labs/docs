# State and intents

`Draft(title = title)` copies the field text into state and `Add` adds the task.

## Update the state

```kotlin
data class TasksState(
    val ready: Boolean = false,
    val tasks: List<Task> = emptyList(),
    val draft: String = "",
) : UiState

sealed interface TasksIntent : UiIntent {
    data object Init : TasksIntent

    data class Draft(
        val title: String,
    ) : TasksIntent

    data object Add : TasksIntent
}
```

`Draft` updates `TasksState.draft`.

```kotlin
@Action(TasksIntent.Draft::class)
fun draft(intent: TasksIntent.Draft) {
    setUiState { copy(draft = intent.title) }
}
```

In `Add`, the list and draft change together. The task already has an ID when it enters
`setUiState`. Keep the reducer pure because it can run more than once.

```kotlin
val task = Task(
    id = nextId++,
    title = title,
)
setUiState {
    copy(
        tasks = tasks + task,
        draft = "",
    )
}
```

## Try it

Open `draft` to see the new text with the list unchanged. In `add`, the third task appears and the draft clears.

EventEnter and add a task · local-initEnter and add a task · draftEnter and add a task · add

Enter and add a task · `local-init`

Initialization · `TasksViewModel` · `OnInit`

`Init` → `initialize`

New state

`draft`

```
""
```

`ready`Changed

```
true
```

`tasks`Changed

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
      "title": "Buy bread"
    },
    {
      "id": 2,
      "title": "Water the plants"
    }
  ]
  ```

Effects in order

None.

Substate changes

None.

Enter and add a task · `draft`

UI · `TasksViewModel`

`Draft` → `draft`

```
{
  "title": "Tidy the desk"
}
```

New state

`draft`Changed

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

Previous state and changes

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

- Changed · `draft`

  ```
  "" → "Tidy the desk"
  ```

Effects in order

None.

Substate changes

None.

Enter and add a task · `add`

UI · `TasksViewModel`

`Add` → `add`

New state

`draft`Changed

```
""
```

`ready`

```
true
```

`tasks`Changed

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

Previous state and changes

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

- Changed · `draft`

  ```
  "Tidy the desk" → ""
  ```
- Changed · `tasks`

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

Effects in order

None.

Substate changes

None.

## Project files

Project files`03-state-intents/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.ktchanged
        - TasksViewModel.ktchanged
    - test/

      - kotlin/

        - TasksTest.ktchanged
  - build.gradle.ktschanged
- gradle.properties
- README.mdchanged
- settings.gradle.ktschanged

Compared with `02-viewmodel`: 0 new, 6 changed.

## Checkpoint

Checkpoint

The test checks that typing preserves the list and that adding a task saves it and clears the draft.

`./gradlew -p site/tutorial/03-state-intents -Pkore.ios=false :app:test`

Check your understandingWhere does the text you type live?
In TasksState.draftIn the Add intentIn an effect

State and intents

0 of 13 completed

[Step 4EffectsReturn focus to the input field after adding a task.](https://docs.keltam.com/kore/tutorial/04-effects/)
