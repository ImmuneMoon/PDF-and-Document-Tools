# 📄 PDF and Document Tools: OCR, Markdown to PDF and Word to PDF

![Python 3](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Tools: PyMuPDF, RapidOCR, pypdf](https://img.shields.io/badge/Tools-PyMuPDF%20%7C%20RapidOCR%20%7C%20pypdf-5c2d91)
![Headless Chrome](https://img.shields.io/badge/Headless-Chrome-4285F4?logo=googlechrome&logoColor=white)
![LibreOffice](https://img.shields.io/badge/LibreOffice-headless-18A303?logo=libreoffice&logoColor=white)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/PDF-and-Document-Tools?label=updated)](https://github.com/ImmuneMoon/PDF-and-Document-Tools/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](PDF-and-Document-Tools.pdf)**

## 📖 Overview
**PDF and Document Tools** shows how to do the everyday document jobs from the command line or a short script, with free tools. It covers:
- reading the text and page count of a PDF with pypdf and pdftotext;
- making scanned PDFs searchable, with PyMuPDF and RapidOCR, and the alternatives Tesseract and OCRmyPDF;
- turning Markdown into a clean PDF with headless Chrome, then adding page numbers;
- what changes when a web app has to make thousands of PDFs at once;
- turning Word files into PDFs with LibreOffice, without opening it;
- creating and editing Word documents in code, from Python or Node.js;
- a table for picking the right tool for each job.

A Sources section links to each tool's official documentation.

## ⚠️ Important Notes
* **OCR text from books you bought is for your own private reference.** Don't publish it, share it or commit it to a public repository.
* **OCR is never perfect.** Expect wrong letters, missing spaces and the odd line out of order. Check anything you quote against the original page.
* **A failed print can leave you with no PDF at all.** Always print to a temporary file first, check it exists, then copy it over the old one (Section 4.6).
* **Close LibreOffice before converting files from the command line,** or the conversion can quietly do nothing (Section 5.4).
* **Install Python packages into a virtual environment,** so each tool keeps its own versions and you always know which Python runs it.

## 🚀 How to Use
Download the PDF above, or read on below. Start with **Section 1** to find the tool for your job, then jump to its section. Each section stands on its own.

This guide works alongside these others:
* [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments) - Installing Python and Node.js, and keeping each tool in its own virtual environment.
* [Safer Package Installs for npm and pip](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) - Checking packages before you install them.
* [Publishing to GitHub with gh](https://github.com/ImmuneMoon/Publishing-to-GitHub-with-gh) - Putting your documents and their PDFs on GitHub.
* [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) - Everyday PowerShell, Bash and Command Prompt commands.
* [Transcribing Videos with yt-dlp and faster-whisper](https://github.com/ImmuneMoon/Transcribing-Videos-with-yt-dlp-and-faster-whisper) - The same idea for audio and video: turning them into text locally, with nothing uploaded.
* [Web Developer Careers, Portfolio and Freelancing](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing#45-signing-documents) - Making a clean digital signature for offer letters and contracts.

---

<!-- guide:start -->

Throughout, replace:

| Placeholder | With |
|---|---|
| `<your-folder>` | the folder your files are in |
| `C:\Tools\<tool-name>` | a folder you keep a tool in, such as `C:\Tools\pdf-ocr` |
| `input.pdf`, `report.docx` | your own file names |

## Contents

1. [Which Tool for Which Job](#1-which-tool-for-which-job)
2. [Reading Text from a PDF](#2-reading-text-from-a-pdf)
3. [Making Scanned PDFs Searchable (OCR)](#3-making-scanned-pdfs-searchable-ocr)
4. [Markdown to PDF with Headless Chrome](#4-markdown-to-pdf-with-headless-chrome)
5. [Word to PDF with LibreOffice](#5-word-to-pdf-with-libreoffice)
6. [Creating and Editing Word Documents in Code](#6-creating-and-editing-word-documents-in-code)
7. [Troubleshooting](#7-troubleshooting)
8. [Sources](#8-sources)

---

## Before You Start

You'll need:

- **Python 3.10 or newer** for the Python examples (pypdf needs 3.10+). On Windows, the `py` launcher runs it.
- **A virtual environment for each tool.** It keeps a tool's packages separate from everything else. [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments#5-create-a-virtual-environment) explains how, and why it matters, and its [Section 10](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments#10-a-layout-for-personal-tools) shows a folder layout for tools like these.
- **Node.js** only for the Node example in Section 6.
- **Google Chrome** (or Microsoft Edge) for Section 4, and **LibreOffice** for Section 5.
  LibreOffice is free: open your web browser, click in the address bar at the top, type `libreoffice.org`, and press **Enter**, then use its download link and run the installer with its default choices (unsure of the link's label and each installer screen's wording).

Things most sections need:

- **Opening PowerShell in a folder.** In File Explorer, open the folder, click in the address bar at the top, type `powershell`, and press **Enter**. A PowerShell window opens in that folder. To open one anywhere instead, press the **Windows key**, type `powershell`, and press **Enter**.
- **Saving code as a file.** When a step says "Save this as `name.py`", press the **Windows key**, type `notepad`, and press **Enter**. Paste the code, then choose **File** ▸ **Save as**. Go to the folder the step names, set **Save as type** to **All files**, type the file name exactly (such as `pdf_info.py`), and click **Save**. Without **All files**, Notepad can add `.txt` to the end of the name.
- **Checking Python.** In PowerShell, type `py --version` and press **Enter**. It prints a line such as `Python 3.12.4`; 3.10 or higher is fine. If it says `py` **is not recognized**, Python isn't installed: [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments) shows how to install it.
- **Copying a file's full path.** In File Explorer, hold **Shift**, right-click the file, and choose **Copy as path**. It copies the path with quotes around it, ready to paste.

Before installing any package, it's worth a quick check that it's the real one. [Safer Package Installs for npm and pip](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) shows how.

---

## 1. Which Tool for Which Job

| I want to... | Use | Section |
|---|---|---|
| Count pages, or pull the text out of a normal PDF | **pypdf** (Python) or **pdftotext** (command line) | 2 |
| Get text from a scanned PDF, as a text or Markdown file | **PyMuPDF + RapidOCR** | 3 |
| Make a scanned PDF searchable, keeping it a PDF | **OCRmyPDF** | 3.8 |
| OCR a single image | **Tesseract** (with **pytesseract** from Python) or **RapidOCR** | 3.8 |
| Turn Markdown into a good-looking PDF | **markdown-it-py + headless Chrome**, then **pypdf + reportlab** for page numbers | 4 |
| Add page numbers, a stamp or a watermark to any PDF | **pypdf + reportlab** | 4.5 |
| Make thousands of PDFs from a web app | **A queue and many workers**, or one long-running browser | 4.7 |
| Turn Word, Excel or PowerPoint files into PDFs | **LibreOffice** headless | 5 |
| Create or edit a Word document from Python | **python-docx** | 6.1 |
| Create a Word document from Node.js | **docx** (npm) | 6.2 |
| Sign a PDF | Your PDF reader's own tools, such as **Fill & Sign** in Adobe Acrobat Reader or **Markup** in macOS Preview | Not covered here |

---

## 2. Reading Text from a PDF

A PDF made by a program (a Word export, a web page saved as PDF) contains real text, which these tools read directly. A **scanned** PDF only contains pictures of pages, so they find little or nothing. That's how you tell the two apart: if a page gives you almost no text, it's a scan, and you need OCR (Section 3).

### 2.1 pypdf (Python)

Do these steps in PowerShell, opened in your tool's folder: the one that holds its `.venv` folder (Before You Start shows how to open it). If the folder has no `.venv` yet, make one as in Section 3.1, step 1.

1. Install it into your tool's virtual environment:
   ```powershell
   .\.venv\Scripts\python.exe -m pip install pypdf
   ```
   This runs the virtual environment's own Python (`.\.venv\Scripts\python.exe`) and tells it to use pip (`-m pip`), Python's package installer, to download pypdf into that environment only.
   - **Went well:** the last line starts with `Successfully installed` and names `pypdf`.
   - **If you see** an error with `is not recognized`: PowerShell isn't in the tool's folder, or the folder has no `.venv`. Open PowerShell in the right folder, or make the `.venv` first (3.1).
   - **The window:** keep it open for step 3.
2. Save this as `pdf_info.py`:
   ```python
   import sys
   from pypdf import PdfReader

   reader = PdfReader(sys.argv[1])
   print(len(reader.pages), "pages")
   for number, page in enumerate(reader.pages, start=1):
       text = page.extract_text() or ""
       print(f"Page {number}: {len(text)} characters")
   ```
   Save it in the same folder as the `.venv` (Before You Start shows how, with Notepad).
3. Run it:
   ```powershell
   .\.venv\Scripts\python.exe pdf_info.py "<your-folder>\input.pdf"
   ```
   This runs the script with the virtual environment's Python and gives it your PDF's full path. Paste the path from **Copy as path** in place of `"<your-folder>\input.pdf"`, quotes and all: the quotes keep a path with spaces together.
   - **Went well:** a line such as `12 pages`, then one line per page, such as `Page 1: 2350 characters`.
   - **If you see** `No module named 'pypdf'`: pypdf went into a different Python. Run step 1 again in this folder.
   - **If you see** `FileNotFoundError` or `No such file or directory`: the PDF's path is wrong. Copy it again with **Copy as path**.
   - **The window:** can be closed once it's back at the prompt.

Pages that report only a handful of characters are images. To keep the page's layout, such as columns lined up with spaces, use `page.extract_text(extraction_mode="layout")`.

pypdf isn't OCR software, and its own documentation says so: it can't read text inside images.

### 2.2 pdftotext (command line)

`pdftotext` writes a PDF's text to a file in one command. There are two versions with the same name and much the same options: one from **Xpdf**, and one from **Poppler**.

**Windows, with Git installed:** Git for Windows includes Xpdf's `pdftotext` inside **Git Bash**, where Git uses it to show PDF changes as text. (Git for Windows 2.56 includes it, but it may be missing from other versions, so check first.) Open **Git Bash** and run:

To open Git Bash in the folder that holds your PDF: in File Explorer, open that folder, right-click an empty space in it, and choose **Open Git Bash here** (on Windows 11, it's under **Show more options**). Or press the **Windows key**, type `Git Bash`, and press **Enter** to open it in your user folder.

```bash
pdftotext -v
```

`pdftotext -v` asks the program for its version. It prints a line starting with `pdftotext version`, then a copyright line. If it says `command not found`, this Git doesn't include it: use the **Without Git** options below.

If it prints a version, you have it. Then:

```bash
pdftotext -layout input.pdf output.txt
pdftotext -f 3 -l 5 -enc UTF-8 input.pdf pages-3-to-5.txt
pdftotext -layout input.pdf -
```

Each line is a separate example: run the one you need, with your PDF's name in place of `input.pdf` (in quotes if it has spaces). The first saves the whole PDF's text to `output.txt`, the second saves only pages 3 to 5, and the third prints the text in the window. The table explains each option.

| Option | What it does |
|---|---|
| `-layout` | Keeps the page's layout, so columns and tables stay lined up |
| `-f 3 -l 5` | Only pages 3 to 5 (first and last page) |
| `-enc UTF-8` | Writes UTF-8 text, which keeps accented letters and symbols |
| `-` as the output name | Prints the text in the terminal instead of saving a file |

- **Went well:** the first two print nothing, and a new `.txt` file appears in the folder. The third fills the window with the PDF's text.
- **If you see** an error that it couldn't open the file: the PDF isn't in this folder, or its name is spelled differently. Type `ls` and press **Enter** to list the folder's files, and copy the name exactly.
- **The window:** can be closed once it's back at the `$` prompt.

Git Bash's `pdftotext` isn't on the PATH in PowerShell. To use it there, find its Windows path from Git Bash, then call it by that path:

```bash
cygpath -w "$(which pdftotext)"
```

`which pdftotext` finds where Git Bash keeps the program, and `cygpath -w` turns that into a Windows path. It prints one line: a path ending in `pdftotext.exe`. In PowerShell, run the program by that path, in quotes, with `&` in front, such as `& "<the path it printed>" -layout input.pdf output.txt`.

**Without Git, or on macOS and Linux:** get the **Xpdf command line tools** from xpdfreader.com, or Poppler's version: `brew install poppler` on macOS, or `sudo apt install poppler-utils` on Ubuntu and Debian.

To reach xpdfreader.com: open your web browser, click in the address bar, type `xpdfreader.com`, and press **Enter**; the tools are on its download page (unsure of the link's label). `brew install` and `apt install` download and install a program with the system's package manager, in the Terminal app. `sudo` runs the install as an administrator, so it first asks `[sudo] password for <your-user>:`. Type your login password (nothing shows as you type) and press **Enter**. apt may then ask `Do you want to continue? [Y/n]`: `y` installs, `n` cancels. A finished install ends back at the prompt; run `pdftotext -v` to check it.

---

## 3. Making Scanned PDFs Searchable (OCR)

**OCR** (optical character recognition) reads text from pictures. The approach here turns a PDF into a Markdown file you can search, copy from or feed to other tools:

1. **Pages that already have text** are copied as they are. This is instant, and perfect.
2. **Pages that are only images** are rendered to a picture with **PyMuPDF**, then read with **RapidOCR**.
3. The lines RapidOCR finds are put back into **reading order**, including two-column pages.

RapidOCR runs on the processor, with no account, internet service or graphics card needed, and handles English and Chinese text well out of the box.

### 3.1 Set up the tool

Open PowerShell: press the **Windows key**, type `powershell`, and press **Enter**.

1. Make a folder for it, with its own virtual environment:
   ```powershell
   mkdir C:\Tools\pdf-ocr
   cd C:\Tools\pdf-ocr
   py -m venv .venv
   ```
   `mkdir` makes the folder, `cd` moves PowerShell into it, and `py -m venv .venv` makes a virtual environment in a new `.venv` folder inside it.
   - **Went well:** `mkdir` prints a short table with the folder's name, `cd` prints nothing, and `py -m venv .venv` prints nothing after a few seconds. The prompt then reads `PS C:\Tools\pdf-ocr>`.
   - **If you see** `already exists` after `mkdir`: the folder is there from before. That's fine: carry on with `cd`.
   - **If you see** an error with `is not recognized` after `py`: Python isn't installed (Before You Start).
2. Install the packages:
   ```powershell
   .\.venv\Scripts\python.exe -m pip install pymupdf rapidocr onnxruntime
   ```
   This installs the three packages in the table below into the `.venv`, using its own Python. It can take a minute or two.
   - **Went well:** the last line starts with `Successfully installed` and names `pymupdf`, `rapidocr` and `onnxruntime`, among others.
   - **If you see** red `ERROR:` lines: the last one usually names the package that failed. Check your internet connection and run the line again.
   - **The window:** keep it open for 3.3, or close it: 3.3 starts with `cd C:\Tools\pdf-ocr`.

The package names, and the names you import them by:

| Install with pip | Import in Python | What it does |
|---|---|---|
| `pymupdf` | `import pymupdf` | Opens PDFs, reads their text layer, renders pages to images |
| `rapidocr` | `from rapidocr import RapidOCR` | The OCR engine |
| `onnxruntime` | (used by RapidOCR) | Runs RapidOCR's models |

> **Older code uses older names.** PyMuPDF used to be imported as `import fitz`. That still appears in old examples, but the PyMuPDF documentation recommends `import pymupdf`, partly because an unrelated, abandoned package on PyPI is also called `fitz`. RapidOCR used to be published as `rapidocr-onnxruntime` (imported as `rapidocr_onnxruntime`). Its last release, 1.4.4, is limited to Python older than 3.13, so on newer Python pip quietly installs an even older version. Use `rapidocr` for new setups.

RapidOCR needs its model files. Depending on the version, they either come inside the package or are downloaded the first time you run it, so let the first run finish while you're online.

### 3.2 The script

Save this as `C:\Tools\pdf-ocr\ocr_pdf.py`:

```python
"""Turn a PDF into Markdown text, OCRing only the pages that are images."""
import sys
from pathlib import Path

import pymupdf
from rapidocr import RapidOCR

DPI = 200       # higher is sharper but slower
MIN_CHARS = 40  # a page with less text than this is treated as a scan


def reading_order(boxes, txts, width):
    """For two-column pages: the left column top to bottom, then the right."""
    mid = width / 2
    lines = [(box[:, 0].min(), box[:, 0].max(), box[:, 1].min(), text)
             for box, text in zip(boxes, txts)]
    one_side = [line for line in lines if line[1] < mid or line[0] > mid]
    two_columns = len(one_side) > 0.7 * len(lines)

    def key(line):
        left, right, top, _ = line
        column = 1 if two_columns and left > mid else 0
        return (column, round(top / 20), left)

    return [line[3] for line in sorted(lines, key=key)]


def convert(pdf_path):
    engine = RapidOCR()
    parts = [f"# {pdf_path.stem}", ""]
    with pymupdf.open(pdf_path) as doc:
        for page in doc:
            text = page.get_text().strip()
            if len(text) < MIN_CHARS:
                pix = page.get_pixmap(dpi=DPI)
                result = engine(pix.tobytes("png"))
                if result.txts:
                    lines = reading_order(result.boxes, result.txts, pix.width)
                    text = "\n".join(lines)
            parts += [f"## Page {page.number + 1}", "", text, ""]
            print(f"Page {page.number + 1} of {doc.page_count}", flush=True)
    out = pdf_path.with_suffix(".md")
    out.write_text("\n".join(parts), encoding="utf-8")
    print("Wrote", out)


if __name__ == "__main__":
    convert(Path(sys.argv[1]))
```

Before You Start shows how to save it with Notepad.

What each part does:

- **`page.get_text()`** reads the page's text layer. If there's enough of it, the page is used as it is, and OCR is skipped.
- **`page.get_pixmap(dpi=DPI)`** renders the page as a picture, and **`tobytes("png")`** turns it into PNG data that RapidOCR accepts.
- **`engine(...)`** returns a result with **`txts`** (the lines of text), **`boxes`** (four corner points around each line) and **`scores`** (how confident it is). When it finds no text, `txts` is empty.

### 3.3 Run it

```powershell
cd C:\Tools\pdf-ocr
.\.venv\Scripts\python.exe ocr_pdf.py "<your-folder>\book.pdf"
```

It writes `book.md` beside the PDF, with a `## Page N` heading for each page, and prints its progress as it goes.

Run it in PowerShell. `cd C:\Tools\pdf-ocr` moves into the tool's folder (you're already there if the window from 3.1 is still open). The second line runs the script with the tool's own Python, on the PDF you give it. Paste your PDF's path from **Copy as path** in place of `"<your-folder>\book.pdf"`, quotes and all.

- **Went well:** one line per page, such as `Page 1 of 300`, then `Wrote` and the path of the new `.md` file. The first run may pause before `Page 1` while RapidOCR downloads its model files.
- **If you see** `No module named`: the packages aren't in this `.venv`. Run step 2 of 3.1 again in this folder. For `No module named 'frontend'`, see Troubleshooting.
- **The window:** keep it open until `Wrote` appears. Closing it, or pressing **Ctrl+C**, stops the run, and no `.md` file is written. A long scanned book can take an hour or more (3.5).

### 3.4 Reading order and two-column pages

OCR finds lines of text all over the page, in no useful order. Sorting them simply from top to bottom would mix two columns together, line by line. `reading_order` fixes that:

1. **It checks whether the page has two columns.** If most lines sit wholly in the left half or the right half, it treats the page as two columns.
2. **It sorts by column first,** so the whole left column comes before the right one.
3. **Then it sorts by line,** top to bottom. Tops are rounded (`round(top / 20)`) so that pieces of the same line, which sit a few pixels apart, stay together and read left to right.

Lines that cross the middle, such as a heading across both columns, are placed with the left column. Sidebars, captions and footnotes can still land in odd places, so expect to tidy those by hand.

### 3.5 DPI versus speed

**DPI** (dots per inch) sets how detailed the rendered picture is. More detail helps with small print, but the work grows with the number of pixels, so doubling the DPI makes each page roughly four times bigger to process.

| DPI | Good for |
|---|---|
| 150 | Large, clean print, when you need it done quickly |
| 200 | Most books and documents. A good default |
| 300 | Small print, footnotes, or poor scans |

**Expect about 10 to 20 seconds per scanned page on a normal processor at 200 DPI,** so a 300-page scanned book takes an hour or more. Pages with a text layer take a fraction of a second. Let long runs work in the background, and try a few pages first.

### 3.6 Quality caveats

OCR output is good, but never perfect:

- **Wrong letters,** such as `rn` read as `m`, or `l` read as `1`.
- **Missing spaces,** especially after full stops and commas.
- **Out-of-order bits,** such as sidebars, captions and page headers.
- **Tables** come out as loose lines of text, not rows and columns.
- **Handwriting, stylized fonts and crooked or faint scans** read poorly.

Always check quoted text against the original page.

### 3.7 Copyright

OCR doesn't change who owns the words. Text from a book you bought is a **private reference copy**: keep it on your own computer, and keep it out of public repositories, shared folders and anything you publish. Quoting a short passage with credit is a different matter from sharing the whole text. The same goes for transcripts of other people's videos: see [Privacy and Copyright in the transcription guide](https://github.com/ImmuneMoon/Transcribing-Videos-with-yt-dlp-and-faster-whisper#11-privacy-and-copyright).

### 3.8 Alternatives

- **Tesseract** is a long-standing open-source OCR engine with many languages. It's a separate program, and **pytesseract** (`pip install pytesseract`) calls it from Python, for example `pytesseract.image_to_string(Image.open("page.png"))`. If Tesseract isn't on your PATH, point `pytesseract.pytesseract.tesseract_cmd` at `tesseract.exe`.
- **OCRmyPDF** adds an invisible text layer to a scanned PDF, so the result is still a PDF but becomes searchable and selectable. On Windows it needs **Tesseract** and **Ghostscript** installed first, and its documentation installs it with `uv tool install ocrmypdf`. Then:
  ```powershell
  ocrmypdf input.pdf output.pdf
  ocrmypdf -l eng --skip-text input.pdf output.pdf
  ```
  `-l` picks the language, and `--skip-text` leaves pages that already have text alone. Newer versions also accept `--mode skip` for the same thing.
  `uv tool install ocrmypdf` installs OCRmyPDF as a command of its own (it needs **uv**, a Python tool installer, first). Run the two `ocrmypdf` lines in PowerShell, opened in the folder that holds the PDF: each makes `output.pdf`, a searchable copy, and leaves `input.pdf` as it was. While it works it prints its progress, and it ends back at the prompt with `output.pdf` in the folder (unsure of the exact lines it prints). If it says `ocrmypdf` **is not recognized**, open a new PowerShell window, so it sees the new command, and try again.

Pick the PyMuPDF and RapidOCR approach when you want the text itself, and OCRmyPDF when you want to keep a PDF.

---

## 4. Markdown to PDF with Headless Chrome

Chrome can open a web page without a window (**headless**) and print it to PDF. Chrome's PDF output is excellent: real, selectable text, working links, and bookmarks. So the approach is:

```
guide.md ──markdown-it-py──▶ page.html (with a print stylesheet)
page.html ──headless Chrome──▶ printed.pdf
printed.pdf ──pypdf + reportlab──▶ guide.pdf, with page numbers
```

Any Markdown converter works for the first step. This section uses **markdown-it-py**.

### 4.1 Install the packages

Open PowerShell in the folder where you'll keep `md_to_pdf.py` and `print.css` (Before You Start shows how). It needs its own `.venv`: make one there as in Section 3.1, step 1.

```powershell
.\.venv\Scripts\python.exe -m pip install "markdown-it-py[linkify]" pypdf reportlab
```

The `[linkify]` part adds `linkify-it-py`, which markdown-it-py's GitHub-like mode (`gfm-like`, with tables and strikethrough) needs. Quote it in PowerShell, as above.

- **Went well:** the last line starts with `Successfully installed` and names `markdown-it-py`, `linkify-it-py`, `pypdf` and `reportlab`, among others.
- **If you see** an error with `is not recognized`: this folder has no `.venv` yet. Make one (3.1, step 1) and run the line again.
- **The window:** keep it open for 4.4.

### 4.2 A print stylesheet

Save this as `print.css`, next to the script in 4.4. It sets the page size and margins, and stops code blocks and table rows from splitting across pages.
Before You Start shows how to save it with Notepad.

```css
@page { size: letter portrait; margin: 0.8in 0.85in; }
body { font-family: "Segoe UI", Arial, sans-serif; font-size: 10.5pt;
       line-height: 1.5; print-color-adjust: exact;
       -webkit-print-color-adjust: exact; }
h1, h2, h3 { break-after: avoid; }
pre { white-space: pre-wrap; font-size: 8.8pt; background: #f6f7f9;
      padding: 0.5em; break-inside: avoid; }
code { font-family: Consolas, "Courier New", monospace; }
table { border-collapse: collapse; width: 100%; }
thead { display: table-header-group; }
tr { break-inside: avoid; }
th, td { border: 1px solid #c9ced6; padding: 0.3em 0.5em; }
th { background: #2e3a4b; color: #fff; }
th code { background: rgba(255, 255, 255, 0.18); color: #fff; }
img { max-width: 100%; }
```

- **`print-color-adjust: exact`** keeps background colors, such as dark table headers, which browsers otherwise drop when printing.
- **`thead { display: table-header-group; }`** repeats a table's header row at the top of each page it runs onto.
- **`pre { white-space: pre-wrap; }`** wraps long code lines instead of cutting them off at the page edge.

### 4.3 The Chrome command

The flags that matter:

| Flag | What it does |
|---|---|
| `--headless=new` | Runs Chrome without a window. Since Chrome 132, plain `--headless` means the same thing |
| `--print-to-pdf=<file>` | Prints the page to that PDF file (without a file name, it writes `output.pdf`) |
| `--no-pdf-header-footer` | Leaves out the date, title, address and page number Chrome normally prints. Older versions called it `--print-to-pdf-no-header` |
| `--generate-pdf-document-outline` | Builds PDF bookmarks from the page's headings. It's in Chromium's headless switches but not in Chrome's main docs, and early versions were unreliable, so treat it as a bonus |
| `--user-data-dir=<folder>` | Uses a separate, throwaway profile, so it doesn't touch your everyday Chrome |

The page to print is given as a `file:///` address. A quick one-off from PowerShell:

```powershell
$chrome = "C:\Program Files\Google\Chrome\Application\chrome.exe"
$page = ([System.Uri](Resolve-Path .\page.html).Path).AbsoluteUri
$flags = @(
  "--headless=new", "--no-pdf-header-footer",
  "--generate-pdf-document-outline",
  "--user-data-dir=$env:TEMP\chrome-pdf-profile",
  "--print-to-pdf=$PWD\page.pdf", $page
)
& $chrome @flags | Out-Null
Test-Path .\page.pdf
```

The `| Out-Null` makes PowerShell wait for Chrome to finish, and `Test-Path` should then print `True`.

Run it in PowerShell, opened in the folder that holds the `page.html` you want to print. Line by line:
- `$chrome = ...` saves Chrome's location in a variable, for this window only.
- `$page = ...` turns `page.html`'s full path into the `file:///` address Chrome needs.
- `$flags = @( ... )` lists the flags from the table, plus where to write `page.pdf` (`$PWD` is the current folder) and the page to print.
- `& $chrome @flags` runs Chrome with all of them, and `Test-Path .\page.pdf` checks the PDF was made.

What you'll see:
- **Went well:** the last line prints `True`, and `page.pdf` is in the folder.
- **If you see** `False`, or an error with `is not recognized` on the `& $chrome` line: check `page.html` is in this folder, and that Chrome is at the `$chrome` path (the next paragraph lists other places). Fix the path and run all the lines again.
- **The window:** can be closed. The variables are forgotten when it closes.

If Chrome was installed for your account only, it's in `%LOCALAPPDATA%\Google\Chrome\Application\chrome.exe`. Edge takes the same flags, at `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`. On macOS, Chrome is `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`, and on Linux usually `google-chrome`.

### 4.4 The whole build in one script

This script does all three steps for one Markdown file: it renders the HTML, prints it with the first browser that works, adds page numbers, and only then replaces the old PDF. Save it as `md_to_pdf.py`, next to `print.css`:

```python
"""Build a PDF from Markdown. Usage: python md_to_pdf.py guide.md"""
import io
import shutil
import subprocess
import sys
import tempfile
from pathlib import Path

from markdown_it import MarkdownIt
from pypdf import PdfReader, PdfWriter
from reportlab.pdfgen import canvas

BROWSERS = [
    r"C:\Program Files\Google\Chrome\Application\chrome.exe",
    r"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe",
]
CSS = Path(__file__).with_name("print.css")


def to_html(source):
    body = MarkdownIt("gfm-like").render(source.read_text(encoding="utf-8"))
    style = CSS.read_text(encoding="utf-8")
    return ('<!doctype html><html><head><meta charset="utf-8">'
            f"<style>{style}</style></head><body>{body}</body></html>")


def print_pdf(page, pdf, work):
    for browser in [b for b in BROWSERS if Path(b).exists()]:
        pdf.unlink(missing_ok=True)
        subprocess.run([
            browser, "--headless=new", "--no-pdf-header-footer",
            "--generate-pdf-document-outline",
            f"--user-data-dir={work / 'profile'}",
            f"--print-to-pdf={pdf}", page.as_uri(),
        ], timeout=120, capture_output=True)
        if pdf.exists() and pdf.stat().st_size > 0:
            return
    sys.exit("No browser wrote a PDF. The old PDF was left as it was.")


def number_pages(pdf):
    reader = PdfReader(pdf)
    width, height = (float(v) for v in reader.pages[0].mediabox[2:])
    total = len(reader.pages)
    buffer = io.BytesIO()
    sheet = canvas.Canvas(buffer, pagesize=(width, height))
    for number in range(1, total + 1):
        sheet.setFont("Helvetica", 8)
        sheet.drawRightString(width - 60, 34, f"Page {number} of {total}")
        sheet.showPage()
    sheet.save()
    stamps = PdfReader(buffer)
    writer = PdfWriter(clone_from=reader)
    for page, stamp in zip(writer.pages, stamps.pages):
        page.merge_page(stamp)
    writer.write(pdf)


def main(source):
    target = source.with_suffix(".pdf")
    with tempfile.TemporaryDirectory(ignore_cleanup_errors=True) as temp:
        work = Path(temp)
        page = work / "page.html"
        page.write_text(to_html(source), encoding="utf-8")
        printed = work / "printed.pdf"
        print_pdf(page, printed, work)
        number_pages(printed)
        shutil.copyfile(printed, target)
    print("Wrote", target)


if __name__ == "__main__":
    main(Path(sys.argv[1]).resolve())
```

Run it:

```powershell
.\.venv\Scripts\python.exe md_to_pdf.py "<your-folder>\guide.md"
```

Run it in the PowerShell window from 4.1, in the folder with `md_to_pdf.py`, `print.css` and the `.venv`. Paste your Markdown file's path from **Copy as path** in place of `"<your-folder>\guide.md"`. It writes `guide.pdf` beside `guide.md`.

- **Went well:** after a few seconds it prints `Wrote` and the new PDF's path.
- **If you see** `No browser wrote a PDF. The old PDF was left as it was.`: neither Chrome nor Edge is at the paths in `BROWSERS`, or both failed. Check where your browser is (4.3) and fix its path in the script.
- **If you see** `No module named 'markdown_it'` (or `pypdf`, or `reportlab`): run the 4.1 install line again in this folder.
- **The window:** keep it open until `Wrote` appears, then it can be closed.

### 4.5 How the page numbers work

Chrome's own footer is turned off, because it prints the file's address. Instead, `number_pages`:

1. Uses **reportlab** to draw a blank PDF, the same size as your pages, with only "Page N of M" on each page.
2. Uses **pypdf** to lay each of those pages over the matching page of your PDF (`merge_page`).

The same trick adds any stamp or footer, such as a title or a "Draft" label. reportlab's built-in fonts, like Helvetica, have no emoji, so keep footer text to plain letters and numbers.

### 4.6 Tips for Reliable PDFs

- **Edge can exit without writing a file.** Edge 157, for example, can finish with no error and no PDF. So try Chrome first, fall back to Edge, and always **check the output file exists and isn't empty** before trusting it.
- **Print to a temporary file first.** If the print fails, the old PDF is still there. Only copy the new one over it once it has been checked.
- **On Windows, copy instead of moving between drives.** Python's `os.replace` can't move a file to a different drive. The temporary folder is usually on `C:`, so if your project is on another drive, use `shutil.copyfile`, as the script does.
- **Give code inside table header cells its own colors.** A header row with a dark background and white text makes inline code unreadable with the normal light code background. The `th code` rule in 4.2 fixes that.
- **Keep commands short.** Long lines in code blocks wrap in the PDF, and a wrapped command is easy to copy wrongly. Keeping each line under about 90 characters avoids it.
- **Inline remote images as data URIs.** Download each image and put it in the HTML as `data:image/png;base64,...`, so the print never depends on the network.
- **Watch relative image paths.** The HTML is written to a temporary folder, so `![](images/a.png)` won't be found there. Make image paths absolute, or inline them as above.
- **Add heading ids if the Markdown links to its own headings.** markdown-it-py doesn't add ids to headings by default, so a Contents list of `#section` links won't work in the PDF. A small markdown-it-py rule that gives each heading a GitHub-style id fixes that.
- **Mark PDFs as binary in Git.** Add this line to your repository's `.gitattributes`, so Git never changes their line endings or tries to show them as text:
  (`.gitattributes` is a plain text file in the repository's top folder. If there isn't one, make it with Notepad, as in Before You Start, with **All files** chosen.)
  ```
  *.pdf binary
  ```
  [Section 12 of Publishing to GitHub with gh](https://github.com/ImmuneMoon/Publishing-to-GitHub-with-gh#12-line-endings-pdfs-and-binary-files) explains why, including how `* text=auto` can damage PDFs, and how to fix a repository that already has damaged ones.

### 4.7 Making thousands of PDFs: when one script isn't enough

The script in 4.4 prints one file at a time and starts a fresh browser for each, which is fine for a folder of guides. **"This is how we generate thousands of pdfs in seconds at work"** ([Web Dev Cody](https://youtu.be/DEULSRzeMQc), 8 min, May 2023) describes the other end: a web app that has to make a PDF for every one of a user's records, on demand.

**The problem.** He describes it in the abstract, as students and classrooms. When a student changed their address, the app's API looped over each of their classrooms, made a PDF with **Puppeteer** (a Node.js library that drives headless Chrome), saved it to **Amazon S3** storage, and updated the record. It was designed for 5 to 10 classrooms per student. In production, some students had thousands, and the request ran into the API's time limit of about 30 seconds. Making the PDFs in parallel inside the same function didn't work either: the PDF tool could only make one at a time there, and running more used up the function's memory.

**The fix he describes: fan out, then fan in.** In the video, this is a plan the team intended to try, not a finished result.
1. The API puts **one message per PDF** on a queue (**Amazon SQS**) and returns straight away.
2. A separate **AWS Lambda** function takes messages off the queue, makes one PDF each, and saves it to S3. Lambda runs many copies of the function at once.
3. A **DynamoDB** table records progress, such as 1,000 done and 2,000 to go.
4. When the last PDF is done, the app tells the user, over a WebSocket, or by polling where WebSockets aren't allowed.

He estimates 2 to 4 seconds per PDF, so with enough copies running at once, thousands could be done in about 10 seconds. His main lesson isn't about PDFs at all: **ask for realistic numbers before you design a feature.** Going from 10 items per user to 1,000 changes the whole design.

**What to know before copying it** (from AWS documentation, as of November 2026):
- **It doesn't reach full speed at once.** A Lambda function reading a standard SQS queue starts with 5 copies running at a time and adds up to 300 more per minute, up to 1,250 by default. New accounts are also limited to 1,000 Lambda copies running at once per Region, shared by every function. At a few seconds per PDF, thousands of PDFs take minutes, not seconds, from a standing start. A paid "provisioned mode" scales faster.
- **A message can arrive twice.** Standard SQS queues deliver each message **at least once**, so make the worker safe to repeat, for example by always writing the same S3 file name for the same record.
- **Plan for failures.** Give the queue a **dead-letter queue**, where messages go after failing a set number of times, so one bad record doesn't retry forever and you can see what failed.
- **Chrome is heavy for Lambda.** It needs a browser build made for serverless hosts, such as `@sparticuz/chromium`, whose documentation asks for at least 512 MB of memory and recommends 1,600 MB or more.
- **The 30-second limit has moved a little.** API Gateway's REST APIs used to cap a request at 29 seconds. Since June 2024, regional and private REST APIs can request a longer limit. Moving long jobs to a queue is still the better fix.

**Compared with this guide's approach:**

| | The script in 4.4 | Fan-out in the cloud |
|---|---|---|
| **Best for** | Up to a few hundred documents you build yourself | Many PDFs a web app makes on demand |
| **Runs on** | Your own PC | AWS, or any queue and worker setup |
| **Speed** | One at a time, a few seconds each | Many at once, after a ramp-up |
| **Cost** | Free | Pay for requests, compute time and storage |
| **When things fail** | Check the file exists before replacing the old one | Retries, duplicates, a dead-letter queue and progress tracking |
| **Setup** | One Python file | A queue, a function, storage, a database and permissions |

**A middle step, on one PC.** If a few hundred PDFs take too long, you probably don't need the cloud yet. Each run of the 4.4 script starts and closes a whole browser. A Node.js script that keeps **one** browser open with Puppeteer and prints page after page with `page.pdf()` avoids that. If you then print a few pages in parallel, start with two to four and watch your memory, which is exactly what ran out in the video.

---

## 5. Word to PDF with LibreOffice

LibreOffice, the free office suite, can convert Word, Excel, PowerPoint and its own files to PDF from the command line, without opening a window.

### 5.1 Find soffice

The command is `soffice`. On Windows, use **`soffice.com`**, which is the console version: the terminal waits until the conversion has finished and shows any messages. With `soffice.exe`, PowerShell can move on before the PDF exists.

Open PowerShell in the folder that holds your Word files (Before You Start shows how). The commands in 5.1 work from anywhere, and the ones in 5.2 to 5.4 use the files in that folder.

- **Default install:** `C:\Program Files\LibreOffice\program\soffice.com`
- **Installed somewhere else:** the installer records its folder in the registry. This prints the `program` folder, wherever LibreOffice is:
  ```powershell
  $key = "HKLM:\SOFTWARE\LibreOffice\UNO\InstallPath"
  (Get-ItemProperty $key).'(default)'
  ```
  `$key` holds the registry location LibreOffice's installer writes to, and `Get-ItemProperty` reads its main value (`'(default)'`). It prints a folder ending in `program`. If it says `Cannot find path`, the installer didn't record it: search instead, as below.
- **Or search for it:**
  ```powershell
  Get-ChildItem C:\, D:\ -Recurse -Filter soffice.com -ErrorAction SilentlyContinue
  ```
  This looks in every folder on drives C: and D: for `soffice.com`. `-Recurse` goes into every subfolder, and `-ErrorAction SilentlyContinue` hides errors about folders you can't open. It can take several minutes. The folder is shown after `Directory:`, above the file's name.

Save the full path in a variable for the commands below, and check it works:

```powershell
$lo = (Get-ItemProperty "HKLM:\SOFTWARE\LibreOffice\UNO\InstallPath").'(default)'
$soffice = Join-Path $lo "soffice.com"
& $soffice --version
```

The first line reads the `program` folder into `$lo`, the second adds `soffice.com` to it, and the third runs it (`&` runs the program whose path is in the variable) to print LibreOffice's version.

- **Went well:** a line starting with `LibreOffice` and a version number.
- **If you see** `Cannot find path`: set `$soffice` by hand to the full path you found, in quotes, such as `$soffice = "C:\Program Files\LibreOffice\program\soffice.com"`, then run `& $soffice --version` again.
- **The window:** keep it open for 5.2 to 5.4. `$soffice` is forgotten when it closes: in a new window, run these lines again.

On macOS it's `/Applications/LibreOffice.app/Contents/MacOS/soffice`. On Linux, it's usually on the PATH as `soffice` or `libreoffice`.

### 5.2 Convert one file

```powershell
& $soffice --headless --convert-to pdf --outdir "<your-folder>\pdf" "report.docx"
```

- **`--convert-to pdf`** picks the output format. It also works for other formats, such as `docx` or `txt`.
- **`--outdir`** is where the PDF goes. Without it, LibreOffice uses the current folder.
- **`--headless`** runs without a window. `--convert-to` implies it, but it does no harm to say so.

The PDF keeps the document's name, so `report.docx` becomes `report.pdf`.

- **Went well:** it prints a line starting with `convert`, naming the Word file and the new PDF, and the PDF is in the output folder.
- **If you see** `Error: source file could not be loaded`: the Word file's name or path is wrong. Check it, or paste its path from **Copy as path**.
- **If it returns at once and prints nothing,** with no PDF: LibreOffice is already running (5.4).

### 5.3 Convert many files

One command can take several files, or a wildcard:

```powershell
& $soffice --headless --convert-to pdf --outdir .\pdf *.docx
```

Or loop, one file at a time, which makes it easy to see which file failed:

```powershell
Get-ChildItem *.docx | ForEach-Object {
  & $soffice --headless --convert-to pdf --outdir .\pdf $_.FullName
}
```

`Get-ChildItem *.docx` lists every Word file in the current folder, and `ForEach-Object { ... }` runs the conversion once for each (`$_.FullName` is that file's full path). Each conversion prints its own `convert` line. Keep the window open until it's back at the prompt.

**Run conversions one after another, never several at once.** Because `soffice.com` waits for each conversion, the loop above already does that.

### 5.4 Close LibreOffice first

LibreOffice normally runs as one instance per user profile. If it's already open, including the **Quickstarter** in the system tray, a new conversion can be handed to that copy and return without converting anything. LibreOffice's bug tracker has tracked this for years (bug 37531). So:

1. **Close all LibreOffice windows** and the tray Quickstarter before converting.
2. **Or give the conversion its own profile,** so it runs as a separate instance:
   ```powershell
   $loProfile = "-env:UserInstallation=file:///C:/Temp/lo-convert"
   & $soffice $loProfile --headless --convert-to pdf --outdir .\pdf report.docx
   ```
   The first run with a new profile folder is slower, because LibreOffice sets it up.

To close the Quickstarter: click the **^** arrow at the right end of the taskbar, by the clock, right-click the LibreOffice icon, and choose its exit option (unsure of the label). In option 2, `-env:UserInstallation=...` tells LibreOffice to keep this run's settings in `C:\Temp\lo-convert` instead of your normal profile, so an open copy can't take the job.

### 5.5 What to expect

- **Layout can shift a little.** LibreOffice reads Word files very well, but not identically to Word. If a document uses fonts you don't have installed, LibreOffice swaps in similar ones, which can move line and page breaks. Install the fonts, or check the PDF by eye.
- **Files are opened, not trusted blindly.** Only convert documents from sources you trust, as you would before opening them.

---

## 6. Creating and Editing Word Documents in Code

### 6.1 Python: python-docx

Do these steps in PowerShell, opened in your project's folder (Before You Start), with its own `.venv` (3.1, step 1).

1. Install it into a virtual environment. The package is **`python-docx`**, but you import it as **`docx`**:
   ```powershell
   .\.venv\Scripts\python.exe -m pip install python-docx
   ```
   Don't install the package called `docx`. That's a different, very old project.
   - **Went well:** the last line starts with `Successfully installed` and names `python-docx`.
2. Create a document:
   ```python
   from docx import Document

   doc = Document()
   doc.add_heading("Weekly Report", level=1)
   para = doc.add_paragraph("Status: ")
   para.add_run("on track").bold = True
   table = doc.add_table(rows=1, cols=2)
   table.cell(0, 0).text = "Task"
   table.cell(0, 1).text = "Done"
   doc.save("report.docx")
   ```
   To run it, save it in the same folder as a `.py` file, such as `make_report.py`, and run `.\.venv\Scripts\python.exe make_report.py`. It prints nothing, and `report.docx` appears in the folder. Open it in Word or LibreOffice to check.
3. Edit an existing one, by opening it instead of starting blank:
   ```python
   from docx import Document

   doc = Document("report.docx")
   for para in doc.paragraphs:
       if para.text.startswith("Status:"):
           para.text = "Status: finished"
   doc.save("report-updated.docx")
   ```
   Setting `para.text` replaces the whole paragraph, including its bold or italic parts. To keep formatting, change the text of individual runs (`para.runs`) instead.
   Save and run it the same way as step 2. It writes `report-updated.docx` and leaves `report.docx` as it was. The window can be closed after each run.

> **`ModuleNotFoundError: No module named 'docx'`** almost always means a different Python is running your script than the one you installed into. Run the script with the virtual environment's own Python, as in step 1. [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments#6-run-a-venv-without-activating-it) explains running a venv's Python by its full path.

### 6.2 Node.js: the docx package

This needs Node.js ([Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments) shows how to install it). Open PowerShell in your project's folder (Before You Start).

1. In your project folder:
   ```powershell
   npm install docx
   ```
   This downloads the docx package into a `node_modules` folder in your project, and records it in `package.json`.
   - **Went well:** a line starting with `added` and a number of packages, and `found 0 vulnerabilities`.
   - **If you see** `npm` **is not recognized**: Node.js isn't installed, or this window was opened before it was. Install it, then open a new PowerShell window.
   - **If you see** `running scripts is disabled on this system`: PowerShell is blocking npm's script. Type `npm.cmd` instead of `npm`, which runs the same program.
2. Save this as `make-doc.mjs`:
   ```js
   import fs from "node:fs";
   import { Document, HeadingLevel, Packer, Paragraph, TextRun } from "docx";

   const doc = new Document({
     sections: [{
       children: [
         new Paragraph({ text: "Weekly Report", heading: HeadingLevel.HEADING_1 }),
         new Paragraph({
           children: [
             new TextRun("Status: "),
             new TextRun({ text: "on track", bold: true }),
           ],
         }),
       ],
     }],
   });

   const buffer = await Packer.toBuffer(doc);
   fs.writeFileSync("report.docx", buffer);
   ```
3. Run it:
   ```powershell
   node make-doc.mjs
   ```
   This runs the file with Node.js.
   - **Went well:** it prints nothing, and `report.docx` appears in the folder.
   - **If you see** `Cannot find package 'docx'`: step 1 ran in a different folder. Run it again here.
   - **The window:** can be closed once it's back at the prompt.

The `docx` package builds new documents. To fill in an existing Word file, it has `patchDocument`, which replaces placeholders written like `{{name}}` in a template.

To turn either result into a PDF, use LibreOffice (Section 5).

---

## 7. Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| pypdf or pdftotext gives **empty or almost empty text** | The page is a scanned image, with no text layer | OCR it (Section 3) |
| `pdftotext` is **not recognized** in PowerShell | Git's copy is only on Git Bash's PATH | Run it in Git Bash, or call it by its full path (2.2) |
| `import fitz` fails with **`No module named 'frontend'`** | An unrelated, abandoned package called `fitz` is installed, and it hides PyMuPDF's old name | Use `import pymupdf`. Or uninstall `fitz`, then `pip install --force-reinstall pymupdf` (3.1) |
| `ModuleNotFoundError: No module named 'rapidocr'` | The package isn't installed in the Python that's running | Install `rapidocr onnxruntime` with the venv's Python (3.1) |
| pip installs a **very old** `rapidocr-onnxruntime` | Its newest release doesn't support your Python version | Use the `rapidocr` package instead (3.1) |
| The first OCR run **pauses or needs the internet** | RapidOCR may download its model files on first use | Let it finish once while online |
| OCR takes **many seconds per page** | That's normal on a processor | Lower the DPI, try a few pages first, or let it run in the background (3.5) |
| Two-column text comes out **interleaved** | Too few lines sat clearly in one column | Check the page by hand; adjust the `0.7` threshold in `reading_order` (3.4) |
| Chrome finishes but **no PDF appears** | The browser exited early, or the path was wrong | Check the file exists, try Chrome instead of Edge, and use full paths (4.6) |
| PowerShell **moves on before the PDF is written** | Chrome is a window program, so PowerShell doesn't wait for it | Pipe Chrome's output to `Out-Null`, as in 4.3 |
| Table header backgrounds are **missing** in the PDF | Browsers drop backgrounds when printing | Add `print-color-adjust: exact` (4.2) |
| **Contents links don't work** in the PDF | The headings have no ids | Add heading ids (4.6) |
| **Images are missing** from the PDF | Relative paths, or remote images not loaded | Use absolute paths, or inline images as data URIs (4.6) |
| `OSError` about a different drive when saving | `os.replace` can't move between drives | Use `shutil.copyfile` (4.6) |
| The old PDF **vanished** after a failed build | The build wrote straight to the final file | Print to a temporary file and copy at the end (4.4) |
| `soffice` returns at once and **no PDF appears** | LibreOffice is already running and took the job | Close LibreOffice and the Quickstarter, or use a separate profile (5.4) |
| `soffice` is **not recognized** | LibreOffice isn't on the PATH | Use the full path to `soffice.com` (5.1) |
| The PDF's **layout differs** from Word | Missing fonts, or small differences between the programs | Install the document's fonts, and check by eye (5.5) |
| `ModuleNotFoundError: No module named 'docx'` | A different Python runs the script | Use the venv's Python (6.1) |
| `No module named 'exceptions'` after `pip install docx` | That's an old, different package | Uninstall `docx` and install `python-docx` (6.1) |
| Node says **`Cannot use import statement outside a module`** | The file is treated as CommonJS | Name it `.mjs`, as in 6.2 |

---

## 8. Sources

**Reading PDFs**
- [pypdf: Installation](https://pypdf.readthedocs.io/en/stable/user/installation.html)
- [pypdf: Extract text from a PDF](https://pypdf.readthedocs.io/en/stable/user/extract-text.html)
- [pypdf: Adding a stamp or watermark](https://pypdf.readthedocs.io/en/stable/user/add-watermark.html)
- [Xpdf](https://www.xpdfreader.com/) and [Poppler](https://poppler.freedesktop.org/)

**OCR**
- [PyMuPDF: Installation (the `pymupdf` and `fitz` names)](https://pymupdf.readthedocs.io/en/latest/installation.html)
- [PyMuPDF: Working with images (`get_pixmap`, `tobytes`)](https://pymupdf.readthedocs.io/en/latest/recipes-images.html)
- [RapidOCR on GitHub](https://github.com/RapidAI/RapidOCR) and [its quick start](https://rapidai.github.io/RapidOCRDocs/main/quickstart/)
- [rapidocr on PyPI](https://pypi.org/project/rapidocr/) and [rapidocr-onnxruntime on PyPI](https://pypi.org/project/rapidocr-onnxruntime/)
- [pytesseract on PyPI](https://pypi.org/project/pytesseract/) and [Tesseract on GitHub](https://github.com/tesseract-ocr/tesseract)
- [OCRmyPDF: Installation](https://ocrmypdf.readthedocs.io/en/latest/installation.html)
- [OCRmyPDF: Cookbook](https://ocrmypdf.readthedocs.io/en/latest/cookbook.html)

**Markdown to PDF**
- [markdown-it-py: Using markdown-it](https://markdown-it-py.readthedocs.io/en/latest/using.html)
- [Chrome Headless command-line reference](https://developer.chrome.com/docs/automation-and-testing/headless-cli)
- [Chrome Headless mode](https://developer.chrome.com/docs/chromium/new-headless)
- [Chromium: Add --generate-pdf-document-outline](https://chromium.googlesource.com/chromium/src/+/9c2c6e785b9c644887c466ae49d7947e6c690171)
- [ReportLab User Guide: Graphics and text with pdfgen](https://docs.reportlab.com/reportlab/userguide/ch2_graphics/)
- [Python: `os.replace`](https://docs.python.org/3/library/os.html#os.replace)
- [Git: gitattributes (the `binary` macro)](https://git-scm.com/docs/gitattributes)

**Many PDFs at once**
- [Web Dev Cody, "This is how we generate thousands of pdfs in seconds at work" (video)](https://youtu.be/DEULSRzeMQc)
- [Puppeteer: `page.pdf()`](https://pptr.dev/api/puppeteer.page.pdf)
- [AWS Lambda: scaling behavior for SQS event sources](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html)
- [AWS Lambda: concurrency and the default 1,000 limit](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- [Amazon SQS: at-least-once delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html)
- [Amazon SQS: dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [AWS: API Gateway integration timeout above 29 seconds (June 2024)](https://aws.amazon.com/about-aws/whats-new/2024/06/amazon-api-gateway-integration-timeout-limit-29-seconds/)
- [@sparticuz/chromium on GitHub](https://github.com/Sparticuz/chromium)

**LibreOffice**
- [Starting LibreOffice with parameters](https://help.libreoffice.org/latest/en-US/text/shared/guide/start_parameters.html)
- [Bug 37531: conversion when an instance is already running](https://bugs.documentfoundation.org/show_bug.cgi?id=37531)

**Word documents in code**
- [python-docx documentation](https://python-docx.readthedocs.io/en/latest/) and [python-docx on PyPI](https://pypi.org/project/python-docx/)
- [docx (npm) documentation](https://docx.js.org/) and [docx on GitHub](https://github.com/dolanmiu/docx)

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
