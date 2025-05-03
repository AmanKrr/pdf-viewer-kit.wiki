## Overview

The `Toolbar` class implements the main user interface for interacting with PDF documents within the viewer. It provides built-in controls for navigation, zooming, annotations, searching, and downloading PDFs.

---

## Initialization

### Constructor

```typescript
new Toolbar(viewer: WebViewer, pdfState: PdfState, buttons?: ToolbarButtonConfig[], options?: ToolbarOptions);
```

#### Parameters:

* `viewer`: Instance of `WebViewer` for PDF interactions.
* `pdfState`: Shared state object for PDF viewer and annotations.
* `buttons`: Optional custom button configurations to override defaults.
* `options`: Configuration to toggle toolbar features on/off.

#### Default Toolbar Options:

```typescript
{
  showFirstPage: true,
  showPrevNext: true,
  showLastPage: true,
  showPageNumber: true,
  showZoom: true,
  showSearch: false,
  showThumbnail: false,
  showAnnotation: true,
  showDownload: true,
  classPrefix: 'a-toolbar'
}
```

---

## Methods

### `render(container: HTMLElement): void`

Renders the toolbar UI into the specified HTML container.

#### Usage Example:

```typescript
const toolbar = new Toolbar(viewer, pdfState);
toolbar.render(document.getElementById('toolbar-container'));
```

### `destroy(): void`

Removes the toolbar from the DOM and cleans up event listeners and resources.

---

## Toolbar Buttons

The toolbar supports various built-in buttons, each configurable and extendable:

* **Thumbnail:** Toggle thumbnail sidebar visibility
* **Navigation:** First Page, Previous Page, Next Page, Last Page
* **Zoom Controls:** Zoom In, Zoom Out
* **Search:** Toggle search bar visibility
* **Annotation:** Enable/disable annotation mode
* **Download:** Download the PDF document

### Custom Buttons

You can define custom buttons through `ToolbarButtonConfig`:

```typescript
{
  id: string,
  iconClass?: string,
  tooltip?: string,
  isSeparatorBefore?: boolean,
  breakBefore?: boolean,
  onClick?: (viewer: WebViewer) => void,
  render?: (viewer: WebViewer) => HTMLElement
}
```

#### Example:

```typescript
const customButtons: ToolbarButtonConfig[] = [
  {
    id: 'customAction',
    iconClass: 'custom-icon',
    tooltip: 'Custom Action',
    onClick: (viewer) => alert('Custom Action Triggered')
  }
];

const toolbar = new Toolbar(viewer, pdfState, customButtons);
toolbar.render(document.getElementById('toolbar-container'));
```

---

## Internal Mechanics

* Automatically synchronizes toolbar states (e.g., page numbers, active states).
* Efficient event handling to manage toolbar interactions smoothly.
* Conditional rendering based on enabled toolbar options.

---

## Styling

Toolbar elements utilize CSS class naming conventions prefixed with `.a-toolbar`. You can easily customize styles using standard CSS overrides.

Example:

```css
.a-toolbar-button {
  background-color: #f0f0f0;
  border-radius: 4px;
}
```

---

## Error Handling

* Validates toolbar button configurations.
* Provides clear console logging for troubleshooting invalid interactions or configurations.

---

## Contribution Guidelines

Contributions to enhance toolbar functionality, styling, and usability are encouraged:

* Ensure consistency with existing design and implementation.
* Provide clear and thorough documentation.
* Include relevant unit tests and examples.

---

## Dependencies

* **WebViewer:** Core viewer for PDF interactions
* **PdfState:** Global state management
* **AnnotationToolbar:** Manages annotation-specific interactions

---

## License

The `Toolbar` class is licensed under the [[Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0)](http://www.apache.org/licenses/LICENSE-2.0).