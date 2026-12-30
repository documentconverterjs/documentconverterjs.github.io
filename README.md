# Document Converter

Document Converter is a single-file web app that converts spreadsheets and Word documents in your browser. You can:

- convert Excel spreadsheets (XLSX) to Word (DOCX), JSON or PDF
- convert Word documents (DOCX) to Excel (XLSX), JSON or PDF
- preview the content before converting
- download a result again during the same session

Your files are processed entirely on your device and are never uploaded.

## Demo

🌐 **Live demo:** [documentconverterjs.github.io](https://documentconverterjs.github.io)

📊 **Try it instantly:** Open the app and select **Try sample spreadsheet**. Choose **PDF** under **Convert to**, then select **Convert to PDF**. To see the other direction, select **Try sample document** and convert it to **XLSX**.

## Features

### 📊 Visual Elements

- **Animated background** with soft color blobs, a fading grid and frosted-glass cards.
- **Light and dark themes**, switched with the sun/moon button in the header.
- **Drop zone** with an animated upload icon and the supported file types listed below it.
- **File card** for the loaded file:
  - a colored file-type icon, the file name, size and load time
  - live statistics: sheets, rows, columns and filled cells for spreadsheets; headings, paragraphs, lists, tables and words for documents
  - an animated conversion flow, for example **XLSX → PDF**
- **Format cards** with a colored icon for each output format. The selected one is highlighted with a check mark.
- **Spreadsheet preview** with:
  - one tab per sheet
  - column letters (A, B, C…) and row numbers
  - a sticky header and the header row highlighted
- **Document preview** that shows the parsed document like a page, with headings, formatted text, links, nested lists and tables.
- **Conversion history** with source and target badges, file size and relative time ("5 min ago").
- **Toast messages** for success, warnings and errors.

### 🎮 Interactive Features

**Load**
- Drag and drop a file onto the drop zone or anywhere on the page, or select **Browse files**.
- Supported inputs: `.xlsx`, `.xls`, `.csv` and `.ods` (spreadsheets) and `.docx` (documents).
- Two built-in samples: a sales spreadsheet with three sheets and a project proposal document.
- Files larger than 50 MB show a warning that processing may take a while.

**Convert**

| Source | Available targets |
|--------|-------------------|
| Spreadsheet (XLSX, XLS, CSV, ODS) | DOCX, JSON, PDF |
| Word document (DOCX) | XLSX, JSON, PDF |

- Only the targets that make sense for the loaded file are offered.
- The app remembers your chosen target separately for spreadsheets and for documents.
- The button label changes to match the target, for example **Convert to DOCX**. While the file is created it shows a spinner.

**Options**

The options panel shows only the settings that apply to the selected target:

| Option | Applies to | Effect |
|--------|------------|--------|
| Include title | PDF, DOCX | Adds the file name as a title and a "Converted from…" line |
| First row is header | PDF, DOCX | Styles the first table row as a colored header |
| Orientation | PDF, DOCX | Auto, Portrait or Landscape. Auto switches to landscape for tables with more than 7 columns |
| Font size | PDF, DOCX | 7–14 pt (default 10 pt). Wide tables are scaled down automatically |
| First row as keys | JSON | Turns each row into an object with the first row as property names |
| Pretty print | JSON | Indents the JSON output |
| Detect numbers | JSON, XLSX | Turns number text such as `"42"` into the number `42` |
| Add text sheet | XLSX | Adds a "Text" sheet listing all headings, paragraphs and list items |

**History**
- Each conversion is logged with its file name, formats, size and time.
- **Download again** is available for files created in the current session.
- **Clear** removes the whole history.

**Remove:** the ✕ button on the file card unloads the current file.

### 💾 State Persistence

All data is kept in the browser's local storage:

| Key | Contents |
|-----|----------|
| `documentConverter.settings` | Theme, chosen target per source type, all options |
| `documentConverter.history` | The last 25 conversions |
| `documentConverter.lastDoc` | The last loaded file in parsed form, up to about 2.5 MB |
| `documentConverter.ui` | The active sheet tab in the preview |

- Settings are saved as soon as you change them.
- After a reload, the last file is restored and marked "↺ Restored from your previous session", so you can convert it again without loading it.
- Data from the app's earlier name (`docshift.*` keys) is moved over automatically on first start.

### 📱 Responsive Design

- **Desktop:** two columns. The file and preview are on the left; the formats, options, convert button and history are on the right.
- **Tablet and narrow windows (under 960 px):** one column in a workflow order: upload, file, convert options, preview, history.
- **Phones (under 560 px):**
  - a compact header with the subtitle hidden
  - tighter cards and a smaller drop zone
  - shorter format cards without descriptions
  - full-width toast messages
  - smaller preview areas
- Wide tables and sheet tabs scroll sideways inside their own area, so the page never scrolls horizontally.

### ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Enter` / `Space` | Open the file picker when the drop zone is focused |

All buttons, format cards, toggles and sheet tabs can be reached with standard keyboard navigation (`Tab`, `Enter`, `Space`).

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/documentconverterjs/documentconverterjs.github.io.git
   ```
2. Open `index.html` in your browser.

You don't need a build step, a package install or a server. Everything is in a single HTML file, including the favicon. The app also works when opened directly from your computer (`file://`).

The conversion libraries load from CDNs, so the app needs an internet connection the first time. If a library can't be loaded, the app shows a clear message naming it.

## Usage

1. Drop a spreadsheet or Word document onto the drop zone, or select **Browse files**.
2. Check the statistics and the preview.
3. Under **Convert to**, choose the output format.
4. Adjust the options, for example the orientation or JSON keys.
5. Select **Convert to …**. The file downloads with the original name and the new extension, for example `report.xlsx` → `report.pdf`.
6. Use **Recent conversions** to download a result again during the same session.

### Conversion Details

**Spreadsheet → DOCX / PDF**
- Each sheet becomes a heading with its name, followed by a table.
- Empty sheets are marked "(empty sheet)".
- Trailing empty rows and columns are removed.

**Word document → XLSX**
- Each Word table becomes its own sheet (`Table 1`, `Table 2`, …).
- The optional **Text** sheet lists the type, level and text of every heading, paragraph and list item. It is always added if the document has no tables.
- Column widths are set to fit the content, up to 60 characters.
- Table sheets get filter buttons on the header row.

**Any source → JSON**

| Source | Structure |
|--------|-----------|
| Spreadsheet | `meta` plus `sheets[]`, each with `name`, `rowCount`, `columnCount`, `headers` and `data` |
| Word document | `meta` plus `content[]`, a list of headings, paragraphs, lists and tables. Paragraphs with bold, italic, underline or links also keep their formatted parts (`runs`) |

The `meta` block contains the source file name, the source type, the conversion time and the generator (`Document Converter`). Empty column names become `column_1`, `column_2` and so on. Duplicate names get a suffix (`Name_2`).

### Generated PDF

| Part | Value |
|------|-------|
| Page | A4, portrait or landscape |
| Title block | File name, "Converted from…" line with date, colored divider |
| Text | Headings 1–6, bold, italic, underline, clickable links |
| Lists | Bullet and numbered lists, including nested levels |
| Tables | Colored header row repeated on every page, striped rows, rows are not split across pages |
| Footer | Page numbers (`1 / 3`) |
| Font | Roboto, with Cyrillic and Greek support |
| Metadata | Title and creator (`Document Converter`) |

### Generated DOCX

| Part | Value |
|------|-------|
| Page | A4, portrait or landscape |
| Styles | Real Word styles: Title and Heading 1–6, Calibri as the default font |
| Lists | Bullets, and numbered lists that restart for each list (1. / a. / 1. by level) |
| Tables | Colored header row marked to repeat on each page, striped rows, columns of equal width |
| Links | Clickable links, blue and underlined |

## Limitations

- **Images are dropped.** Pictures in Word documents are not included in any output.
- **Formatting is partly lost:**
  - Cell colors, fonts, borders and number formats from spreadsheets are not kept. Values are exported as they appear in the cell.
  - Formulas are exported as their calculated values.
  - Text formatting inside Word tables is exported as plain text.
- **Merged cells:** horizontally merged cells are filled with empty cells. Vertically merged cells are not reproduced.
- **Not read:** text in headers, footers and text boxes of Word documents.
- **Legacy `.doc` files are not supported.** Save them as `.docx` first.
- **Number detection** only recognizes plain numbers such as `42` or `-3.5`. Thousands separators and decimal commas (`1.234,50`) stay as text.
- **Large files:** very large spreadsheets can make PDF creation slow. The preview shows at most 200 rows and 50 columns per sheet, but the full data is always converted.
- **Storage limits:** files larger than about 2.5 MB in parsed form are not restored after a reload. **Download again** works only until the page is closed.
- **Internet required** to load the libraries from the CDNs.

## Technologies

- **HTML5 and inline SVG** for the layout, file-type icons, logo and favicon
- **CSS Grid, Flexbox, media queries, custom properties, `color-mix()` and `backdrop-filter`** for the glass look, themes and responsive layouts
- **Vanilla JavaScript** for the interface, parsing and conversions
- **[SheetJS](https://sheetjs.com/) 0.18.5** (via cdnjs) for reading spreadsheets and writing XLSX files
- **[Mammoth.js](https://github.com/mwilliamson/mammoth.js) 1.6.0** (via cdnjs) for reading DOCX files
- **[docx](https://docx.js.org/) 7.8.2** (via unpkg) for creating Word documents
- **[pdfmake](https://pdfmake.github.io/docs/) 0.2.7** (via cdnjs) for creating PDFs, with the bundled Roboto fonts
- **DOMParser** for turning the Mammoth output into headings, paragraphs, lists and tables
- **Local Storage, Blob and File APIs** for saving data, downloads and drag and drop

## License

MIT
