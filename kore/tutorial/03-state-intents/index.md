# State and intents

As you type, the field’s `onValueChange` callback sends `TasksIntent.Draft(title = it)`. When you click
“Add”, the screen sends `Add` without a title. The action reads the draft from state.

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

The action for `Draft` copies the text into `TasksState.draft` and leaves the list alone.

```kotlin
@Action(TasksIntent.Draft::class)
fun draft(intent: TasksIntent.Draft) {
    setUiState { copy(draft = intent.title) }
}
```

The `Add` action trims the draft and ignores blank titles. It assigns the task an ID, then appends
the task and clears the draft in a single call to `setUiState`.

Keep the reducer pure. If the state changes during the update, Kore may run the reducer again.
Increment `nextId` outside the reducer so each task gets just one ID.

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

Select `draft` to see the text change while the list stays the same. Then select `add` to see the third
task and the empty draft.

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

The test checks that typing leaves the list intact and that `Add` appends the task and clears the
draft.

`./gradlew -p site/tutorial/03-state-intents -Pkore.ios=false :app:test`

Check your understandingWhere does the text you type live?
In TasksState.draftIn the Add intentIn an effect

State and intents

0 of 13 completed

[Step 4EffectsReturn focus to the input field after adding a task.](https://docs.keltam.com/kore/tutorial/04-effects/)
