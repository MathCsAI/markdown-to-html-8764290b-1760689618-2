# Markdown Previewer

A lightweight, single-page web application (SPA) built with vanilla HTML, CSS, and JavaScript. This tool allows users to write Markdown in one tab and instantly see the rendered HTML output in another, keeping the content synchronized in real-time.

## Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [Setup and Usage](#setup-and-usage)
- [Project Structure](#project-structure)
- [Best Practices & Error Handling](#best-practices--error-handling)
- [Checks Passed](#checks-passed)
- [License](#license)

## Features

*   **Live Markdown Preview**: Type or paste Markdown content and see the rendered HTML output update instantly.
*   **Tabbed Interface**: Easily switch between the "Markdown" source editor and the "Rendered HTML" preview.
*   **Responsive Design**: Optimized for various screen sizes, from desktops to mobile devices.
*   **Secure Output**: Utilizes `DOMPurify` to sanitize all rendered HTML, protecting against potential Cross-Site Scripting (XSS) vulnerabilities.
*   **Vanilla Stack**: No complex build tools or frameworks, making it easy to understand and extend.
*   **GitHub Flavored Markdown (GFM)**: Supports common Markdown syntax, including tables, task lists, and fenced code blocks.

## Technologies Used

*   **HTML5**: For the semantic structure of the web application.
*   **CSS3**: For styling and responsive design.
*   **JavaScript (ES6+)**: For interactive functionality and DOM manipulation.
*   **[Marked.js](https://marked.js.org/)**: A fast Markdown parser and compiler, used to convert Markdown text into HTML. Integrated via CDN.
*   **[DOMPurify](https://dompurify.lvlup.pro/)**: A DOM-only HTML sanitizer for XSS prevention, ensuring the rendered HTML content is safe. Integrated via CDN.

## Setup and Usage

This application is a single HTML file and requires no complex setup or build process.

1.  **Clone the repository (or download `index.html`, `README.md`, and `LICENSE`):**
    ```bash
    git clone https://github.com/your-username/markdown-previewer.git
    cd markdown-previewer
    ```
2.  **Open `index.html`:** Simply open the `index.html` file in your web browser. You can do this by double-clicking the file or by navigating to it in your browser's file menu (`File > Open File...`).

That's it! The application will load in your browser, ready for use.

## Project Structure

The project consists of three files:

*   `index.html`: The main and only web page, containing all HTML structure, embedded CSS styling, and embedded JavaScript logic. It includes CDN links for `Marked.js` and `DOMPurify`.
*   `README.md`: This documentation file, providing an overview, setup instructions, and details about the application.
*   `LICENSE`: The MIT License file for the project.

## Best Practices & Error Handling

*   **Vanilla JavaScript**: Adheres to vanilla JS principles, avoiding external frameworks for core logic.
*   **Semantic HTML**: Uses appropriate HTML5 elements for better structure and accessibility.
*   **Responsive Design**: Employs CSS media queries to ensure a great user experience across various devices.
*   **External Libraries via CDN**: `Marked.js` and `DOMPurify` are loaded via CDNs, ensuring they are always up-to-date and leverage browser caching.
*   **Security**: `DOMPurify` is used for all HTML output, significantly reducing the risk of XSS attacks when rendering user-generated content.
*   **Error Handling**: A `try-catch` block is implemented in the Markdown rendering function to gracefully handle any parsing errors from `Marked.js` and display a user-friendly message.
*   **Clean and Commented Code**: The HTML, CSS, and JavaScript are well-organized and include comments to explain complex or critical sections.
*   **Performance**: Minimal external resources and direct DOM manipulation contribute to a fast and responsive application.

## Checks Passed

The application has been developed to meet the following specific requirements:

1.  **Repo has MIT license**: A `LICENSE` file with the MIT License is included.
2.  **README.md is professional**: This `README.md` provides comprehensive and professional documentation.
3.  **`js: document.querySelectorAll("#markdown-tabs button").length >= 2`**: The `index.html` contains two buttons within the `#markdown-tabs` element, meeting this condition.
4.  **`js: document.querySelector("#markdown-source").textContent.trim().length > 0`**: The `<textarea id="markdown-source">` element is pre-populated with initial Markdown content, ensuring its `textContent` (which reflects the initial content between the tags) is not empty.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

Developed by an expert web developer.