# Effects

After you add a task, the text field should regain focus so you can type the next title. The view model
emits a one-off effect, `FocusDraft`. In this step, `OnUiEffect` consumes it without moving focus. In
step 5, you’ll connect it to the field.

## Emit after saving

`TasksEffect` defines `FocusDraft`. For a nonblank title, the `Add` action updates the list and clears
the draft, then calls `TasksEffect.FocusDraft.send()`. The list and draft stay in state so Compose can
display them again without repeating the focus request.

Changes since 03-state-intents+4−1

```kotlin
29 collapsed lines
package tutorial

import androidx.lifecycle.SavedStateHandle
import com.keltam.kore.Action
import com.keltam.kore.KoreModel
import com.keltam.kore.KoreViewModel
import com.keltam.kore.UiEffect
import com.keltam.kore.UiIntent
import com.keltam.kore.UiState

data class Task(
    val id: Int,
    val title: String,
)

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

sealed interface TasksEffect : UiEffect
sealed interface TasksEffect : UiEffect {
    data object FocusDraft : TasksEffect
}

@KoreModel
44 collapsed lines
class TasksViewModel(
    handle: SavedStateHandle,
) : KoreViewModel<TasksState, TasksIntent, TasksEffect>(
    savedStateHandle = handle,
    defaultUiState = { TasksState() },
) {
    private var nextId = 3

    @Action(TasksIntent.Init::class)
    fun initialize() {
        setUiState {
            copy(
                ready = true,
                tasks = listOf(
                    Task(
                        id = 1,
                        title = "Buy bread",
                    ),
                    Task(
                        id = 2,
                        title = "Water the plants",
                    ),
                ),
            )
        }
    }

    @Action(TasksIntent.Draft::class)
    fun draft(intent: TasksIntent.Draft) {
        setUiState { copy(draft = intent.title) }
    }

    @Action(TasksIntent.Add::class)
    fun add() {
        val title = uiState.draft.trim()
        if (title.isNotEmpty()) {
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
            TasksEffect.FocusDraft.send()
        }
    }
}
```

The [MVI concepts guide](https://docs.keltam.com/kore/guides/concepts/) explains the role of effects.

## Try it

Compare `add` with `empty-add`. The first adds a task and emits `FocusDraft`. The second leaves the
list unchanged and emits no effect. Select `second-add` to see what happens with another valid
title.

EventEnter and add a task · local-initEnter and add a task · draftEnter and add a task · addEnter and add a task · empty-addEnter and add a task · second-draftEnter and add a task · second-add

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

1. ```
   {
     "type": "FocusDraft"
   }
   ```

Substate changes

None.

Enter and add a task · `empty-add`

UI · `TasksViewModel`

`Add` → `add`

New state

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
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    }
  ]
}
```

No changes.

Effects in order

None.

Substate changes

None.

Enter and add a task · `second-draft`

UI · `TasksViewModel`

`Draft` → `draft`

```
{
  "title": "Hang up the laundry"
}
```

New state

`draft`Changed

```
"Hang up the laundry"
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
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    }
  ]
}
```

- Changed · `draft`

  ```
  "" → "Hang up the laundry"
  ```

Effects in order

None.

Substate changes

None.

Enter and add a task · `second-add`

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
  },
  {
    "id": 4,
    "title": "Hang up the laundry"
  }
]
```

Previous state and changes

```
{
  "draft": "Hang up the laundry",
  "ready": true,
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

- Changed · `draft`

  ```
  "Hang up the laundry" → ""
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
      "title": "Water the plants"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    },
    {
      "id": 4,
      "title": "Hang up the laundry"
    }
  ]
  ```

Effects in order

1. ```
   {
     "type": "FocusDraft"
   }
   ```

Substate changes

None.

## Project files

Project files`04-effects/`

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

Compared with `03-state-intents`: 0 new, 6 changed.

## Checkpoint

Checkpoint

The test dispatches `Add` three times. Each valid title produces one effect, and the empty draft
produces none.

`./gradlew -p site/tutorial/04-effects -Pkore.ios=false :app:test`

Check your understandingWhen does the app send FocusDraft?
After saving a valid taskWhenever the draft changesEvery time Compose redraws the screen

Effects

0 of 13 completed

[Step 5ComposeConnect state, gestures and effects to the screen with Stateful.](https://docs.keltam.com/kore/tutorial/05-compose/)
