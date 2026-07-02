# Offline / USB backup

`rational_impression_presentation.html` is a **fully self-contained** copy of the
talk — all images, CSS and JavaScript are embedded in this single file. Copy just
this one file to the USB stick; double-click it to open in any browser, no internet
and no other files needed.

Note: the live chalkboard/drawing tool is disabled in this standalone file (the
plugin can't be embedded). The online version at `../docs/index.html` keeps it.

## Making a PDF (backup of the backup)

reveal.js decks export to PDF through the browser's print dialog:

1. Open the deck in **Chrome, Chromium, Brave, or Edge** (Safari/Firefox won't lay
   out the slides correctly).
   - Easiest: open `rational_impression_presentation.html` and append `?print-pdf`
     to the address bar URL, then press Enter, e.g.
     `file:///.../offline/rational_impression_presentation.html?print-pdf`
2. Open the print dialog (Cmd+P).
3. Destination: **Save as PDF**. Layout: **Landscape**. Margins: **None**.
   Enable **Background graphics**.
4. Save.

Each slide becomes one page. (Incremental/fragment builds are flattened to their
final state.)
