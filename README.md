# Pega 26 · Live Demo Flyers

A static page that shows three demo flyers. Two open a YouTube video and one opens an external link. The page is hosted on GitHub Pages.

## 1. Content
All links are set in the `window.SITE` block at the top of `index.html`:

- `formUrl`: the Microsoft Forms link
- `flyers[0..1].action.url`: the YouTube demo videos
- `flyers[2].action.url`: `fec/`, the FEC Command Center portal. It lives in `fec/index.html` and opens in a new tab.

The flyer images in `assets/` were rendered from the PDFs. To add a logo, put it at `assets/logo.png`; without one, the page shows a text wordmark.

Upload the YouTube videos as **Unlisted** and make sure **Allow embedding** is on (YouTube Studio → video → Show more).

## 2. Publish on GitHub Pages
1. Create a repository and upload every file in this folder, including `.nojekyll`.
2. Go to Settings → Pages → Source and choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. After about a minute the site is live at `https://<user>.github.io/<repo>/`.

## 3. QR code for the booth
Point the QR code at `https://<user>.github.io/<repo>/#in`. That address goes straight to the Microsoft Form.
