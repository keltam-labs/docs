# Layers

Follow an edit from the ViewModel to the data source.

## Delegate to each layer

The `Save` action calls `SaveTaskUC` and replaces the edited task in the state by ID.

```kotlin
@Action(TasksIntent.Save::class)
suspend fun save(intent: TasksIntent.Save) {
    val task = saveTask(
        title = intent.title,
        id = intent.id,
    )?.task ?: return
    setUiState { copy(tasks = tasks.map { if (it.id == task.id) task else it }) }
    disableUiSubstate<EditTask>()
    Notice(message = "Task updated").enable(duration = 3.seconds)
}
```

The use case validates the title and delegates to `TasksRepository`. Kore requires the name
`SaveTaskResult` for the result type in the same package as `SaveTaskUC`.

```kotlin
data class SaveTaskResult(
    val task: Task,
)

@UseCase
class SaveTaskUC(
    private val repository: TasksRepository,
) {
    suspend operator fun invoke(
        title: String,
        id: Int? = null,
    ): SaveTaskResult? {
        val normalized = title.trim()
        if (normalized.isBlank()) {
            return null
        }
        val task = if (id == null) {
            repository.add(title = normalized)
        } else {
            repository.edit(
                id = id,
                title = normalized,
            )
        }
        return SaveTaskResult(task = task)
    }
}
```

`@Repository` registers the implementation by its interface. To edit a task, the repository
delegates to `TasksRemoteDS` and returns the edited task. In this step the data source
keeps tasks in memory.

```kotlin
@Repository
class TasksRepositoryImpl(
    private val remote: TasksRemoteDS,
) : TasksRepository {
    override suspend fun reload(): List<Task> = remote.list()

    override suspend fun add(title: String): Task = remote.add(title = title)

    override suspend fun edit(
        id: Int,
        title: String,
    ): Task = remote.edit(
        id = id,
        title = title,
    )
```

```kotlin
fun edit(
    id: Int,
    title: String,
): Task {
    val task = Task(
        id = id,
        title = title,
    )
    tasks = tasks.map { if (it.id == id) task else it }
    return task
}
```

When adding a task, the action calls `SaveTaskUC` and updates the list and draft together
when it receives the saved task. When deleting, it removes the task with the requested ID from state.

## Try it

`buildTask` provides defaults so the test only needs to specify the task title.
The test uses Mokkery to mock `TasksRepository`. `everySuspend` defines its responses for loading and
adding tasks. The ViewModel and `SaveTaskUC` are real. After `awaitIdle`, `verifySuspend` checks that
the repository receives the trimmed title. The test also checks the state and effect.

```kotlin
@Test
fun addingTaskFocusesDraftAndDismissesNoticeAfterThreeSeconds() = runKoreTest {
    val repository = mock<TasksRepository>()
    val added = buildTask(title = "Clear the table")
    everySuspend { repository.reload() } returns emptyList()
    everySuspend { repository.add(title = added.title) } returns added
    val vm = TasksViewModel(
        handle = SavedStateHandle(),
        repository = repository,
    )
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
        verifySuspend { repository.add(title = added.title) }
        assertEquals(
            expected = added,
            actual = vm.uiState.tasks.last(),
        )
        assertEquals(
            expected = "",
            actual = vm.uiState.draft,
        )
        assertEquals(
            expected = listOf(element = TasksEffect.FocusDraft),
            actual = effects,
        )
```

The `editing` scenario checks the calls to add, edit and delete tasks. In `reload`, the first
query fails and the second returns the initial tasks.

EventAdd, edit, and delete tasks · local-initAdd, edit, and delete tasks · draftAdd, edit, and delete tasks · addAdd, edit, and delete tasks · notice-pendingAdd, edit, and delete tasks · notice-expiresAdd, edit, and delete tasks · empty-addAdd, edit, and delete tasks · editAdd, edit, and delete tasks · replace-editAdd, edit, and delete tasks · saveAdd, edit, and delete tasks · ask-deleteAdd, edit, and delete tasks · deleteLoading, error, and retry · loadingLoading, error, and retry · errorLoading, error, and retry · retryReload from another screen · signal-initReload from another screen · open-refreshReload from another screen · send-refreshReload from another screen · receive-refreshReload from another screen · back-to-tasks

Add, edit, and delete tasks · `local-init`

Initialization · `TasksViewModel` · `OnInit`

`Init` → `reload`

New state

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
  "tasks": []
}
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

Add, edit, and delete tasks · `draft`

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

- Changed · `draft`

  ```
  "" → "Tidy the desk"
  ```

Effects in order

None.

Substate changes

None.

Add, edit, and delete tasks · `add`

UI · `TasksViewModel`

`Add` → `add`

New state

`draft`Changed

```
""
```

`loading`

