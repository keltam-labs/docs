# Substates

The delete confirmation and the notification each have their own `UiSubstate` slot.

## Open and close a confirmation dialog

`AskDelete` opens the confirmation dialog with `enableOrReplace()`. If the user confirms,
`Delete` removes the task, closes the slot and shows a notification that expires after three seconds.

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

`DialogUiSubstate` displays the dialog while the slot is open. “Cancel” closes it
with `dismiss()`. Editing uses the same pattern in a sheet.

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

Compare `ask-delete` and `delete` to see how the confirmation dialog opens and closes. In `add` and `notice-expires` you can see the timed notification.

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

The test checks opening, replacement and closing and verifies that saving and deleting change the list.

`./gradlew -p site/tutorial/06-substates -Pkore.ios=false :app:test`

Check your understandingWhich call closes the confirmation dialog after deletion?
disableUiSubstate\<ConfirmDelete\>()enableOrReplace()Notice.enable(3.seconds)

Substates

0 of 13 completed

[Step 7Loading and errorsShow global loading and let users retry a failed reload.](https://docs.keltam.com/kore/tutorial/07-loading-errors/)
