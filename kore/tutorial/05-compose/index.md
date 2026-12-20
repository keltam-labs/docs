# Compose

`Main.kt` handles Koin, the window and the theme. The `TasksApp` screen now handles
the connection to the ViewModel in the `tutorial.tasks` package.

## Connect the focus handler

`Stateful<TasksViewModel>` gets the ViewModel from Koin. `uiState()` supplies the text and list,
`OnInit` sends `Init` once per ViewModel and gestures send `Draft` and `Add` with `execUiIntent`.
`OnUiEffect` receives `FocusDraft` and uses the field’s `FocusRequester`.

```kotlin
@Composable
fun TasksApp() = Stateful<TasksViewModel> {
    val state by uiState()
    val draftFocus = remember {
        FocusRequester()
    }

    OnInit { execUiIntent(intent = TasksIntent.Init) }
    OnUiEffect { effect ->
        when (effect) {
            TasksEffect.FocusDraft -> draftFocus.requestFocus()
        }
    }
```

```kotlin
OutlinedTextField(
    value = state.draft,
    onValueChange = { execUiIntent(intent = TasksIntent.Draft(title = it)) },
    label = {
        Text(text = "New task")
    },
    singleLine = true,
    modifier = Modifier.focusRequester(focusRequester = draftFocus),
)
Button(
    enabled = state.draft.isNotBlank(),
    onClick = { execUiIntent(intent = TasksIntent.Add) },
) {
    Text(text = "Add")
}
```

The [Compose guide](https://docs.keltam.com/kore/guides/compose/) lists the `Stateful` interactors.

## Try it

In `add` you can see the contract the screen uses. To test focus in the window, run `:app:run` as described in the README and use the button to add a task.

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

Project files`05-compose/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.ktchanged
        - TasksScreen.ktnew
        - TasksViewModel.ktchanged
    - test/

      - kotlin/

        - TasksTest.ktchanged
  - build.gradle.ktschanged
- gradle.properties
- README.mdchanged
- settings.gradle.ktschanged

Compared with `04-effects`: 1 new, 6 changed.

## Checkpoint

Checkpoint

The JVM test checks the state and effect that Compose uses. Check focus in the window.

`./gradlew -p site/tutorial/05-compose -Pkore.ios=false :app:test`

Check your understandingWhat calls requestFocus?
OnUiEffect in TasksAppThe Add action in the ViewModelOnInit when loading the list

Compose

0 of 13 completed

[Step 6SubstatesConfirm with a dialog, edit in a bottom sheet and show a snackbar.](https://docs.keltam.com/kore/tutorial/06-substates/)
