# TeXPad — Minimal LaTeX Editor & PDF Compiler

A single-file, responsive, Overleaf-like LaTeX editor and PDF compiler built as a standalone `index.html` with zero build step and zero backend.

## Features
- **Direct Browser Compilation:** Compiles LaTeX via `POST https://latex.ytotech.com/builds/sync` (with customizable endpoint in Settings) supporting `pdflatex`, `xelatex`, and `lualatex`.
- **Long-Document Reliability:** Manual compile only (`Ctrl+S` / `Ctrl+Enter` / `Cmd+S` / `Cmd+Enter`), 120-second `AbortController` timeout, live elapsed timer, cancel button, HTTP `429` `Retry-After` handling, and non-destructive error handling.
- **CodeMirror 5 Editor:** `stex` LaTeX syntax highlighting, line numbers, bracket matching, active line highlighting, search/replace, word-wrap toggle, and 500ms debounced `localStorage` auto-save.
- **PDF.js Canvas Viewer:** Crisp Retina/HiDPI `<canvas>` rendering, scroll-position preservation across recompiles, zoom & fit-width controls, live page indicator, and custom filename PDF download.
- **Error Log Drawer:** Clickable `!` and `l.<num>` diagnostics that jump straight to the offending line, plus full raw log toggle.
- **PC & iPad Responsive UI:** Light/Dark themes, draggable split pane on desktop, and a touch-friendly `Editor | PDF | Split` switcher on tablets/portrait screens.
- **Built-in Samples:** Includes a Math & Tables showcase and a 1,200+ line stress-test document generator.

## Usage
Open `index.html` directly in your browser or visit the GitHub Pages site once enabled.
https://lostlinus8-jpg.github.io/latex-compiler/
