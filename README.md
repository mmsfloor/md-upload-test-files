# Markdown upload test files

Sample Markdown files for testing file uploads by URL. All content is synthetic.

| File | What it checks |
|---|---|
| `wooxy-qa-url-upload.md` | Typical Markdown: headings, lists, table, code block, links |
| `wooxy-qa-front-matter.md` | File that starts with a YAML front matter block |
| `wooxy-qa-unicode.md` | Non-Latin text and emoji (UTF-8) |
| `sample-image.png` | Allowed image format still uploads (64x64 gradient) |
| `sample-document.pdf` | Allowed document format still uploads (one page of text) |
| `sample-table.xlsx` | Allowed spreadsheet format still uploads (3x3 table) |
| `sample-photo.jpg`, `.jpe`, `.jpeg` | JPEG image (64x64), same picture with three extensions |
| `sample-bitmap.bmp` | BMP image (64x64) |
| `sample-graphic.gif` | GIF image (64x64) |
| `sample-picture.webp` | WebP image (64x64) |
| `sample-notes.txt` | Plain text |
| `sample-data.csv` | CSV table (3 rows) |
| `sample-archive.zip` | ZIP archive with `sample-notes.txt` |
| `sample-archive.rar` | Empty RAR archive |
| `sample-letter.doc`, `sample-letter.docx` | Word documents with one paragraph |
| `sample-sheet-placeholder.xls` | Plain text with a .xls extension, not a real Excel file |
| `sample-slides-placeholder.ppt` | Plain text with a .ppt extension, not a real PowerPoint file |
| `sample-deck-placeholder.pptx` | Plain text with a .pptx extension, not a real PowerPoint file |
| `forbidden-format.exe` | Forbidden extension is rejected. Plain text, not a program |
| `forbidden-format.html` | Forbidden extension is rejected. Static HTML, no scripts |

Each Markdown file ends with a unique marker line, so it is easy to confirm
that the whole file was uploaded.

Placeholder files only check how an upload link with that extension is handled;
the service stores the link and does not read the file.
