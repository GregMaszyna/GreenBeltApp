# DC Time Study v2.3 — Garment Detrashing App + Carton Label Scanner

Mobile-first Progressive Web App (PWA) for the Six Sigma Green Belt Measure phase, featuring a 100% on-device hybrid carton label scanner.

## What's New in v2.3
- **Full Vendor scan (Code + Name):** The `Vendor` field now captures both the numerical vendor code and the vendor text name (e.g. `4511803 WING JET/LAURA ASHLEY`), instead of digits only.
- **Full text keyboard for manual edits:** Removed numeric-only restrictions on the `Vendor` input so spaces, slashes, and letters can be edited freely.
- **Cleaner Vendor crop & CSV column:** Trimmed the right edge of the Vendor scan zone (`x = 24%–76%`) to stay clear of the right-hand vertical barcode, and renamed the CSV column to `Vendor`.

## Deploy to GitHub Pages
1. Upload `index.html` and `sw.js` (or all 7 files from the ZIP) into the root of your GitHub repository.
2. Wait ~60 seconds for GitHub Pages to rebuild.
3. Hard-refresh until the top bar displays **DC TIME STUDY v2.3**.
