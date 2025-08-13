# Planned Features

This page lists improvements and new features that are planned for future versions of the **URL Image Alt Text Checker**.

---

## 1. Extended Image Detection
- Support for `srcset` attributes.
- Parsing of `<picture>` / `<source>` elements.
- Detection of `data-*` attributes such as:
  - `data-src`
  - `data-lazy-src`
- Scanning of inline CSS styles with `background-image`.

---

## 2. WCAG-based Heuristics
- Flag alt text that is **too long** (over 150 characters).
- Detect alt text that is **identical or similar to the file name**.
- Identify **repeated alt text** across multiple images.
- Highlight images inside links with **non-descriptive alt text**.

---

## 3. Export Options
- Add **CSV** and **JSON** report export.
- Improve **HTML** and **Markdown** export templates for better readability.

---

## 4. Performance and Robustness
- Implement **custom User-Agent**.
- Add **network timeouts and retries**.
- Use **threading** to make the UI fully responsive during scans.

---

## 5. User Interface Enhancements
- Resizable and responsive window layout.
- Integrated image preview panel.
- Ability to copy alt text directly from the results list.
