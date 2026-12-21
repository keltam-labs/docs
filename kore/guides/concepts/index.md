# MVI concepts

See how editing a text field updates the screen’s state.

In the notes demo, the “New note” field displays `NotesUiState.draft`. Each time you edit the
text, the screen sends `NotesUiIntent.UpdateDraft` to the view model, which decides how to
update the state.

| Component | Purpose | Example |
| --- | --- | --- |
| `UiState` | Holds the data the screen displays. | `NotesUiState` holds the draft, filter and notes resource. |
| `UiIntent` | Requests an action. | `UpdateDraft` carries the edited text. `Add` asks the view model to save it. |
| `UiEffect` | Tells the UI to do something once. | In the tutorial, `FocusDraft` asks the UI to focus the draft field. |
| `UiSubstate` | Holds data while a UI element is open. | `ConfirmDelete` holds the note shown in the dialog. |

## From field to state

1. The screen reads the draft with `uiState()` and sends `UpdateDraft` when you edit the field.
2. The dispatcher that KSP generates calls the action for `UpdateDraft`.
3. The action copies the state with the updated draft. Compose observes the change and redraws the field.

Intents start in order and can run concurrently, each in its own coroutine.

```kotlin
@Action(NotesUiIntent.UpdateDraft::class)
fun updateDraft(intent: NotesUiIntent.UpdateDraft) {
    setUiState { copy(draft = intent.text) }
}
```

The state also holds the applied filter. Each time you read `visibleNotes`, it filters the current
notes using `appliedFilter`, so there’s no separate list to keep in sync.

## One-off delivery or an observable value

In the tutorial, the UI handles `FocusDraft` once. In the notes demo, the screen observes
`ConfirmDelete` for as long as the dialog is open. When you click “About”, the action uses
`Navigator` to open the route. See the [navigation guide](https://docs.keltam.com/kore/guides/navigation/).

Check your understandingWhere does the note stay while a confirmation dialog displays it?
In the intent that reaches the ViewModelIn the dialog’s substateIn a focus effect

Continue with [ViewModel and actions](https://docs.keltam.com/kore/guides/viewmodel/).

See the [multi-module project guide](https://docs.keltam.com/kore/guides/multimodule/) to configure the app and its features.
