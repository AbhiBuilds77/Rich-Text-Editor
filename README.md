# 📝 Rich Text Editor

A lightweight, browser-based rich text editor built with vanilla HTML, CSS, and JavaScript — no frameworks, no dependencies (except optional PDF export).

---

## 📁 Project Structure

```
rich-text-editor/
├── index.html      # Main HTML structure & toolbar layout
├── style.css       # Styling using nested CSS
└── script.js       # Editor logic and event handling
```

---

## ✨ Features

| Feature | Description |
|---|---|
| **Text Formatting** | Bold, Italic, Underline, Strikethrough |
| **Headings** | H1 through H6 via Format dropdown |
| **Font Size** | 6 size options (Extra Small → Big) |
| **Text Color** | Custom foreground color picker |
| **Highlight** | Custom background/highlight color picker |
| **Alignment** | Left, Center, Right, Justify |
| **Lists** | Ordered and Unordered lists |
| **Links** | Insert and remove hyperlinks |
| **Undo / Redo** | One-click history navigation |
| **View HTML Source** | Toggle raw HTML view of the document |
| **Export as TXT** | Download plain text version of the content |
| **Export as PDF** | Save the document as a PDF using html2pdf.js |
| **New File** | Clear the editor and reset the file name |

---

## 🚀 Getting Started

No build tools or installation needed.

1. Clone or download this repository.
2. Open `index.html` in any modern browser.
3. Start typing!

```bash
git clone https://github.com/your-username/rich-text-editor.git
cd rich-text-editor
open index.html   # or just double-click it
```

---

## 🛠️ How It Works

### `index.html`
Defines the toolbar UI (dropdowns, color pickers, format buttons) and the `contenteditable` editor div (`#content`). Loads external fonts (Google Fonts), Font Awesome icons, and the html2pdf.js library via CDN.

### `style.css`
Uses modern nested CSS for scoped component styling. The layout is centered with a card-style container. Interactive elements highlight with a blue (`#4a90e2`) border on hover/focus. The editor area (`#content`) has a fixed height with scrolling.

### `script.js`

| Function | Purpose |
|---|---|
| `formatDoc(cmd, value)` | Wrapper around `document.execCommand()` for all formatting actions |
| `handleAddLink()` | Prompts for a URL and inserts an anchor tag at the selection |
| `handleFileExport(value)` | Handles New File, Save as TXT, and Save as PDF actions |
| `showCode` toggle | Switches between rendered HTML view and raw HTML source view |
| Anchor `mouseenter` listener | Makes links open in a new tab on hover; temporarily disables `contenteditable` so links are clickable |

---

## 📦 External Dependencies

| Library | Purpose | Loaded Via |
|---|---|---|
| [Google Fonts](https://fonts.google.com/) | Poppins, Montserrat, Playfair Display | CDN |
| [Font Awesome 7](https://fontawesome.com/) | Toolbar icons | CDN |
| [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) | PDF export | CDN |

> ⚠️ All dependencies are loaded from CDN. An internet connection is required for icons, fonts, and PDF export to work correctly.

---

## 🔧 Customization

**Change editor height:**
In `style.css`, update the `#content` block:
```css
#content {
    height: 60vh; /* change to desired height */
}
```

**Add a new toolbar button:**
In `index.html`, add a button to `.btn-toolbar`:
```html
<button onclick="formatDoc('superscript')">
    <i class="fa-solid fa-superscript"></i>
</button>
```

**Change default font:**
In `style.css`, update the `font-family` in the `*` selector to any loaded Google Font.

---

## ⚠️ Known Limitations

- Uses the deprecated `document.execCommand()` API — still supported in all major browsers but may be removed in future versions.
- PDF export styling may differ slightly from the on-screen view.
- The HTML source toggle (`</> `) sets `contenteditable="false"`, so editing is disabled while viewing source.
- Link clicking works only on hover (by temporarily disabling `contenteditable`); links cannot be opened while in edit mode.

---

## 🌐 Browser Support

Works in all modern browsers (Chrome, Firefox, Edge, Safari). Internet Explorer is not supported.

---

## 📄 License

MIT License — free to use, modify, and distribute.
