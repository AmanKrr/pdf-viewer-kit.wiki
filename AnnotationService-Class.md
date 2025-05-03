### Overview

The `AnnotationService` class manages annotations for a multi-page PDF viewer. It supports real-time creation, deletion, update, and rendering of annotations by maintaining a registry of per-page `AnnotationManager` instances. It listens to events emitted by `PdfState` and updates internal data accordingly. This class also provides utilities like extracting text from within annotations and exporting all annotations.

---

### Constructor

```ts
constructor(pdfState: PdfState, pdfViewer: WebViewer)
```

**Parameters:**

* `pdfState`: Shared state object managing current scale, page, and annotations.
* `pdfViewer`: The main viewer component that supports navigation and interaction.

---

### Public Methods

#### `registerAnnotationManager(page: number, manager: AnnotationManager): void`

Registers an `AnnotationManager` for a given page and renders any pre-existing annotations.

#### `unregisterAnnotationManager(page: number): void`

Unregisters and destroys the `AnnotationManager` for a specific page.

#### `isAnnotationManagerRegistered(page: number): AnnotationManager | undefined`

Checks if an `AnnotationManager` is already registered for a page.

#### `addAnnotation(annotationInput: Omit<ShapeConfig, 'id'>): string`

Creates a new annotation, assigns it a unique ID, and renders it.

#### `updateAnnotation(annotationId: string, updatedData: Partial<ShapeConfig>): void`

Updates an existing annotation’s data and re-renders it.

#### `deleteAnnotation(annotationId: string): void`

Deletes the specified annotation from both memory and the DOM.

#### `exportShapes(): ShapeAnno[]`

Exports all current annotations (across all pages) in a standardized format.

#### `getTextInsideRectangle(annotationId: string): Promise<string>`

Retrieves all visible text content inside a rectangle annotation.

#### `destroy(): void`

Removes event listeners and clears all managers and annotations.

---

### Internal Utilities

#### `_updateAnnotationMap(annotationData: ShapeConfig): void`

Synchronizes the internal annotation map upon external creation.

#### `_deleteAnnotation(annotationId: string): void`

Shared logic for removing annotations from both internal state and viewer.

#### `_collectAllConfigs(): Array<RectangleConfig | EllipseConfig | LineConfig>`

Collects all annotation configurations across pages.

#### `_generateUniqueId(): string`

Generates a unique string-based ID for a new annotation.

---

### DOM Helpers

* `_waitForPageContainer(page, timeout)` – Waits for page DOM to appear.
* `_waitForTextLayer(container, timeout)` – Waits for text layer inside page.
* `_waitForAnnotationEl(container, annotationId, timeout)` – Waits for specific annotation SVG.

---

### Events Handled

* `ANNOTATION_CREATED` – Adds/updates annotation data.
* `ANNOTATION_DELETED` – Deletes annotation by ID.

---

### Dependencies

* `PdfState`
* `WebViewer`
* `AnnotationManager`
* `ShapeConfig`, `ShapeAnno`, `RectangleConfig`, `EllipseConfig`, `LineConfig`
* `PDF_VIEWER_CLASSNAMES`

---

### License

Licensed under the Apache License, Version 2.0

---
