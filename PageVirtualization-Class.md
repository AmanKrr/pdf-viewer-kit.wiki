## Overview

`PageVirtualization` is a class responsible for virtualizing the rendering of PDF pages in a document viewer. It optimizes performance by only rendering pages visible in the viewport, along with a configurable buffer of surrounding pages. It also supports dynamic loading, zoom scaling, annotation layers, and high-resolution image rendering.

---

## Constructor

### `constructor(options, parentContainer, container, totalPages, pdfViewer, selectionManager, searchHighlighter, pageBuffer = 3)`

Initializes the virtualizer with viewer options and environment.

#### Parameters:

* `options`: `ViewerLoadOptions` – Configuration options.
* `parentContainer`: `HTMLElement` – The parent container of the viewer.
* `container`: `HTMLElement` – The scrollable container of page elements.
* `totalPages`: `number` – Total pages in the document.
* `pdfViewer`: `WebViewer` – Reference to main viewer class.
* `selectionManager`: `SelectionManager` – Manages text selections.
* `searchHighlighter`: `SearchHighlighter` – Manages search highlight state.
* `pageBuffer`: `number` – Number of buffer pages before/after visible page (default: 3).

---

## Properties

* `visiblePages: ReadonlySet<number>` – Set of rendered pages.
* `isThereSpecificPageToRender: number | undefined` – If rendering a single specific page.
* `cachedPagePosition: Map<number, number>` – Stores scrollTop position of each page.
* `pageObserver: IntersectionObserver` – Used for tracking page visibility.

---

## Core Methods

### `calculatePagePositioning(): Promise<Map<number, number>>`

Calculates position of each page and sets the scroll container height.

### `generateThumbnail(): Promise<void>`

Generates thumbnails for all pages and inserts into the thumbnail container.

### `redrawVisiblePages(targetPage: number): Promise<void>`

Redraws all visible pages when scale changes.

### `updatePageBuffers(pageNumber?: number): Promise<void>`

Adjusts layout/styling of pages and annotations on zoom.

### `appendHighResImageToPageContainer(pageNumber: number): Promise<void>`

Renders a high-resolution image of a page and appends it into its DOM container.

### `destroy(): void`

Cleans up event listeners and memory.

---

## Internal Methods

### `_attachScrollListener()`

Attaches scroll event listener and registers scale change hooks.

### `_renderInitialPages(): Promise<void>`

Renders either a specific page or enough pages to fill the initial viewport.

### `_calculatePagesToFillViewport(): Promise<number>`

Calculates how many pages are needed to fill the current viewport.

### `_updateVisiblePages(isScrollingDown: boolean, targetPage: number)`

Adds/removes pages from DOM based on current scroll position.

### `_renderPage(pageNumber: number): Promise<void>`

Handles actual PDF.js rendering to canvas, text layers, annotations, and high-res image embedding.

### `_cleanupOutOfBufferPages(visiblePages: number[])`

Removes pages outside buffer from DOM and de-registers their managers.

### `_removePage(pageNumber: number): void`

Removes a single page from DOM.

### `_calculatePageFromScroll(scrollTop: number): number`

Uses binary search to find which page corresponds to the given scrollTop.

---

## Use Cases

* Smooth infinite scrolling of large PDFs.
* On-demand rendering for performance.
* Accurate zoom-level redrawing.
* Rendering only selected or user-focused pages.
* Optimized memory and DOM usage.

---

## Dependencies

* `pdfjs-dist`
* `lodash` (debounce, throttle)
* `PdfState`, `WebViewer`, `SearchHighlighter`, `SelectionManager`

---

## License

`PageVirtualization` is licensed under the [[Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0)](http://www.apache.org/licenses/LICENSE-2.0).

---

## Author

**Aman Kumar**
2025