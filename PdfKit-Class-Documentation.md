## Overview

`PdfKit` is the core class responsible for managing the loading, rendering, and lifecycle management of PDF documents within the web-based PDF viewer. It integrates deeply with PDF.js and coordinates the viewer setup, annotation, and interactions.

---

## Methods

### `load(options: LoadOptions): Promise<WebViewer | undefined>`

Loads a PDF document into a specified container and initializes the PDF viewer.

#### Parameters:

* **`options`** (`LoadOptions`): Configuration options including:

  * `containerId`: *(required)* ID of the container element where the PDF viewer is injected.
  * `document`: URL or path to the PDF document.
  * `data`: Binary PDF data.
  * `password`: Password for protected PDFs.
  * `withCredentials`: Enables sending cookies/auth headers.
  * `httpHeaders`: Custom headers for HTTP requests.
  * `disableTextSelection`: Disable text selection.
  * `maxDefaultZoomLevel`: Maximum zoom level.
  * `toolbarItems`: Custom toolbar configuration.
  * `preventTextCopy`: Prevents copying text.
  * `renderSpecificPageOnly`: Renders only a specified page number.

#### Returns:

* `Promise<WebViewer | undefined>`: Resolves with a `WebViewer` instance or `undefined` if loading fails.

#### Usage Example:

```typescript
PdfKit.load({
  containerId: 'pdf-container',
  document: '/path/to/pdf/document.pdf',
  toolbarItems: {
    showThumbnail: true,
    showSearch: true
  }
}).then(viewer => {
  if (viewer) {
    console.log('PDF successfully loaded!');
  }
});
```

---

### `unload(containerId: string): void`

Unloads and cleans up a PDF viewer instance.

#### Parameters:

* **`containerId`** (`string`): The container ID of the viewer to be unloaded.

#### Usage Example:

```typescript
PdfKit.unload('pdf-container');
```

---

### `unloadAll(): void`

Unloads all active PDF viewer instances managed by PdfKit.

#### Usage Example:

```typescript
PdfKit.unloadAll();
```

---

## Internal Handling

### PDF Loading Workflow

* Validates and merges user-supplied `LoadOptions` with defaults.
* Manages password-protected PDFs via interactive prompts.
* Integrates with PDF.js's `getDocument` for fetching and loading PDFs.
* Initiates UI spinners during load operations to enhance user experience.

### PDF Unloading Workflow

* Destroys ongoing PDF loading tasks.
* Cleans up PDF document instances.
* Removes UI components (spinners, injected DOM elements).
* Unsubscribes from global state updates and clears memory references.

---

## Error Handling

* Gracefully handles scenarios such as worker termination.
* Provides descriptive error logging for easier debugging.

---

## Contribution Guidelines

Contributions to improve the loading/unloading mechanism, error handling, or extending functionalities are welcome:

* Ensure code adheres to TypeScript best practices.
* Add/update unit tests when making changes.
* Submit detailed Pull Requests clearly stating improvements or fixes.

---

## Dependencies

* **PDF.js:** Core rendering library
* **WebViewer:** Manages PDF viewing experience
* **PdfState:** Global state management
* **web-ui-utils:** UI utilities for loading spinners

---

## License

`PdfKit` is released under the [[Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0)](http://www.apache.org/licenses/LICENSE-2.0).