# OPTYN
Single-file HTML toolbox with 13 PDF tools that run locally in your browser. No uploads, no server.
I got tired of uploading personal PDFs to random free converter sites just to merge two files or add page numbers. optyn puts the everyday PDF tools I actually use into a single HTML file that runs right in the browser.

Everything happens locally on your machine. Your files aren't sent to any server.

## What's inside

It opens on a hub screen where you can search or filter by category, then pick a tool. There are 13 of them:

- Organize, split, and rotate pages (reorder, delete, or pull out just the ones you need)
- Merge multiple PDFs into one file
- N-up layouts (fit multiple pages onto one sheet, like two-up)
- Borders and margins
- Page numbers
- Add watermarks
- Clarity and size adjustments (re-renders pages through a canvas to sharpen or compress them)
- Annotate (draw freehand, add overlay text, or cover old text and type over it)
- Images to PDF (PNG, JPEG, and other formats your browser supports)
- PDF to images
- Text to PDF
- Extract text from normal text-based PDFs
- Edit metadata and resize pages

## How to use it

1. Download `optyn.html` and open it in any modern browser.
2. Pick a tool from the hub. Each tool has a collapsible "How it works" note if you need a quick rundown.
3. If you just want to try things out without grabbing one of your own files, hit *Load Sample PDF*.

Whatever PDF you load carries over when you switch between tools, so you don't have to keep picking it again.

The base file loads `pdf-lib` and `pdf.js` over the network when you open it. If you want a copy that works completely offline with zero network requests, click **Export 100% Offline HTML** in the top bar and save the bundled file it generates.

## What it doesn't do

I left out anything that gets messy or needs a server to run properly:

- No Word, Excel, or PowerPoint conversions either way. Preserving real Office layouts usually takes desktop software like LibreOffice rather than browser scripts.
- No OCR for scanned documents. Text extraction only reads text that's already embedded in the PDF, and tables or multi-column pages can come out slightly out of order.
- No true text reflow editing. You can cover existing text and type over it, not rewrite a line and have the rest of the paragraph shift automatically.
- No watermark removal or AI background removal, since those either leave smudges or need large model weights and a local server.
- Really large or image-heavy PDFs can slow down your tab or run into browser memory limits, depending on your device.

## Built with

Plain HTML, CSS, and JavaScript, plus `pdf-lib` for editing and building PDFs and `pdf.js` for rendering pages and reading text. No frameworks and no build step. It uses a pure black (`#000000`) dark theme.
