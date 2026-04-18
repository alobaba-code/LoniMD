# LoniMD - User Manual

### Version 0.003-4

* * *

## Tabe of Contents

1.  [Introduction](#1-introduction)
2.  [Getting Started](#2-getting-started)
3.  [Interface Overview](#3-interface-overview)
4.  [Fioe Management](#4-file-management)
5.  [Writing Markdown](#5-writing-markdown)
6.  [The Toolbar](#6-the-toolbar)
7.  [Editing in the Preview Pane](#7-editing-in-the-preview-pane)
8.  [Find & Replace](#8-find--replace)
9.  [Dark Mode](#9-dark-mode)
10.  [Autosave](#10-autosave)
11.  [Exporting](#11-exporting)
12.  [Help Panel](#12-help-panel)
13.  [Keyboard Shortcut Reference](#13-keyboard-shortcut-reference)
14.  [Markdown Quick Reference](#14-markdown-quick-reference)

* * *

## 1\. Introduction

**LonAI's MD Editor** is a self-contained markdown editor that lives in a single `.html` file. No installation, no server, no account. Open it in any modern browser and start writing.

It combines two editing modes in one window:

-   A **raw markdown editor** — precise, syntax-aware, keyboard-driven
-   A **live WYSIWYG preview** — editable like a Word document, syncing back to markdown in real time

The file is fully portable. Copy it to a USB drive, email it, drop it in a shared folder — it always works.

* * *

## 2\. Getting Started

1.  Open `LoniMD` in any modern browser (Chrome, Edge, Firefox, Safari)
2.  The editor opens in **Split view** with a sample document loaded
3.  Click in the left pane to edit markdown, or click in the right pane to edit visually
4.  Use **File → Open** to load your own `.md` or `.txt` file
5.  Use **File → Save** (`Ctrl+S`) to save your work back to the original file

> **Browser note:** Save, Save As, and Export use the browser's native **File System Access API** when available (Chrome, Edge). Firefox and Safari fall back to a download dialog. All other features work identically in all browsers.

* * *

## 3\. Interface Overview

```php-template
┌────────-----─────────────────────────────────────────────────────┐
│  LonMD       File  Edit  Insert  View  Format │  ← Menu Bar |
├─────────────-----────────────────────────────────────────────────┤
│  [Para▾] B I S U ▓ | ⁃ 1. ☐ | " </> ``` — | ⛓ 🖼 ⊞ | ⇤ ⇥  │  ← Toolbar
├──────────────────--─────────┬───────────────────---──────────────┤
│                           │                                 │
│   MARKDOWN EDITOR         │   LIVE PREVIEW                  │
│   (raw text)              │   (rendered, editable)          │
│                           │                                 │
│                           │                                 │
├────────────--───────────────┴─────────────---────────────────────┤
│  Ln 1, Col 1  |  0 words  |  0 chars  |  0 lines    Split   │  ← Status Bar
└───────────────────────────────────────-----──────────────────────┘
```

### Menu Bar

The top strip contains the app name and version, five menus (File, Edit, Insert, View, Format), the current filename, an unsaved-changes dot `●`, and the Help `?` button.

### Toolbar

A row of icon buttons for the most common formatting and insertion actions. Hover any button to see its tooltip and keyboard shortcut. Scrolls horizontally on narrow windows.

### Editor Pane (left)

A plain-text area where you write markdown syntax directly. Monospaced font, line numbers via the status bar, Tab/Shift+Tab for indenting.

### Preview Pane (right)

The rendered output of your markdown. **Fully editable** — click anywhere and type. Changes sync back to the markdown editor in real time. A green hint bar appears at the top of the pane while it is focused.

### Status Bar

Shows cursor position (line and column), word count, character count, line count, autosave state, active pane badge, and current view mode.

* * *

## 4\. File Management

### New File — `Ctrl+N`

Clears the editor and resets the filename to `untitled.md`. If there are unsaved changes, a confirmation prompt appears first.

### Open File — `Ctrl+O`

Opens the system file picker. Supports `.md`, `.markdown`, and `.txt` files. The file handle is retained so that **Save** can overwrite the file in place.

### Save — `Ctrl+S`

If the file was opened from disk (or previously saved with Save As), it **overwrites** the original file directly — no dialog appears. If the file has never been saved, it falls through to Save As automatically.

### Save As — `Ctrl+Shift+S`

Always opens the system save dialog, letting you choose a name and location. The chosen location becomes the new save target for subsequent `Ctrl+S` presses.

> **Fallback behaviour:** Browsers without the File System Access API (Firefox, Safari) will show an in-app filename dialog and download the file to the Downloads folder instead.

### Clear All

Found in the File menu. Wipes the editor content after a confirmation prompt. Cannot be undone.

* * *

## 5\. Writing Markdown

The left pane is a standard textarea. Write markdown syntax directly:

You type

Renders as

`# Heading`

Large heading

`**bold**`

**bold**

`*italic*`

*italic*

`~~strike~~`

strikethrough

`` `code` ``

`inline code`

`[text](url)`

hyperlink

`![alt](url)`

image

`> quote`

blockquote

`- item`

bullet list item

`1. item`

numbered list item

`- [ ] task`

task list item

`---`

horizontal rule

` ``` `

code block fence

The preview updates **on every keystroke**. There is no need to save or refresh to see the output.

### Tab behaviour

-   `Tab` inserts two spaces (indents)
-   `Shift+Tab` removes two spaces (outdents)

This applies to the current line regardless of cursor position within it.

* * *

## 6\. The Toolbar

The toolbar contains buttons grouped by function, separated by thin vertical dividers.

Group

Buttons

**Structure**

Heading level selector (Paragraph through H6)

**Inline format**

Bold, Italic, Strikethrough, Underline, Highlight

**Lists**

Bullet list, Ordered list, Task list

**Blocks**

Blockquote, Inline code, Code block, Horizontal rule

**Insert**

Link, Image, Table

**Indent**

Outdent, Indent

**History**

Undo, Redo

**Tools**

Find & Replace, Dark mode toggle

**View**

Word count, Edit / Split / Preview toggle

All toolbar buttons work in **both panes**. When the preview pane is active, formatting is applied using rich-text commands and the result is converted back to markdown.

* * *

## 7\. Editing in the Preview Pane

The preview pane is a live, editable rich-text surface. Click anywhere in it to begin editing visually.

**What you can do:**

-   Type and delete text normally
-   Use toolbar buttons (bold, italic, headings, lists, etc.)
-   Use keyboard shortcuts (`Ctrl+B`, `Ctrl+I`, etc.)
-   Insert links and images via the toolbar modals
-   Paste formatted content from other apps

**How sync works:**  
Every edit in the preview is immediately converted back to clean markdown using the Turndown library and written to the editor pane. The markdown editor updates in real time as you type in the preview.

**Limitations:**

-   Code syntax highlighting is re-applied only when switching to the markdown pane and back
-   Some very complex HTML pastes may lose fidelity in the markdown conversion
-   The preview pane uses browser rich-text editing, so Undo/Redo history is separate from the markdown editor's history

The **active pane badge** in the status bar reads `Preview` when the preview pane is focused, so you always know which pane is receiving keyboard input.

* * *

## 8\. Find & Replace

Open with `Ctrl+H` or the toolbar search button.

A floating bar appears over the top-right corner of the editor pane.

Control

Action

First input

Search term

Second input

Replacement text

`↑` button or `Shift+Enter`

Previous match

`↓` button or `Enter`

Next match

**Replace**

Replace current match

**All**

Replace all matches at once

`✕` or `Esc`

Close the bar

The match counter shows `n / total` as you navigate. Find & Replace operates on the markdown source, not the rendered preview.

* * *

## 9\. Dark Mode

Toggle dark mode from:

-   **View menu → Dark Mode**
-   The `☾` button in the toolbar
-   Keyboard shortcut `Ctrl+D`

Dark mode switches the entire interface — menubar, toolbar, both panes, modals, and the help panel — to a warm dark palette. The syntax highlighting theme for code blocks also switches automatically (GitHub Light ↔ GitHub Dark).

The preference is not persisted between sessions; dark mode resets to off when you reload the page.

* * *

## 10\. Autosave

Enable autosave from **File → Autosave (every 3 min)**.

A checkmark `✓` appears next to the menu item when active. The status bar shows a small `● Autosave` indicator.

**Behaviour:**

-   Every 3 minutes, if there are unsaved changes, the file is saved silently using the existing file handle
-   If the file has never been saved (no handle), the Save As dialog opens automatically to ask for a location
-   Autosave does nothing if there are no unsaved changes (the dot `●` is not showing)
-   Toggling autosave off cancels all pending saves

* * *

## 11\. Exporting

All export options are in the **File menu**.

### Export as HTML

Produces a self-contained `.html` file using the same fonts and typographic styles as the preview pane. Suitable for sharing, publishing to the web, or archiving.

### Export as DOCX

Produces a `.docx` Word-compatible document. The styling (headings, code blocks, tables, blockquotes) is preserved. Open it in Microsoft Word, LibreOffice, or Google Docs.

> Requires the `html-docx-js` library to be loaded. If the page was opened without an internet connection, retry after reconnecting.

### Print / PDF — `Ctrl+P`

Opens the browser's print dialog with a clean, formatted version of the document. Use "Save as PDF" in the print dialog to export a PDF.

For all export options, the system save-file dialog is used on supported browsers (Chrome, Edge). Other browsers will download the file automatically.

* * *

## 12\. Help Panel

Click the `?` button in the top-right corner of the menu bar.

Interaction

Result

**Hover** over `?`

Panel slides in to peek

**Move away**

Panel fades after 300 ms

**Click** `?`

Panel is pinned open (button turns green)

**Click** `✕` inside panel

Panel closes and unpins

**Press `Esc`**

Panel closes and unpins

**Hover over the panel itself**

Panel stays open while hovering

* * *

## 13\. Keyboard Shortcut Reference

Shortcuts are grouped by concept. Most shortcuts work in both the editor and preview panes.

### File Operations

Action

Shortcut

New file

`Ctrl + N`

Open file (system dialog)

`Ctrl + O`

Save (overwrite in place)

`Ctrl + S`

Save As (system dialog)

`Ctrl + Shift + S`

Print / Export PDF

`Ctrl + P`

### View & Layout

Action

Shortcut

Editor only

`Ctrl + 1`

Split view

`Ctrl + 2`

Preview only

`Ctrl + 3`

Toggle dark mode

`Ctrl + D`

Toggle fullscreen

`F11`

### Text Formatting

Action

Shortcut

Bold

`Ctrl + B`

Italic

`Ctrl + I`

Underline

`Ctrl + U`

Inline code

` Ctrl + `` ` \`\`

Insert link

`Ctrl + K`

Blockquote

`Ctrl + Q`

### Editing & Navigation

Action

Shortcut

Undo

`Ctrl + Z`

Redo

`Ctrl + Y`

Select all

`Ctrl + A`

Find & Replace

`Ctrl + H`

Next match (Find bar)

`Enter`

Previous match (Find bar)

`Shift + Enter`

Close find bar / modal / help

`Esc`

### Indentation

Action

Shortcut

Indent current line

`Tab`

Outdent current line

`Shift + Tab`

### Help

Action

Shortcut

Show / pin help panel

Click `?`

Dismiss help panel

`Esc` or click `✕`

* * *

## 14\. Markdown Quick Reference

### Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

### Inline Formatting

```markdown
**bold text**
*italic text*
~~strikethrough~~
`inline code`
<u>underline</u>
<mark>highlight</mark>
<sup>superscript</sup>
<sub>subscript</sub>
```

### Links & Images

```markdown
[Link text](https://example.com)
[Link with title](https://example.com "Tooltip")

![Image alt text](https://example.com/image.png)
![Image with title](https://example.com/image.png "Caption")
```

### Lists

```markdown
- Bullet item
- Another item
  - Nested item

1. First item
2. Second item
   1. Nested numbered

- [ ] Unchecked task
- [x] Completed task
```

### Blocks

````markdown
> This is a blockquote.
> It can span multiple lines.

---

    Indented code block (4 spaces)

```javascript
// Fenced code block with language hint
function hello(name) {
  return `Hello, ${name}!`;
}
````

### Tables

```markdown
| Column A | Column B | Column C |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
```

Left, center, and right alignment:

```markdown
| Left     |  Center  |    Right |
|:---------|:--------:|---------:|
| text     |  text    |     text |
```

* * *

*LonMD v0.003-4 — single-file, portable, no installation required.*