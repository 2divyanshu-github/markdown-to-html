# Markdown Viewer

This is a simple, single-file web application designed to render Markdown content from an `input.md` file into a styled HTML page.

## Features

*   **Markdown to HTML Conversion**: Automatically fetches `input.md` and converts its content to HTML using the `marked.js` library.
*   **Responsive Design**: Built with Tailwind CSS for a modern, mobile-first, and responsive user interface.
*   **Single-File Application**: All necessary HTML, CSS (via CDN), and JavaScript (via CDN) are contained within `index.html`, making it easy to deploy and share.
*   **Dynamic Styling**: Applies Tailwind CSS classes to common Markdown elements (headings, paragraphs, lists, code blocks, tables, images, etc.) for a clean and readable presentation.

## Setup and Usage

To use this application, simply follow these steps:

1.  **Save `index.html`**: Save the provided `index.html` file to your local machine.
2.  **Place `input.md`**: Ensure that your Markdown file, named `input.md`, is placed in the **same directory** as `index.html`.
3.  **Open in Browser**: Open `index.html` in any modern web browser. The content of `input.md` will be automatically fetched, converted, and displayed.

No build steps or server-side configurations are required for local viewing.

## Technologies Used

*   **HTML5**: For the core structure of the web page.
*   **Tailwind CSS (CDN)**: For utility-first styling and responsive design.
*   **Marked.js (CDN)**: A full-featured Markdown parser and compiler, written in JavaScript.

## License

This project is licensed under the MIT License. See the `LICENSE` file for full details.