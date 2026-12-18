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
