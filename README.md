# stinaq.se

My personal site with photography, paintings and applications, live at [stinaq.se](https://stinaq.se).

It's plain HTML and CSS with no JavaScript. [Jekyll](https://jekyllrb.com) puts the shared menu and `<head>` around each page. GitHub Pages runs it automatically, so you only need to install it to preview locally.

## Structure

Everything that gets published is in `src/`:

| Path | What it is |
| --- | --- |
| `_layouts/default.html` | The menu and `<head>`, shared by all pages |
| `index.html` | Start page, just the title and menu |
| `photography.html` | Photos: studio, analog, journalism, animals |
| `paintings.html` | Paintings: abstract, portraits |
| `applications.html` | Links to my deployed apps |
| `about.html` | About text and contact |
| `css/styles.css` | All the styling |
| `img/painting/` | Paintings |
| `img/portfolio/` | Photos, one folder per category (animals are in `horses/` and `rest/`) |

## Preview locally

The pages have to be built by Jekyll, so opening the HTML files directly won't show the menu or styling.

### First time only

1. Install Ruby 3 or newer. Check what you have with `ruby -v`. The Ruby that comes with macOS is too old, so install a newer one:

   - **Mac**, with [Homebrew](https://brew.sh): run `brew install ruby`, then follow the instructions it prints about adding Ruby to your `PATH`, and open a new terminal.
   - **Windows**: use [RubyInstaller](https://rubyinstaller.org), the version **with Devkit**, and keep the default choices.
   - **Ubuntu/Debian**: run `sudo apt install ruby-full build-essential`.

2. From the root of the repo, install Jekyll:

   ```bash
   bundle install
   ```

   If `bundle` isn't found, run `gem install bundler` first. If you get a permission error on Linux, run `bundle config set --local path vendor/bundle` and try again.

### Every time

From the root of the repo:

```bash
bundle exec jekyll serve --source src
```

Then open <http://localhost:4000>. Saved changes are rebuilt automatically, just reload the page. Stop it with `Ctrl+C`.

## Add a picture

1. Put the image in the matching folder under `src/img/`, using the next free number, e.g. `portfolio-painting-13.jpg`. Pictures are shown at most 800px wide, so scale down big originals first.
2. Add an `<img>` tag with a describing `alt` text under the right heading in `photography.html` or `paintings.html`. Pictures show up in the order they're listed:

   ```html
   <img src="img/painting/portfolio-painting-13.jpg" alt="Portrait of ..." />
   ```

For a new category, also add an `<h3 class="content-heading" id="...">` and add the same id to the `sub_menu` list at the top of the file.

## Change the menu or add a page

The menu is in `src/_layouts/default.html`. Change it there and every page gets it.

Each page starts with a few settings between `---` lines, followed by only that page's own content. To add a page:

1. Create e.g. `src/drawings.html`:

   ```html
   ---
   layout: default
   title: StinaQ.se Drawings
   section: drawings
   ---
   <div class="text-content">
     <h2>Drawings</h2>
   </div>
   ```

2. Add it to the menu in `src/_layouts/default.html`, by copying one of the existing lines and changing the name in all four places. `section` is what highlights the current page in the menu.

3. Give it a color in `src/css/styles.css`, by looking at how `about-link` is done.

The page's address is the file name without `.html`, so this one becomes `stinaq.se/drawings`. Link to it as `/drawings`, without `.html` and without a slash at the end.

## Deploy

Push to `main`. The GitHub Action in `.github/workflows/deploy.yml` publishes `src/` to the `gh-pages` branch, and GitHub Pages builds it with Jekyll and serves it. The custom domain is set by `cname` in the same file.

## Rights

The photos and paintings are © Stina Qvarnström, all rights reserved. Please don't use them without asking. The HTML and CSS are free to reuse.
