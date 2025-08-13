# How to Use

This page explains how to run the **URL Image Alt Text Checker** and understand its output.

---

## 1. Launch the Application
Run the program from the terminal or command prompt:
```bash
python URLChecker.py
```
The graphical user interface (GUI) will appear.

---

## 2. Enter a Webpage URL
- Type or paste the URL into the input box.  
- You do **not** need to include `https://` — the program will add it if missing.  
- Click the **Check for Alt Images** button.

**Example:**  
![Step 1](https://github.com/JoaoS-Dev/Stanford-Code_In_Place-Final-Project-2024/assets/172130901/545c7bf4-436a-4b62-b2a3-c1b3ff5ad8df)

---

## 3. View the Results
The program will:
- Scan the webpage for `<img>` tags.
- List each image with:
  - **Image source URL** (`src` attribute)
  - **Alt text** (if available, otherwise marked as missing)
- Show a **summary count** of:
  - Total images
  - Images with alt text
  - Images without alt text

**Example:**  
![Step 2](https://github.com/JoaoS-Dev/Stanford-Code_In_Place-Final-Project-2024/assets/172130901/9dc3532c-3ff9-4a89-8c17-713fcc4e0481)

---

## 4. Save a Report
- Go to the **File** menu.
- Choose **Save Report**.
- Select one of the available formats:
  - `.txt`
  - `.html`
  - `.md`
  - `.xml`

**Example:**  
![Step 3](https://github.com/JoaoS-Dev/Stanford-Code_In_Place-Final-Project-2024/assets/172130901/4cce938f-aae2-473e-bdc9-5e96ae5e14ee)

---

## 5. Example Full Interface
Here is the full view of the application’s main screen:
![Main Screen](https://github.com/JoaoS-Dev/Stanford-Code_In_Place-Final-Project-2024/assets/172130901/74823ffd-df1b-44be-afe6-605d9c1936e5)

---

## Notes
- This tool currently analyzes only `<img>` tags. Future versions will expand detection to other sources (see [Planned Features](Planned-Features)).
- Pages that load images via JavaScript after the initial HTML fetch may not display all results.
- Ensure you have an active internet connection for the program to fetch and analyze the webpage.
