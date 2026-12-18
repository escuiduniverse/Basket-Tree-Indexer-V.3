# Basket Indexer — v3 (Python Static Tree Generator)

Version 3 of the Basket Indexer series (`escuiduniverse/basket-indexer-3`), moving from browser-side scanning to a Python CLI generator that writes a standalone `index.html` file.

## What's New vs. v2
- **Python CLI generator:** Uses `os.scandir` and `pathlib` to scan a target folder (or the current working directory) and write `index.html`
- **Permission handling:** Gracefully marks unreadable directories with a `NO ACCESS` badge instead of crashing
- **Symlink safety:** Uses `follow_symlinks=False` when classifying folders and files
- **Output exclusion:** Skips `index.html` during scanning so the generated file doesn't list itself

## How to Use
1. You must have a python installed in your machine that's it.
2. Run it on your current folder:
   ```bash
   python index.py

Or pass a specific target folder:
python index.py "C:\path\to\folder"

Then open the generated index.html inside that folder to browse the expandable tree.

### How Version 3 Works

* **CLI Entry (`main`)**
  * Reads `sys.argv[1]` as the target directory (defaulting to `Path.cwd()`), resolves it, sets `output_file = target / "index.html"`, calls `render_dir`, and writes UTF-8 HTML with `HTML_HEAD` and `HTML_TAIL`[cite: 4].
* **Recursive Scanner (`render_dir`)**
  * Uses `os.scandir` inside a `try`/`except PermissionError` block so locked folders render a `NO ACCESS` badge instead of aborting the run[cite: 4].
  * Filters and case-insensitively sorts subdirectories first, then files (excluding `skip_name`, which defaults to `index.html`)[cite: 4].
  * Sets `follow_symlinks=False` when checking `is_dir` and `is_file`, and escapes names and extensions with `html.escape`[cite: 4].
* **Embedded Stylesheet (`HTML_HEAD`)**
  * Carries over the `<details>`/`<summary>` tree and `+`/`-` toggles from v1–v2, with `.ext` styled via `margin-left: 6px` instead of a `.file-item` wrapper[cite: 2, 3, 4].

### Quick Caveats Before You Use It
* **Overwrites `index.html`:** Running it against a folder that already has an `index.html` (like a website or repo root) replaces that file—keep that in mind.
* **Re-runs & self-listing:** On the first run `index.html` doesn't exist yet so it's omitted; on a second run `skip_name` keeps it out of the tree, though if you pass a custom output name later you'd want `skip_name` to match.
