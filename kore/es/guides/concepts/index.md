# Conceptos MVI

Descubre cómo cambia el estado de la pantalla cuando editas un campo de texto.

En la demo de notas, el campo «New note» muestra el texto de `NotesUiState.draft`. Cada vez que
editas el borrador, la pantalla envía `NotesUiIntent.UpdateDraft` al ViewModel, que decide
cómo actualizar el estado.

| Componente | Para qué sirve | Ejemplo |
| --- | --- | --- |
| `UiState` | Guarda los datos que muestra la pantalla. | `NotesUiState` contiene el borrador, el filtro y el estado del recurso de notas. |
| `UiIntent` | Pide al ViewModel que ejecute una acción. | `UpdateDraft` lleva el texto editado. `Add` pide que se guarde la nota. |
| `UiEffect` | Indica a la interfaz qué hacer una sola vez. | En el tutorial, `FocusDraft` pide que el cursor vuelva al campo del borrador. |
| `UiSubstate` | Conserva los datos de un elemento mientras está abierto. | `ConfirmDelete` guarda la nota que aparece en el diálogo. |

## Del campo al estado

1. La pantalla lee el borrador con `uiState()` y envía `UpdateDraft` cuando editas el campo.
2. El código que genera KSP llama a la acción que atiende `UpdateDraft`.
3. La acción copia el estado con el texto actualizado. Compose detecta el cambio y vuelve a dibujar el campo.

Los intents empiezan en orden y pueden ejecutarse a la vez, cada uno en su propia corrutina.

```kotlin
@Action(NotesUiIntent.UpdateDraft::class)
fun updateDraft(intent: NotesUiIntent.UpdateDraft) {
    setUiState { copy(draft = intent.text) }
}
```

El estado también guarda el filtro aplicado. Cada vez que lees `visibleNotes`, la app filtra las
notas con el valor de `appliedFilter`. Así evitas tener que mantener otra lista al día.

## Una entrega o un valor observable

En el tutorial, la interfaz atiende el efecto `FocusDraft` una sola vez. En la demo de notas,
la pantalla observa el subestado `ConfirmDelete` mientras el diálogo está abierto. Al pulsar «About»,
la acción abre la ruta con `Navigator`. Consulta la [guía de navegación](https://docs.keltam.com/kore/es/guides/navigation/).

Comprueba lo que aprendiste¿Dónde queda la nota que un diálogo de confirmación sigue mostrando?
En el intent que llega al ViewModelEn el substate del diálogoEn un efecto de foco

Sigue con [ViewModel y acciones](https://docs.keltam.com/kore/es/guides/viewmodel/).

Consulta la [guía de proyectos multimódulo](https://docs.keltam.com/kore/es/guides/multimodule/) para configurar la app y sus features.
