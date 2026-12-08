# HarborPress Publisher

**Current version: 2.1.6**

A visual, block-based newsletter and email builder that runs entirely in
your browser — no server, no account, no dependency. Open the file, build
your issue, export clean HTML ready to send or save a PDF.

Part of the [HarborPress](https://harborpress.net) toolkit.

## What it does

- Visual block editor with block reordering: opening notes, feature stories,
  photo layouts, quotes, donate/volunteer/subscribe CTAs, footers, and more.
- Independent Headline block for emails and newsletters, with configurable
  font size, weight, color, alignment, and vertical spacing.
- Live preview as you build.
- Exports email-client-safe HTML (table-based layout, inline styles).
- Exports newsletters and emails to PDF using the browser’s native print dialog.
- Save/load projects as local JSON files — no account or cloud storage needed.
- "Save as Default" lets you persist your organization's branding
  (header images, organization details, links, social icons) across sessions, so new documents
  and new blocks start pre-filled with your own details instead of blank
  fields every time.
- Autosaves your current draft locally, with a restore prompt if you
  accidentally close the tab.

## Quick start

1. Download `index.html` (or `harborpress_v2_1_6.html`; the two files are identical —
   `index.html` lets the app be served directly from a web root or GitHub Pages).
2. Open it in any modern browser — that's it, no installation.
3. Fill in your organization's branding once, click **Save as Default**.
4. Build your issue using the block toolbox, then **Export HTML** for a
   ready-to-send HTML file, or **Export PDF** for a PDF copy.

This pairs naturally with [HarborPress CRM](https://github.com/ardea-apps/harborpress-crm)'s
sender, which reads an exported HTML file from a Google Drive folder to
send as a newsletter — but works completely standalone too.

## PDF export

1. Click **Export PDF** in the main toolbar or Live Preview toolbar.
2. In the browser print dialog, choose **Save as PDF**.
3. Use US Letter (the default), disable browser headers and footers, and
   enable background graphics if needed to preserve branding.
4. Review the preview and save the PDF.

PDF generation uses the browser, with no external PDF service or library.
Remote images still require network access. Pagination and rendering can
vary by browser and print settings.

## Headline block

Add a **Headline** from the block toolbox in either Email or Newsletter mode.
Move it to the desired position and edit its text and formatting. Defaults
are 24 px, bold, dark blue (`#06324A`), left-aligned, with 12 px above
and 8 px below.

## Release notes — v2.1.6

- Added an independent, configurable Headline block for both publication types.
- Retained existing project compatibility, organization defaults, autosave,
  and PDF export.
- Image hosting remains URL-based; automatic image uploading is not included.

## Release notes — v2.1.5

- Added PDF export for both publication types.
- Replaced Sunset Park-specific automatic filenames with generic names.
- Retained existing JSON project compatibility and local organization defaults.

## Status

Actively used, actively evolving. Issues and pull requests welcome.

## License

MIT — see [`LICENSE`](LICENSE).
