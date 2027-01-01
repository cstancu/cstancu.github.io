# Maintaining codrutstancu.com

Source for my personal website, published directly from the root of the `master` branch through GitHub Pages. The `.nojekyll` marker tells Pages to serve the static files without Jekyll processing.

## Site files

- `index.html` is the homepage and contains the complete publication list. Keep the existing publication URLs and section anchors stable.
- [README.md](README.md) mirrors the homepage on GitHub. Update both files when changing the homepage text or links.
- `site.css` and `media/` contain the site styles, portrait, and locally hosted fonts with their OFL notices.
- `cv.html` is the editable, two-page A4 CV source. `Codrut-Stancu-CV.pdf` is the downloadable PDF generated from it.
- `papers/` contains PDFs at their existing public URLs. Keep those paths unchanged.

## Preview

Run the following command from the repository root.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>.

## Update the CV PDF

Keep the local exporter in `_tools/export_cv.py`. Git ignores this directory to keep the exporter out of the published site. For a fresh checkout, copy `tools/export_cv.py` from the original website archive into `_tools/`.

Edit `cv.html`, then regenerate the checked-in PDF from the repository root.

```sh
python _tools/export_cv.py .
```

The exporter requires Python 3, Playwright, and Chromium. If they are not installed, use a temporary virtual environment and install Playwright and its Chromium browser there. Set `CHROMIUM` to a local Chrome or Chromium executable if needed. No Python packages or browser are needed to serve the published site.