```
false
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

- `Notice` · Opened

  ```
  null → {
    "message": "Task added"
  }
  ```

Add, edit, and delete tasks · `notice-pending`

Timer · `TasksViewModel`

Related event `notice-expires`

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

No changes.

Effects in order

None.

Substate changes

None.

Add, edit, and delete tasks · `notice-expires`

Timer · `TasksViewModel` · `enable(3.seconds)`

Related event `add`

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

No changes.

Effects in order

None.

Substate changes

- `Notice` · Closed

  ```
  {
    "message": "Task added"
  } → null
  ```

Add, edit, and delete tasks · `empty-add`

UI · `TasksViewModel`

`Add` → `add`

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

No changes.

Effects in order

None.

Substate changes

None.

Add, edit, and delete tasks · `edit`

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

No changes.

Effects in order

None.

Substate changes

- `EditTask` · Opened

  ```
  null → {
    "id": 1,
    "title": "Buy bread"
  }
  ```

Add, edit, and delete tasks · `replace-edit`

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

No changes.

Effects in order

None.

Substate changes

- `EditTask` · Replaced

  ```
  {
    "id": 1,
    "title": "Buy bread"
  } → {
    "id": 2,
    "title": "Water the plants"
  }
  ```

Add, edit, and delete tasks · `save`

UI · `TasksViewModel`

`Save` → `save`

```
{
  "id": 2,
  "title": "Water the garden"
}
```

New state

`draft`

```
""
```

`loading`

```
false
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
    "title": "Water the garden"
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
      "title": "Water the garden"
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

- `EditTask` · Closed

  ```
  {
    "id": 2,
    "title": "Water the plants"
  } → null
  ```
- `Notice` · Opened

  ```
  null → {
    "message": "Task updated"
  }
  ```

Add, edit, and delete tasks · `ask-delete`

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
    "title": "Water the garden"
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

No changes.

Effects in order

None.

Substate changes

- `ConfirmDelete` · Opened

  ```
  null → {
    "id": 1,
    "title": "Buy bread"
  }
  ```

Add, edit, and delete tasks · `delete`

UI · `TasksViewModel`

`Delete` → `delete`

```
{
  "id": 1
}
```

New state

`draft`

```
""
```

`loading`

```
false
```

`tasks`Changed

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
      "title": "Water the garden"
    },
    {
      "id": 3,
      "title": "Tidy the desk"
    }
  ]
}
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

Effects in order

None.

Substate changes

- `ConfirmDelete` · Closed

  ```
  {
    "id": 1,
    "title": "Buy bread"
  } → null
  ```
- `Notice` · Replaced

  ```
  {
    "message": "Task updated"
  } → {
    "message": "Task deleted"
  }
  ```

Loading, error, and retry · `loading`

Initialization · `TasksViewModel` · `OnInit`

`Init` → `reload`

Related event `error`

New state

`draft`

```
""
```

`loading`Changed

```
true
```

`tasks`

```
[]
```

Previous state and changes

```
{
  "draft": "",
  "loading": false,
  "tasks": []
}
```

- Changed · `loading`

  ```
  false → true
  ```

Effects in order

None.

Substate changes

None.

Loading, error, and retry · `error`

UI · `TasksViewModel`

Related event `loading`

New state

`draft`

```
""
```

`loading`Changed

```
false
```

`tasks`

```
[]
```

Previous state and changes

```
{
  "draft": "",
  "loading": true,
  "tasks": []
}
```

- Changed · `loading`

  ```
  true → false
  ```

Effects in order

None.

Substate changes

- `Failure` · Opened

  ```
  null → {
    "message": "Could not complete the request"
  }
  ```

Loading, error, and retry · `retry`

UI · `TasksViewModel`

`Reload` → `reload`

New state

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
  "tasks": []
}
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

- `Failure` · Closed

  ```
  {
    "message": "Could not complete the request"
  } → null
  ```

Reload from another screen · `signal-init`

Initialization · `TasksViewModel` · `OnInit`

`Init` → `reload`

New state

`draft`

```
""
```

`loading`

```
false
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
  "loading": false,
  "tasks": []
}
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

Reload from another screen · `open-refresh`

UI · `TasksViewModel`

`OpenRefresh` → `openRefresh`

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

Reload from another screen · `send-refresh`

UI · `RefreshViewModel` · `AppSignal.send`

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
    "title": "Fold the laundry"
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
      "title": "Fold the laundry"
    }
  ]
  ```

Effects in order

None.

Substate changes

None.

Reload from another screen · `back-to-tasks`

UI · `RefreshViewModel`

`Back` → `back`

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

## Project files

Project files`10-layers/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.kt
        - RefreshScreen.ktremoved
        - TasksApp.ktremoved
        - TasksData.ktnew
        - TasksRoutes.kt
        - TasksScreen.ktchanged
        - TasksViewModel.ktchanged
    - test/

      - kotlin/

        - SnackbarTest.ktchanged
        - TasksScreenTest.ktremoved
        - TasksTest.ktchanged
  - build.gradle.ktschanged
- gradle.properties
- README.mdchanged
- settings.gradle.ktschanged

Compared with `09-tests`: 1 new, 7 changed, 3 removed.

## Checkpoint

Checkpoint

The tests inject TasksRepository and check that adding, editing, deleting and retrying preserve the screen contract.

`./gradlew -p site/tutorial/10-layers -Pkore.ios=false :app:test`

Check your understandingWhat does the ViewModel receive so the test can substitute the data?
The TasksRepository interfaceA TasksRemoteDS created inside the actionThe list Compose displays

Layers

0 of 13 completed

[Step 11Dependency injectionDeclare registrations with @Single, @Factory and @Named.](https://docs.keltam.com/kore/tutorial/11-injection/)
