# HarborPress Publisher

A visual, block-based newsletter and email builder that runs entirely in
your browser — no server, no account, no dependency. Open the file, build
your issue, export clean HTML ready to send.

Part of the [HarborPress](https://harborpress.net) toolkit.

## What it does

- Drag-and-drop style block editor: opening notes, feature stories,
  photo layouts, quotes, donate/volunteer/subscribe CTAs, footers, and more.
- Live preview as you build.
- Exports email-client-safe HTML (table-based layout, inline styles).
- Save/load projects as local JSON files — no account or cloud storage needed.
- "Save as Default" lets you persist your organization's branding
  (logo, colors, links, social icons) across sessions, so new documents
  and new blocks start pre-filled with your own details instead of blank
  fields every time.
- Autosaves your current draft locally, with a restore prompt if you
  accidentally close the tab.

## Quick start

1. Download `index.html` (or `hbpublisher.html`; the two files are identical —
   `index.html` lets the app be served directly from a web root or GitHub Pages).
2. Open it in any modern browser — that's it, no installation.
3. Fill in your organization's branding once, click **Save as Default**.
4. Build your issue using the block toolbox, then **Export** for a
   ready-to-send HTML file.

This pairs naturally with [HarborPress CRM](https://github.com/ardea-apps/harborpress-crm)'s
sender, which reads an exported HTML file from a Google Drive folder to
send as a newsletter — but works completely standalone too.

## Status

Actively used, actively evolving. Issues and pull requests welcome.

## License

MIT — see [`LICENSE`](LICENSE).
