# Conceptos MVI

Sigue el recorrido de un gesto desde Compose hasta el estado del ViewModel.

En la demo de notas, lo que escribes en el campo «Nueva nota» se guarda en `NotesUiState.draft`. La pantalla lee ese
valor y cada cambio del campo envía un `NotesUiIntent.UpdateDraft`. El ViewModel decide cómo incorporar el cambio al
estado.

| Pieza | Qué representa | Ejemplo |
| --- | --- | --- |
| `UiState` | Lo que la pantalla dibuja ahora | `NotesUiState` guarda el borrador, el filtro y el recurso de notas. |
| `UiIntent` | Una petición al ViewModel | `UpdateDraft` lleva el texto nuevo y `Add` pide guardar. |
| `UiEffect` | Una instrucción de una sola entrega | `FocusDraft` pide el foco del borrador en la app del tutorial. |
| `UiSubstate` | El valor de un elemento que puede abrirse y cerrarse | `ConfirmDelete` guarda la nota que el diálogo muestra. |

## Del campo al estado

1. Compose lee el borrador con `uiState()` y envía `UpdateDraft` al editar el campo.
2. El despacho generado por KSP llama a la acción que declara ese intent.
3. La acción copia el estado con el nuevo borrador. Compose observa el cambio y vuelve a dibujar el campo.

Los intents empiezan en orden y pueden ejecutarse a la vez, cada uno en su propia corrutina.

```kotlin
@Action(NotesUiIntent.UpdateDraft::class)
fun updateDraft(intent: NotesUiIntent.UpdateDraft) {
    setUiState { copy(draft = intent.text) }
}
```

El filtro aplicado también vive en el estado. En cambio, `visibleNotes` se calcula al leerlo a partir de las notas y
el filtro aplicado. Así, la lista visible siempre corresponde a esos dos valores.

## Una entrega o un valor observable

Un efecto de foco se entrega una vez a la UI. Para confirmar el borrado, la pantalla observa
el substate `ConfirmDelete` mientras está abierto. Cuando el usuario pulsa «Acerca de», la acción
abre la ruta con `Navigator`, como se muestra en la [guía de navegación](https://gucodero.github.io/kore/guias/navegacion/).

Comprueba lo que aprendiste¿Dónde queda la nota que un diálogo de confirmación sigue mostrando?
En el intent que llega al ViewModelEn el substate del diálogoEn un efecto de foco

Sigue con [ViewModel y acciones](https://gucodero.github.io/kore/guias/viewmodel/).

Consulta la [guía de proyectos multimódulo](https://gucodero.github.io/kore/guias/multimodulo/) para configurar la app y sus features.
