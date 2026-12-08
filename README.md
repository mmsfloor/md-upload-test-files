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
| `forbidden-format.exe` | Forbidden extension is rejected. Plain text, not a program |
| `forbidden-format.html` | Forbidden extension is rejected. Static HTML, no scripts |

Each Markdown file ends with a unique marker line, so it is easy to confirm
that the whole file was uploaded.
