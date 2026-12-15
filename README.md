# NTU BMSE Lab

Website of the **BioMedical Systems Engineering Lab (NTU Mito)**, built with
[Jupyter Book](https://jupyterbook.org) (a distribution of the
[MyST](https://mystmd.org) document engine).

This is an example site modeled on the lab's
[existing website](https://ntu-mito.webflow.io). It studies the roles of
mitochondria in cellular bioenergetics and metabolism.

## Quick start

A Python virtual environment with Jupyter Book is set up in `.venv`.

```bash
# Activate the environment
source .venv/bin/activate

# Live preview at http://localhost:3000 (auto-reloads on change)
jupyter book start

# Or build a static site into _build/html
jupyter book build --html
```

To serve the built static site:

```bash
python3 -m http.server 8080 --directory _build/html
```

## Site structure

| File             | Page                          |
| ---------------- | ----------------------------- |
| `index.md`       | Front page (home / news)      |
| `about.md`       | About the lab                 |
| `research.md`    | Research themes               |
| `people.md`      | Team                          |
| `publications.md`| Publications                  |
| `contact.md`     | Contact                       |
| `myst.yml`       | Site configuration & nav      |
| `assets/images/` | Logo and page images          |

## Editing content

Each page is a Markdown file written in
[MyST](https://mystmd.org/guide) (Markdown + roles/directives). Edit the
`.md` files and re-run `jupyter book start` (or rebuild) to see changes.
Site-wide settings (title, logo, navigation) live in `myst.yml`.

## Deploying

Because this repository is named `*.github.io`, it is intended for
**GitHub Pages**. A typical setup uses a GitHub Action that runs
`jupyter book build --html` and publishes `_build/html`. See the
[Jupyter Book deployment guide](https://jupyterbook.org/stable/build-and-publish/website)
for details.
