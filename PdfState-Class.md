## Overview

`PdfState` is a singleton-based class that maintains the state for each PDF viewer container. It extends `EventEmitter` to provide reactive capabilities such as emitting events when key properties like the current page or loading state change. Each viewer container has an independent `PdfState` instance managed through the `getInstance` method.

---

## Features

- Tracks current zoom scale, page number, and loading status
- Stores reference to the loaded PDF.js document instance
- Manages annotation state (enabled/disabled)
- Handles UI loader elements
- Implements singleton pattern to ensure one instance per container

---

## Static Methods

### `getInstance(id: string): PdfState`

Retrieves or creates a `PdfState` instance for the specified container ID.

- **Parameters**:  
  `id` (`string`) – Unique container identifier  
- **Returns**: `PdfState` instance

### `removeInstance(id: string): void`

Removes a specific `PdfState` instance.

- **Parameters**:  
  `id` (`string`) – The ID to remove

### `listInstances(): string[]`

Returns a list of all registered container IDs.

- **Returns**: `string[]`

---

## Instance Properties

### `scale: number`

Zoom level (default = `1.0`).  
**Setter**: Updates scale and emits a `scaleChange` event.

### `pdfInstance: PDFDocumentProxy`

Reference to the loaded PDF.js document.  
**Setter**: Sets instance and can emit `pdfInstanceChange`.

### `isLoading: boolean`

Status of PDF document load.  
**Setter**: Emits a `loadingChange` event.

### `currentPage: number`

Current active page.  
**Setter**: Emits `pageChange`.

### `isAnnotationEnabled: boolean`

Indicates if annotation mode is active.

### `isAnnotationConfigurationPropertiesEnabled: boolean`

Tracks whether annotation property options are visible/enabled.

### `containerId: string`

Unique container ID associated with the viewer.

### `uiLoading: HTMLElement`

The UI loading element for spinner/loader.

---

## Methods

### `destroy(): void`

Removes the instance of `PdfState` for the current `containerId`.

---

## Example

```ts
const state = PdfState.getInstance("pdf-container");
state.currentPage = 3;
console.log(state.scale); // 1.0
state.scale = 2.0;
```

---

## License

Licensed under the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0).
