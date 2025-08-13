# URL Image Alt Text Checker

Welcome to the **URL Image Alt Text Checker** wiki!  
This project was developed as part of the [Stanford University Code in Place](https://codeinplace.stanford.edu) program, run by Prof. Mehran Sahami and Prof. Chris Piech.

The application helps analyze a webpage to check whether images have **descriptive alternative text (alt text)**, promoting accessibility for visually impaired users and encouraging compliance with [W3C Web Accessibility Initiative](https://www.w3.org/WAI/) guidelines.

---

## Quick Links
- [About the Project](About-the-Project)
- [How to Use](How-to-Use)
- [Planned Features](Planned-Features)
- [Accessibility and WCAG](Accessibility-and-WCAG)
- [Project Credits & Acknowledgments](Project-Credits-&-Acknowledgments)

---

## What is Alt Text?
Alternative text (*alt text*) is a description of an image that conveys its meaning and context on a webpage. It is essential for:
- **Accessibility** – enabling screen reader users to understand image content.
- **SEO** – helping search engines index image content.
- **Fallback** – displaying descriptive text if the image fails to load.

Good alt text is concise, accurate, and conveys the purpose of the image without unnecessary details.

---

## Current Features
- **Detects `<img>` tags** and checks if they have an `alt` attribute.
- **Counts images** with and without alt text.
- **Displays results** in a simple GUI with totals and details.
- **Allows saving reports** in multiple formats (TXT, HTML, MD, XML).

---

## Planned Features
- Detect images from:
  - `srcset` and `<picture>/<source>` tags
  - `data-*` attributes (e.g., `data-src`, `data-lazy-src`)
  - Inline CSS `background-image`  
- Apply **WCAG-based heuristics**:
  - Alt text too long (>150 characters)
  - Alt text identical or similar to file name
  - Repeated alt text across multiple images
  - Image in a link without descriptive alt text  
- Add **CSV and JSON export**.
- Improve **network robustness** with custom `User-Agent`, timeouts, and retries.
- Make the **UI fully responsive** using threading.

---

## How to Get Started
1. **Clone or download the project** from [GitHub](https://github.com/JoaoS-Dev/Stanford-Code_In_Place-Final-Project-2024).
2. Install dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```
3. Run the program:
   ```bash
   python URLChecker.py
   ```
4. Enter a webpage URL and click **Check for Alt Images**.
5. Review results in the GUI or save a report via the File menu.
