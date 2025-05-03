## Overview

The `WebViewer` class manages PDF viewing functionalities, including page navigation, zooming, search capabilities, and interactions with toolbar components within a PDF.js-based environment.

---

## Initialization

The `WebViewer` instance initializes a PDF viewer, sets up user interactions, and manages internal states.

### Constructor

```typescript
new WebViewer(pdfInstance: PDFDocumentProxy, viewerOptions: ViewerLoadOptions, parentContainer: HTMLElement, pageParentContainer: HTMLElement);
```

#### Parameters:

* `pdfInstance`: PDF.js document proxy.
* `viewerOptions`: Configuration for viewer setup (e.g., toolbar customizations, enabling/disabling features).
* `parentContainer`: Container element for overall viewer UI.
* `pageParentContainer`: Element specifically containing rendered PDF pages.

---

## Public Methods

### Page Navigation

* `nextPage()`: Advances to the next page.
* `previousPage()`: Returns to the previous page.
* `firstPage()`: Jumps directly to the first page.
* `lastPage()`: Jumps directly to the last page.
* `goToPage(pageNumber: number)`: Navigates to a specific page.

### Zoom Control

* `zoomIn()`: Incrementally zooms in (default increment: 0.5, max zoom level: 4.0).
* `zoomOut()`: Incrementally zooms out (default decrement: 0.5, min zoom level: 0.5).

### Sidebar and Toolbar

* `toogleThumbnailViewer()`: Toggles the visibility of the thumbnail sidebar.
* `toolbarButtonClick(buttonName: string, event: MouseEvent | Event)`: Handles toolbar button interactions.

### Search

* `search()`: Toggles the visibility of the search bar.

### Download PDF

* `downloadPdf()`: Initiates download of the PDF with annotations.

### Lifecycle

* `destroy()`: Cleans up the viewer, removes event listeners, DOM elements, and internal states.

---

## Properties

* `visiblePageNumbers`: Returns numbers of currently visible pages.
* `currentPageNumber`: Current active page number.
* `totalPages`: Total number of pages in the loaded PDF.
* `annotation`: Accesses the annotation service instance.

---

## Internal Handling

* Manages intersection observers to efficiently handle visibility updates for pages.
* Synchronizes thumbnail sidebar with main page scroll position.
* Dynamically updates toolbar input fields based on viewer interactions.

---

## Usage Example

```typescript
const viewer = new WebViewer(pdfDocument, {
  containerId: 'viewer-container',
  toolbarOptions: {
    zoomIn: true,
    zoomOut: true
  }
}, parentElement, pageContainer);

// Navigate to page 10
viewer.goToPage(10);

// Zoom into the PDF
viewer.zoomIn();

// Clean up viewer when done
viewer.destroy();
```

---

## Error Handling

* Validates page numbers and total pages, providing descriptive error logging for invalid interactions.
* Ensures graceful handling of navigation and zooming bounds.

---

## Contribution Guidelines

Contributions to enhance navigation, zooming, UI interactions, or performance optimizations are highly encouraged:

* Adhere to existing coding and documentation standards.
* Include comprehensive test cases.
* Clearly document your changes in pull requests.

---

## Dependencies

* **PDF.js**: Core PDF rendering engine
* **PdfState**: Centralized state management
* **PageVirtualization**: Efficient handling of page rendering and visibility
* **ZoomHandler**: Zoom functionality
* **AnnotationService**: Annotation interactions
* **Toolbar**: Interactive UI component

---

## License

`WebViewer` is distributed under the [[Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0)](http://www.apache.org/licenses/LICENSE-2.0).