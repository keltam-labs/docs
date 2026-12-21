# Substates

The dialog, edit form and snackbar each use a separate `UiSubstate`. `ConfirmDelete` controls the
dialog, `EditTask` controls the edit form and `Notice` supplies the snackbar message.

## Open and close a confirmation dialog

`AskDelete` calls `enableOrReplace()` to open the dialog for the selected task. If you confirm, `Delete`
removes the task, disables `ConfirmDelete` and enables `Notice` for three seconds.

```kotlin
@Action(TasksIntent.AskDelete::class)
fun askDelete(intent: TasksIntent.AskDelete) {
    ConfirmDelete(task = intent.task).enableOrReplace()
}

@Action(TasksIntent.Delete::class)
fun delete(intent: TasksIntent.Delete) {
    setUiState { copy(tasks = tasks.filterNot { it.id == intent.id }) }
    disableUiSubstate<ConfirmDelete>()
    Notice(message = "Task deleted").enable(duration = 3.seconds)
}
```

`DialogUiSubstate` shows the dialog while `ConfirmDelete` is active. “Cancel” calls `dismiss()` to close
it. The edit form works the same way in a bottom sheet. Calling `enableOrReplace()` with another
`EditTask` switches tasks without closing the sheet.

```kotlin
DialogUiSubstate<ConfirmDelete> { confirm ->
    Surface {
        Column(modifier = Modifier.padding(all = 20.dp)) {
            Text(text = "Delete “${confirm.task.title}”?")
            Button(onClick = ::dismiss) {
                Text(text = "Cancel")
            }
            Button(onClick = { execUiIntent(intent = TasksIntent.Delete(id = confirm.task.id)) }) {
                Text(text = "Delete")
            }
        }
    }
}
```

## Try it

Compare `ask-delete` and `delete` to see when the dialog opens and closes. Select `edit` and then
`replace-edit` to see which task the form displays. Compare `add` with `notice-expires`.
The test verifies that the `Notice` substate is cleared after three seconds of virtual time.

EventAdd, edit, and delete tasks · local-initAdd, edit, and delete tasks · draftAdd, edit, and delete tasks · addAdd, edit, and delete tasks · notice-expiresAdd, edit, and delete tasks · empty-addAdd, edit, and delete tasks · editAdd, edit, and delete tasks · replace-editAdd, edit, and delete tasks · saveAdd, edit, and delete tasks · ask-deleteAdd, edit, and delete tasks · delete

Add, edit, and delete tasks · `local-init`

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

Add, edit, and delete tasks · `add`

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

- `Notice` · Opened

  ```
  null → {
    "message": "Task added"
  }
  ```

Add, edit, and delete tasks · `notice-expires`

Timer · `TasksViewModel` · `enable(3.seconds)`

Related event `add`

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
  "ready": true,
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

`ready`

```
true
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
  "ready": true,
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

## Project files

Project files`06-substates/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.kt
        - TasksScreen.ktchanged
        - TasksViewModel.ktchanged
    - test/

      - kotlin/

        - TasksTest.ktchanged
  - build.gradle.ktschanged
- gradle.properties
- README.mdchanged
- settings.gradle.ktschanged

Compared with `05-compose`: 0 new, 6 changed.

## Checkpoint

Checkpoint

The test opens the edit form, switches tasks and saves. It also checks that saving and deleting update
the list and close the corresponding form or dialog.

`./gradlew -p site/tutorial/06-substates -Pkore.ios=false :app:test`

Check your understandingWhich call closes the confirmation dialog after deletion?
disableUiSubstate\<ConfirmDelete\>()enableOrReplace()Notice.enable(3.seconds)

Substates

0 of 13 completed

[Step 7Loading and errorsShow global loading and let users retry a failed reload.](https://docs.keltam.com/kore/tutorial/07-loading-errors/)
