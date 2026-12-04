# Notes for Claude

## HTML emails (to copy from the browser and paste into Outlook)

- Deliver one self-contained `.html` file, nothing else: no separate images or PNG previews to send alongside.
- Lay it out as a single fixed-width table (about 620 px, `width="620"` plus `style="width:465pt"`) with `align="center"` and `margin:0 auto`.
- Never wrap it in a `width="100%"` table, `<center>` or `<div align="center">`: Outlook turns the 100% width into the browser's width on paste, and the email lands far to the right. Inner tables get fixed widths too.
- Inline styles only, table layout, `'Segoe UI',Calibri,Arial` fonts, no external images. Images and GIFs go inside the file as `data:` URIs.
- No light text on dark backgrounds in HTML: Outlook's dark mode recolours dark fills, and pasting while dark mode is on turns white text into "automatic" (black in light mode). Keep every text cell light-backed with dark text; a dark branded header or footer is drawn as an image (rendered at 2× and embedded).
- Keep the text short: what the reader needs to know, not every detail.
- Never copy wording or content from sample emails the user shares (for example the Quality team's); use them for format only.
