# kyungrokrho.github.io

Personal homepage of Kyung Rok Rho, served at <https://kyungrokrho.github.io>.

The site is plain static HTML, CSS and JavaScript; there is no build step.

| Path | What it is |
|---|---|
| `index.html` | The homepage |
| `cv.html` | CV page (placeholder for now) |
| `assets/css/homepage.css` | All styles |
| `assets/img/` | Profile photo |
| `assets/video/` | Thumbnail clips (640x360, 30 fps, H.264, no audio) and their poster images |

Each thumbnail with a `data-youtube` attribute opens the full video on YouTube in a lightbox.
When you change `homepage.css`, bump the `?v=` date on its `<link>` tags so browsers fetch the new file.

## Deploy

Pushing to `main` runs `.github/workflows/deploy.yml`, which copies the files above into `_site`
and publishes them to the `gh-pages` branch that GitHub Pages serves.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Layout adapted from [Jon Barron's website](https://github.com/jonbarron/jonbarron.github.io).
