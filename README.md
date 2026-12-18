# Web Development Winter Internship — Portfolio Project

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20Ready-10B981?style=for-the-badge)

A responsive, multi-section personal portfolio built across **Week 1 (Semantic HTML5)** and **Week 2 (Responsive CSS3)** for the Web Development Winter Internship.

---

## Live Previews

### Week 2 — Desktop View (`1280px`)
![Desktop Portfolio Screenshot](./week2_images/desktop_screenshot.png)

### Week 2 — Mobile Views (`375px` & `412px`)
| iPhone SE / 13 mini (`375px`) | Pixel 7 / Galaxy (`412px`) |
| :---: | :---: |
| ![Mobile 375px](./week2_images/mobile_375_screenshot.png) | ![Mobile 412px](./week2_images/mobile_412_screenshot.png) |

---

## Weekly Progress

### Week 1: Build the Page Structure
- Set up **Visual Studio Code** and reviewed the [MDN HTML Basics Guide](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics).
- Built `index.html` using **10+ semantic HTML5 tags** (`header`, `nav`, `main`, `section`, `article`, `ul`, `li`, `img`, `form`, `label`, `input`, `textarea`, `button`, `footer`).
- Added descriptive `alt` text to every image and explicit `<label>` associations for all form inputs.
- Screenshot saved in `week1_images/browser_screenshot.png` and submitted in `Week1_HTML_Portfolio_Submission.docx` / `.pdf`.

### Week 2: Style It with CSS
- Created `style.css` and linked **Poppins** and **Inter** from Google Fonts.
- Added a cohesive blue and slate colour palette with CSS custom properties (`:root`), card shadows, pill skill badges, and smooth `:hover` transitions on links, project cards, and buttons.
- Used **CSS Grid** (`repeat(3, 1fr)`) to place the 3 project cards side by side on desktop and a `@media (max-width: 768px)` media query to stack them vertically on phones.
- Checked mobile layout at `375px` and `412px` widths with zero horizontal overflow.
- Screenshots saved in `week2_images/` and submitted in `Week2_CSS_Responsive_Submission.docx` / `.pdf`.

---

## Repository Structure

```text
.
├── index.html                              # Multi-section semantic HTML5 portfolio
├── style.css                               # External responsive CSS3 stylesheet
├── Week1_HTML_Portfolio_Submission.docx    # Week 1 Word report
├── Week1_HTML_Portfolio_Submission.pdf     # Week 1 PDF report (3 pages)
├── Week2_CSS_Responsive_Submission.docx    # Week 2 Word report
├── Week2_CSS_Responsive_Submission.pdf     # Week 2 PDF report (3 pages)
├── README.md                               # Project documentation
├── week1_images/
│   └── browser_screenshot.png              # Week 1 browser render
├── week2_images/
│   ├── desktop_screenshot.png              # Week 2 desktop render (1280px)
│   ├── mobile_375_screenshot.png           # Week 2 mobile render (375px)
│   └── mobile_412_screenshot.png           # Week 2 mobile render (412px)
└── images/
    ├── profile.png                         # Profile avatar
    ├── project-1.png                       # Personal Portfolio card image
    ├── project-2.png                       # Weather Dashboard card image
    └── project-3.png                       # Task Tracker App card image
```

---

## Running Locally

1. **Open directly:** Double-click `index.html` in your file explorer to open it in any browser.
2. **Local server:**
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.
3. **VS Code Live Server:** Right-click `index.html` in VS Code and choose **Open with Live Server**.
