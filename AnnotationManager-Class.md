### Overview

`AnnotationManager` is responsible for managing annotations within the PDF viewer. It handles interactive drawing, storage, selection, and deletion of annotations using PDFState and a central container. It also integrates with a `SelectionManager` to handle user interactions more cleanly.

---

### Constructor

```ts
new AnnotationManager(annotationDrawerContainer: HTMLElement, pdfState: PdfState, selectionManager: SelectionManager)
```

**Parameters:**

* `annotationDrawerContainer`: The container where annotations are drawn.
* `pdfState`: Instance of `PdfState` used for state updates and event binding.
* `selectionManager`: Handles which annotation is currently selected.

---

### Properties

#### `getAnnotations: IAnnotation[]`

Returns all annotations managed by this instance.

#### `getActiveAnnotation: IAnnotation | null`

Returns the annotation currently being drawn.

#### `getSelectedAnnotation: IAnnotation | null`

Returns the annotation currently selected.

#### `drawConfig: DrawConfig`

A settable object that determines the default styling and type of annotations to draw.

---

### Public Methods

#### `setPointerEvent(pointerEvent: 'all' | 'none')`

Toggles pointer event handling on the annotation container.

#### `createShape(type: ShapeType, config?: Partial<DrawConfig> & { id?: string })`

Starts creation of a new shape. Deselects existing shapes and enters drawing mode.

#### `addAnnotation(shapeConfig: ShapeConfig, scrollIntoView = false, revokeSelection = false)`

Adds a new annotation programmatically and optionally scrolls to it.

#### `updateAnnotation(annotation: ShapeConfig)`

A placeholder for updating an annotation. Currently logs a message.

#### `deleteAnnotation(annotationId: string)`

Deletes an annotation with the given ID.

#### `selectAnnotation(annotation: IAnnotation)`

Marks an annotation as selected and updates the `SelectionManager`.

#### `deselectAll()`

Unselects all annotations.

#### `destroy()`

Removes all event listeners, state subscriptions, and nullifies references.

---

### Lifecycle Handlers

#### `_initAnnotation()`

Listens for a mouse-down to start drawing.

#### `_initAnnotationCleanup()`

Removes the mouse-down listener set by `_initAnnotation()`.

---

### Internal Methods

#### `_drawShape(shapeConfig: ShapeConfig, revokeSelection: boolean)`

Used to re-render a previously saved shape.

#### `_onMouseDown(event: MouseEvent)`

Begins drawing a shape.

#### `_onMouseMove(event: MouseEvent)`

Updates the dimensions of a shape while dragging.

#### `_onMouseUp()`

Finalizes the drawing and removes listeners.

#### `_onAnnotationSelection(annotationData: Partial<ShapeConfig>)`

Triggered by external events to select an annotation in the UI.

---

### Integration Notes

* Uses `AnnotationFactory` to instantiate specific shapes.
* Relies on `PdfState` events like `ANNOTATION_SELECTED` to stay in sync with external commands.
* Selection changes are reported to `SelectionManager`, allowing global coordination of UI state.

---

### License

Licensed under the Apache License, Version 2.0.
See [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)
