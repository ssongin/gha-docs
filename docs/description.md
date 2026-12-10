# Description and purpose

**gh-docs** publishes a repository's Markdown documentation as a static
website. It combines:

- [MkDocs](https://www.mkdocs.org/) and the
  [Material theme](https://squidfunk.github.io/mkdocs-material/) to build the
  site.
- Reusable GitHub Actions workflows to publish it to GitHub Pages.
- [Mike](https://github.com/jimporter/mike) to preserve tagged documentation
  versions and provide a version selector.
- Temporary previews for same-repository pull requests.

Keep the docs and application in one repository, so documentation changes can
be reviewed alongside code changes. The MkDocs configuration is at the
repository root and Python requirements are in `docs/`; applications do not
need to add Node.js dependencies.

The publishing workflow updates a `gh-pages` branch. Current documentation is
published as the `master` version with a `latest` alias; release versions use
their tag names, such as `/v1.2.3/`. Pull request previews use hidden Mike
versions such as `/pr-42/`, so they are not shown in the public version
selector.

GitHub Pages serves static files, so the published site does not need a running
application server. See [Usage](usage.md) to configure publishing,
[Versioning](versioning.md) for Mike behavior, or [Local run](local-run.md) to
preview and build the site locally.
