# lukas-nilsson.com

Portfolio site for Lukas Nilsson: developer (AI & integration) at Atlantic Packaging, into the tech side of finance. A blue ASCII wave builds, curls and crashes on a black first screen; scroll down to his day job and side projects.

- Single `index.html`: no build step, no dependencies. The ASCII wave is a procedural canvas animation (geometry plus spray particles) in plain JavaScript, no assets.

Run locally by opening `index.html`, or with any static server (e.g. `python3 -m http.server`).

## Blog (`/blog`)

[lukas-nilsson.com/blog](https://lukas-nilsson.com/blog/) is built by GitHub Pages' Jekyll with the Minima theme. The portfolio files above have no front matter, so Jekyll copies them through unchanged.

- `_posts/`: one Markdown file per post (`YYYY-MM-DD-title.md`)
- `assets/images/<post>/`: figures for each post
- `scripts/`: Python that regenerates those figures (`pip install -r scripts/requirements.txt`, then e.g. `python scripts/bachelier_figures.py`)
- Local preview: `bundle install && bundle exec jekyll serve`
