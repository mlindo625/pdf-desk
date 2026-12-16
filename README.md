# PDF Desk

A private PDF viewer and editor that runs entirely in your browser. Your files are never uploaded.

- View, zoom, search and select text
- Highlight, draw, add text and place signatures
- Fill in forms (values are written onto the page when you save)
- Reorder, rotate, delete, add blank pages, merge and split
- Convert pictures (JPG, PNG, GIF, WebP, BMP, SVG), Word files (.docx), text files and web pages to PDF

## Converting files to PDF
Click **Convert to PDF** and pick one or more files, or just open or drop them. A converted file opens so you can check it, then **Save as PDF** saves it. With several files you can make one combined PDF or a separate PDF for each.

Once PDF Desk is installed, you can also right-click a picture, Word or text file in File Explorer and choose **Open with**, then **PDF Desk**. The first time, Windows or the browser may ask you to allow it.

What converts well, and what doesn't:
- Pictures and text files convert cleanly. Text in converted text files can be searched and copied.
- Word files are laid out in the browser and saved as page images, so they look close to Word but not always exact, and their text can't be searched or copied. For an exact copy, use Word's own File, Save As, PDF.
- Older .doc files, Excel, PowerPoint and iPhone HEIC photos can't be converted here yet.

## Saving
In Chrome and Edge, **Save PDF**, **Save as PDF**, **Extract** and Ctrl+S open a save window so you pick the folder and file name. It opens in the last folder you used. For **Separate PDFs** you pick a folder once and each PDF goes there; a file that's already there is never replaced. Browsers without a save window (Safari, Firefox) save to Downloads.

## Install as an app
Open the site in Chrome or Edge and choose **Install** in the address bar (or Menu, then "Install PDF Desk").
On iPhone/iPad use Safari, Share, **Add to Home Screen**. Once installed it works offline.

## Notes
- Password-protected PDFs are not supported yet.
- Saved forms are flattened, so fields are no longer editable in the saved copy.
- Libraries bundled in `vendor/`: [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0), [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT), [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) (Apache-2.0), [JSZip](https://github.com/Stuk/jszip) (MIT) and [html2canvas](https://github.com/niklasvh/html2canvas) (MIT).
