# About the Project

## Origin and Motivation
The **URL Image Alt Text Checker** was developed as my final project for the [Stanford University Code in Place](https://codeinplace.stanford.edu) 2024 program, taught by Professor Mehran Sahami and Professor Chris Piech.  

The idea was born after participating in a webinar titled **"Panel: Accessibility in Tech & Education"**, hosted by Code in Place. The event explored the importance of digital accessibility and inspired me to create a tool that raises awareness and helps improve accessibility practices on the web.

<p align="center">
<img width="600" alt="Accessibility in Tech & Education banner with book, stationery, and decorative leaves." src="https://github.com/user-attachments/assets/8ab9591c-41fc-417c-a794-eb5533d21c82" />
</p>
<p align="center"><em>
Illustrated banner with the text “Accessibility in Tech & Education – Code in Place 2024” written on a ribbon in front of a pink book decorated with drawings of the sun, clouds, and planets. Surrounding the book are doodles of a pencil, ruler, paper plane, and decorative leaves in orange and yellow tones.</em></p>

---

## Purpose
The main goal of this application is to help developers and website owners:
- Identify images that are missing descriptive **alt text**.
- Promote compliance with **web accessibility standards**.
- Improve the experience for **visually impaired users** who rely on screen readers.
- Encourage the adoption of **best practice guidelines** recommended by the [W3C Web Accessibility Initiative](https://www.w3.org/WAI/).

By providing an easy way to check a webpage for missing or incomplete alt text, the tool contributes to creating a more inclusive internet.

---

## Why Alt Text Matters
Alternative text (*alt text*) is more than just a technical requirement:
- For **screen reader users**, it is the voice that describes the content and meaning of an image.
- For **search engines**, it is a way to understand image content for indexing and ranking.
- For **all users**, it serves as a fallback when an image fails to load.

Effective alt text should be concise, accurate, and convey the purpose of the image without unnecessary detail.

---

## Project Scope
In its **current version**, the URL Image Alt Text Checker:
- Scans a webpage for `<img>` tags.
- Identifies whether each image has an alt attribute.
- Counts images with and without alt text.
- Displays results in a graphical user interface (GUI).
- Allows saving reports in multiple formats (TXT, HTML, Markdown, XML).

Planned features and improvements are documented in the [Planned Features](Planned-Features) page.

---

## Development Environment
- **Language:** Python 3.10.2  
- **IDE:** Visual Studio Code (chosen for library support and GitHub integration)  
- **Libraries:**  
  - `requests` – Fetches HTML content from URLs  
  - `BeautifulSoup` – Parses and navigates HTML  
  - `tkinter` – Builds the GUI  
  - `webbrowser` – Opens URLs in the default browser  

---

## Acknowledgments
- **Stanford Code in Place** for the opportunity to learn and create.
- The **Accessibility in Tech & Education** panel for inspiring the project.
- Open-source libraries and the developer community for their invaluable tools and resources.
