<div align="center">
  <img src="assets/logo-banner5.png" alt="PDF CONVERSE — Repair, Convert, Make it Yours" width="100%">
</div>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![PDF.js](https://img.shields.io/badge/PDF.js-FF0000?style=for-the-badge)
![PDF-lib](https://img.shields.io/badge/PDF--lib-0055D4?style=for-the-badge)

*A browser-based PDF toolkit for managing, modifying, and converting PDF documents. PDF Converse provides six document operations through a simple interface, using JavaScript and browser-based libraries to process files locally.*

## Overview

***PDF Converse*** *is a lightweight PDF utility that brings common document operations into one place. Users can merge multiple PDF files, extract selected pages, remove unwanted pages, convert PDF pages into images or PowerPoint slides, and combine images into a PDF.*

*The application uses browser APIs and JavaScript libraries to process documents without requiring a dedicated backend server.*

## Features

- **Merge PDFs** — Combine multiple PDF documents into a single file.
- **Split PDFs** — Extract a selected range of pages from a PDF.
- **Delete Pages** — Select and remove unwanted pages using the visual preview.
- **PDF to Images** — Convert PDF pages into PNG images and download them as a ZIP archive.
- **PDF to PowerPoint** — Convert PDF pages into image-based PowerPoint slides.
- **Images to PDF** — Combine multiple JPG and PNG images into a single PDF document.

## Interface

- Dark-themed interface with cyan accents.
- Drag-and-drop file selection.
- Live PDF page previews.
- Page selection for deletion.
- Dynamic controls based on the selected operation.
- Automatic file downloads after processing.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Custom styling |
| Tailwind CSS | Interface layout and styling |
| JavaScript | Application logic |
| PDF-lib | PDF creation and manipulation |
| PDF.js | PDF rendering and previews |
| JSZip | ZIP archive generation |
| PptxGenJS | PowerPoint generation |
| Canvas API | Rendering PDF pages into images |

## Project Structure

```text
PDF-Converse/
│
├── index.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    └── js/
        ├── main.js
        └── pdf-ops.js
```

## Getting Started

### Prerequisites

- A modern web browser.
- An internet connection to load the external JavaScript libraries and Tailwind CSS CDN.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/pdf-converse.git
   ```

2. Navigate to the project directory:

   ```bash
   cd pdf-converse
   ```

3. Open `index.html` in your browser.

*Alternatively, run the project using a local development server.*

## How to Use

1. Open PDF Converse in your browser.
2. Select the required operation.
3. Upload the necessary PDF or image files.
4. Configure the operation if additional controls are available.
5. Preview the document where supported.
6. Click **Execute Operation**.
7. Download the generated file.

## How It Works

*PDF Converse uses different JavaScript libraries depending on the selected operation.*

- PDF-lib handles PDF document creation, page copying, page removal and image embedding.
- PDF.js loads PDF documents and renders individual pages onto HTML canvas elements.
- JSZip packages rendered PNG pages into a downloadable ZIP archive.
- PptxGenJS generates PowerPoint presentations using rendered page images.
- The Canvas API handles image rendering during conversion.

## License

This project is open source and available under the `MIT License`
