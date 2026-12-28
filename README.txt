# SketchPro starter package

## Files
- index.html, style.css, script.js: complete application source
- manifest.json, sw.js, icon-house.svg: installability and offline shell
- QVR FINAL.xlsx: supplied valuation workbook template

## Run and publish
1. Keep all files in the same folder. Do not rename `QVR FINAL.xlsx`.
2. Upload the folder contents to a GitHub repository and enable GitHub Pages (main branch / root).
3. Open the HTTPS Pages URL in Chrome on Android. Use the browser menu > Install app / Add to Home screen.
4. The Excel and PDF export libraries are loaded from CDNs, so first use of exports requires internet access. The app shell and saved drafts are cached locally.

## Important implementation note
The current sketch engine stores measured line segments and calculates polygon area when a boundary is drawn as a closed sequence. For accurate area, draw the wall segments in order and close the outline back to the starting point. Semicircles are represented in the sketch. Veranda linework is dotted and uses the selected 0.3 / 0.5 / 0.9 factor. Review all calculated areas before using them in a professional valuation.

Local records are stored in the browser on the device. They are not automatically synchronized between phones. Use Backup and Restore to move records between devices.
