## Overview

`ZoomHandler` is a utility class that manages zoom operations (in, out, fit-to-width, fit-to-page) within a PDF viewer. It ensures that zooming maintains scroll position, updates the rendering buffer accordingly, and synchronizes with the PDF state.

---

## Constructor

### `constructor(pdfState: PdfState, pageVirtualization: PageVirtualization, options?: ZoomOptions)`

Initializes the zoom handler with default or custom zoom limits.

#### Parameters:

* **`pdfState`**: Instance of `PdfState` used to manage scale and state.
* **`pageVirtualization`**: Instance of `PageVirtualization` to control rendering.
* **`options`** (optional):

  * `minScale`: Minimum zoom limit (default `0.5`).
  * `maxScale`: Maximum zoom limit (default `4.0`).
  * `zoomStep`: Increment step for zooming (default `0.5`).

---

## Methods

### `zoomIn(): Promise<void>`

Increases the zoom level by one step up to the maximum allowed scale.

### `zoomOut(): Promise<void>`

Decreases the zoom level by one step down to the minimum allowed scale.

### `applyZoom(newScale: number): Promise<void>`

Applies a specified zoom level while preserving scroll position and rerendering pages.

#### Parameters:

* `newScale`: The target zoom level.

### `fitWidth(): Promise<void>`

Adjusts the zoom so that the widest page fits the container's width.

### `fitPage(): Promise<void>`

Resets the zoom level to `1`, representing the original scale.

### `pan(deltaX: number, deltaY: number): void`

Scrolls (pans) the view by a given pixel offset.

#### Parameters:

* `deltaX`: Horizontal scroll offset.
* `deltaY`: Vertical scroll offset.

### `destroy(): void`

Removes resize listeners and cleans up resources used by the ZoomHandler.

---

## Internal Methods

### `_snapToStep(scale: number): number`

Snaps the zoom scale to the nearest step defined by `zoomStep`.

### `_getScrollOffsetRelativeToPage(targetPage: number): number`

Calculates the scroll offset relative to the top of a specified page.

### `_adjustScrollPosition(targetPage: number, offset: number, oldScale: number, newScale: number): void`

Repositions the scroll so the same part of the page remains in view after zooming.

### `_applyCssScale(scale: number): void`

Applies the zoom level to the viewer container via a CSS variable.

---

## Usage Example

```ts
const zoomHandler = new ZoomHandler(pdfState, pageVirtualization);
zoomHandler.zoomIn();
zoomHandler.zoomOut();
zoomHandler.fitWidth();
zoomHandler.fitPage();
zoomHandler.pan(50, 0);
```

---

## Dependencies

* **PdfState**: Manages global PDF viewing state.
* **PageVirtualization**: Manages rendering and layout of visible pages.

---

## License

Licensed under the [[Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0)](http://www.apache.org/licenses/LICENSE-2.0)