# Local run

Use the local MkDocs server to preview Markdown and theme changes. A production
build generates static files for GitHub Pages.

## Requirements

- Python 3.10 or later
- pip, included with Python

Check the installed versions:

```bash
python --version
python -m pip --version
```

## Install documentation dependencies

From the repository root:

```bash
python -m pip install -r docs/requirements.txt
```

The MkDocs configuration is at the repository root and its theme and Mike
dependencies are listed in `docs/requirements.txt`; no Node.js package files
are needed.

## Run the development server

```bash
mkdocs serve
```

Open the local URL printed by MkDocs, usually `http://127.0.0.1:8000/`. The
server reloads when Markdown or `mkdocs.yml` changes.

## Build and preview the static site

Build the docs:

```bash
mkdocs build
```

The generated site is written to `site/`. Mike's version selector is
populated when the documentation is published to the `gh-pages` branch. To
serve the built files locally:

```bash
python -m http.server --directory site 8000
```

Build output and Python cache files are ignored by Git.
