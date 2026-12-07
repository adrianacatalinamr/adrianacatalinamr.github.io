# Agreyeye

Portfolio site of Adriana Catalina. Plain static HTML: no build step, no dependencies.

- `index.html` is the whole site (pages are switched with the URL hash, e.g. `#ayni`, `#cv`)
- Image, video and PDF folders sit next to it and are referenced with relative paths
- Fonts load from Google Fonts

## Publish with GitHub Pages
1. Push everything in this folder to the root of a GitHub repository.
2. Repository **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, Folder = `/ (root)`.
3. After a minute the site is live at `https://<username>.github.io/<repo>/` (or `https://<username>.github.io/` if the repo is named `<username>.github.io`).
