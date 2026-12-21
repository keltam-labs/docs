# Networking

## Declare the HTTP source

Call `networking()` in the `kore` block to add `kore-networking`. Annotate `taskClient` with
`@HttpClientInstance` to register the Ktor client. Koin resolves the engine by type
(`HttpClientEngine`) and the base URL by type (`String`) and qualifier (`tasks-base-url`).

```kotlin
@HttpClientInstance
fun taskClient(
    engine: HttpClientEngine,
    @Named(value = "tasks-base-url") baseUrl: String,
): HttpClient = HttpClient(engine = engine) {
    expectSuccess = true
    defaultRequest { url(urlString = baseUrl) }
    install(plugin = ContentNegotiation) { json() }
}
```

`TasksRemoteDS` declares the HTTP routes. Each method returns a `NetworkOutput`. Kore generates
`TasksRemoteDSImpl` and uses the `@DtoMapper` functions to turn each `TaskPayload` into a `Task` and
each `TaskDraft` into a serializable `TaskTitle` request body.

```kotlin
data class Task(
    val id: Int,
    val title: String,
)

data class TaskDraft(
    val title: String,
)

@DtoMapper
fun TaskPayload.toTask(): Task = Task(
    id = id,
    title = title,
)

@DtoMapper
fun TaskDraft.toTaskTitle(): TaskTitle = TaskTitle(title = title)

@RemoteDS
interface TasksRemoteDS {
    @Get(path = "tasks")
    suspend fun list(): NetworkOutput<List<Task>>

    @Post(path = "tasks")
    suspend fun add(
        @Body draft: TaskDraft,
    ): NetworkOutput<Task>

    @Put(path = "tasks/{id}")
    suspend fun edit(
        @Path id: Int,
        @Body draft: TaskDraft,
    ): NetworkOutput<Task>

    @Delete(path = "tasks/{id}")
    suspend fun delete(
        @Path id: Int,
    ): NetworkOutput<Unit>
}
```

The repository returns the result from the data source. `SaveTaskUC` uses `TitlePolicy` to trim the
title. If it’s blank, the use case returns `Output.Success(data = null)` without sending a request.
Otherwise, it uses `map` to wrap the saved task in `SaveTaskResult` on success.

If a request fails, `request` activates `Failure` and leaves the list intact. A failed edit keeps
the form open, and a failed deletion keeps the confirmation dialog open.

When you add a task, `Add` clears the draft just before sending the request. If the request fails,
the action restores the trimmed title only if the field is still empty. That way, you keep anything
you typed while waiting.

```kotlin
private suspend fun <T> request(send: suspend () -> NetworkOutput<T>): T? {
    disableUiSubstate<Failure>()
    return send()
        .onFailure { Failure(message = "Could not complete the request").enableOrReplace() }
        .getOrNull()
}
```

When you run the app, `withDevServer` starts a local HTTP server and passes a CIO client engine and the
server’s base URL to `main` for registration in Koin.

## Try it

Follow the simulated request from `http-loading` to `http-error`. The test returns HTTP 503, which
triggers `Failure`. In `http-retry`, the app clears the error and loads the tasks.

EventLoading, error, and retry · http-loadingLoading, error, and retry · http-errorLoading, error, and retry · http-retryReload from another screen · open-refreshReload from another screen · send-refreshReload from another screen · receive-refreshReload from another screen · back-to-tasksAdd, edit, and delete tasks · local-initAdd, edit, and delete tasks · draftAdd, edit, and delete tasks · addAdd, edit, and delete tasks · notice-expiresAdd, edit, and delete tasks · empty-addAdd, edit, and delete tasks · editAdd, edit, and delete tasks · replace-editAdd, edit, and delete tasks · saveAdd, edit, and delete tasks · ask-deleteAdd, edit, and delete tasks · delete

Loading, error, and retry · `http-loading`

Initialization · `TasksViewModel` · `OnInit`

`Init` → `reload`

Related event `http-error`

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

Loading, error, and retry · `http-error`

Mock HTTP · `TasksViewModel` · `HTTP 503`

Related event `http-loading`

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

Loading, error, and retry · `http-retry`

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

## Project files

Project files`12-networking/`

- app/

  - src/

    - main/

      - kotlin/

        - DevServer.ktnew
        - Main.ktchanged
        - Network.ktnew
        - TasksData.ktchanged
        - TasksRoutes.kt
        - TasksScreen.ktchanged
        - TasksViewModel.ktchanged
    - test/

      - kotlin/

        - support/

          - TaskResponses.ktnew
        - InjectionTest.ktremoved
        - SnackbarTest.ktremoved
        - TasksTest.ktchanged
  - build.gradle.ktschanged
- gradle.properties
- README.mdchanged
- settings.gradle.ktschanged

Compared with `11-injection`: 3 new, 8 changed, 2 removed.

## Checkpoint

Checkpoint

The tests use `fakeHttpClient` to check `GET /tasks` and the response mapping. They also check that
titles survive a JSON round trip and that the app recovers after a failed request.

`./gradlew -p site/tutorial/12-networking -Pkore.ios=false :app:test`

Check your understandingWhat type does TasksRemoteDS.list() return?
NetworkOutput\<List\<Task\>\>List\<TaskPayload\>HttpResponse

Networking

0 of 13 completed

[Step 13MultimoduleSeparate the app, features and networking, then call startKore().](https://docs.keltam.com/kore/tutorial/13-multimodule/)
