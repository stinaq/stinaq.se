# stinaq.se

My personal site with photography, paintings and applications, live at [stinaq.se](https://stinaq.se).

It's plain HTML and CSS: no JavaScript, no dependencies and no build step.

## Structure

Everything that gets published is in `src/`:

| Path | What it is |
| --- | --- |
| `index.html` | Start page, just the title and menu |
| `photography.html` | Photos: studio, analog, journalism, animals |
| `paintings.html` | Paintings: abstract, portraits |
| `applications.html` | Links to my deployed apps |
| `about.html` | About text and contact |
| `css/styles.css` | All the styling |
| `img/painting/` | Paintings |
| `img/portfolio/` | Photos, one folder per category (animals are in `horses/` and `rest/`) |

## Preview locally

Requires Python 3. From the root of the repo:

```bash
python3 -m http.server 8000 --directory src
```

Then open <http://localhost:8000>.

## Add a picture

1. Put the image in the matching folder under `src/img/`, using the next free number, e.g. `portfolio-painting-13.jpg`. Pictures are shown at most 800px wide, so scale down big originals first.
2. Add an `<img>` tag with a describing `alt` text under the right heading in `photography.html` or `paintings.html`. Pictures show up in the order they're listed:

   ```html
   <img src="img/painting/portfolio-painting-13.jpg" alt="Portrait of ..." />
   ```

For a new category, also add an `<h3 class="content-heading" id="...">` and a link to it in the `sub-menu` at the top of the page.

The menu and `<head>` are copied into every page, so changes there have to be made in all five HTML files.

## Deploy

Push to `main`. The GitHub Action in `.github/workflows/deploy.yml` publishes `src/` to the `gh-pages` branch, which GitHub Pages serves. The custom domain is set by `cname` in the same file.

## Rights

The photos and paintings are © Stina Qvarnström, all rights reserved. Please don't use them without asking. The HTML and CSS are free to reuse.
