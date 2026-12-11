# Week 1: Semantic HTML5 Portfolio Page

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Accessibility](https://img.shields.io/badge/A11y-Semantic%20HTML-10B981?style=for-the-badge)

A clean, accessible, multi-section personal portfolio built with **semantic HTML5** as part of **Week 1: Build the Page Structure** for the Web Development Winter Internship.

---

## Live Preview (Browser Screenshot)

![Portfolio Browser Screenshot](./browser_screenshot.png)

---

## Project Objectives

1. **Environment & Learning:** Set up **Visual Studio Code** and review the [MDN HTML Basics Guide](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics).
2. **Multi-Section Structure (`index.html`):** Build a complete portfolio page containing a header, navigation menu, About section, Skills list, Projects section with 3 cards, Contact form, and footer.
3. **Semantic & Accessible Markup:** Use **10+ distinct HTML tags** (`header`, `nav`, `main`, `section`, `article`, `img`, `ul`, `li`, `form`, `label`, `input`, `textarea`, `button`, `footer`, etc.) with descriptive `alt` text on every image.
4. **Documentation & Submission:** Package the explanation, full HTML source code, and browser screenshot into a 2–3 page Word/PDF report.

---

## Semantic HTML5 Architecture

| Tag | Role in `index.html` |
| :--- | :--- |
| `<header>` | Top banner containing the portfolio title, role subtitle, and primary navigation |
| `<nav>` | Accessible navigation menu (`aria-label="Primary Navigation"`) with section anchor links |
| `<main>` | Wraps the primary content of the portfolio |
| `<section>` | Separates logical content blocks (`#about`, `#skills`, `#projects`, `#contact`) |
| `<article>` | Represents each of the 3 standalone project cards inside the Projects grid |
| `<ul>` / `<li>` | Structures navigation links and the Skills list |
| `<img>` | Displays the profile avatar and 3 project thumbnails, each with descriptive `alt` text |
| `<form>` | Contact form with `<label>`, `<input type="text">`, `<input type="email">`, `<textarea>`, and `<button>` |
| `<footer>` | Closing copyright and semantic HTML5 attribution |

---

## Repository Structure

```text
.
├── index.html                              # Main multi-section HTML5 portfolio page
├── browser_screenshot.png                  # Full-page browser render of index.html
├── Week1_HTML_Portfolio_Submission.docx    # Week 1 Word report (code + screenshot)
├── Week1_HTML_Portfolio_Submission.pdf     # Week 1 PDF report (3 pages)
├── README.md                               # Project documentation
└── images/
    ├── profile.png                         # Profile avatar for About section
    ├── project-1.png                       # Personal Portfolio card thumbnail
    ├── project-2.png                       # Weather Dashboard card thumbnail
    └── project-3.png                       # Task Tracker App card thumbnail
```

---

## Core HTML Concepts Covered

- **HTML Tags:** Building blocks enclosed in angle brackets (such as `<p>` or `<h1>`) that define page elements and structure content for the browser.
- **Attributes:** Name-value pairs inside opening tags that configure elements (e.g., `href`, `src`, `alt`, `type`, `required`, `aria-label`).
- **Semantic Elements:** Meaningful tags like `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` that communicate structure to browsers, search engines, and assistive technologies.

---

## Running Locally

### Option 1: Open Directly
Double-click `index.html` or open it in any modern browser (Chrome, Edge, Firefox).

### Option 2: Local HTTP Server
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000` in your browser.

### Option 3: VS Code Live Server
Open the project folder in **VS Code**, right-click `index.html`, and select **Open with Live Server**.

---

## Accessibility Checklist

- [x] Every `<img>` includes a meaningful `alt` description (`4/4` images).
- [x] Primary `<nav>` includes `aria-label="Primary Navigation"`.
- [x] Every form input (`name`, `email`, `message`) is explicitly paired with a `<label for="...">`.
- [x] Proper heading hierarchy (`<h1>` → `<h2>` → `<h3>`).
