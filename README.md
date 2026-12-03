# Annual Release of Holdback

A single-page guide to Ontario's mandatory annual release of holdback under the *Construction Act*: whether it applies to a contract, and how it will work on a project. There's no build step; it's static files.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The whole app (markup, styles and script) |
| `vendor/` | jsPDF 2.5.1 and jsPDF-AutoTable 3.8.2, used only for the PDF downloads (MIT licences included) |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` | Browser and home-screen icons |
| `og-image.png` | Link preview image for email, LinkedIn and messaging apps |
| `_headers` | Cloudflare Pages caching and security headers (ignored by GitHub Pages) |

## Deploy

**Cloudflare Pages:** connect the repository, leave the build command empty and set the output directory to `/` (or the folder holding `index.html`).

**GitHub Pages:** Settings → Pages → deploy from the branch and folder holding `index.html`.

## Notes

- Headings and body text load from Google Fonts. If you'd rather not call Google, remove the three `fonts.googleapis.com` / `fonts.gstatic.com` lines from the `<head>`; the page falls back to system fonts.
- The PDF tools load from `vendor/` first and fall back to cdnjs.
- The last project a visitor entered is kept in their own browser (localStorage) only. Nothing is sent to a server.
- For an absolute link-preview image, change `og:image` in `index.html` to the full URL once the site has a domain (some platforms require it).
