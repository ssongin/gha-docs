# Versioning

The site publishes current documentation, tagged releases, and same-repository
pull request previews. [Mike](https://github.com/jimporter/mike) manages
versioned files on the `gh-pages` branch and integrates with Material for MkDocs
to display the version selector.

## Published versions

| Source | Mike version | URL | Selector |
| --- | --- | --- | --- |
| Push to `master` | `master` with `latest` alias | `/master/` and `/latest/` | Visible; `latest` is the default |
| Release tag | Tag name, such as `v1.2.3` | `/v1.2.3/` | Visible |
| Same-repository PR | `pr-<number>` | `/pr-<number>/` | Hidden |

Mike retains the generated files for other versions when a version is deployed.
The reusable workflow reconciles published `pr-<number>` versions against open
PRs after each deployment and removes previews for closed PRs. This also cleans
up previews if a PR-close workflow run is cancelled or missed. On the first
deployment after migrating from the previous publisher, the workflow removes
its incompatible `versions.json` manifest; existing published files are left in
place.

## Configure the version selector

The site configuration enables Mike's MkDocs plugin and Material's selector:

```yaml
plugins:
  - search
  - mike:
      alias_type: redirect
      version_selector: true

extra:
  version:
    provider: mike
    default: latest
```

Use `alias_type: redirect` for GitHub Pages, which serves static HTML and does
not resolve filesystem symlinks. Mike creates the `latest` alias and a root
redirect to the default version. The configured `site_url` must be the
canonical GitHub Pages URL, including a repository path for project sites.

## Publish a tagged documentation version

The reusable workflow accepts a `version` input. To publish from a tag, add a
tag trigger and set the input to the tag name:

```yaml
on:
  push:
    tags: ['v*']

jobs:
  publish-tagged-docs:
    permissions:
      contents: write
    uses: ssongin/gha-docs/.github/workflows/publish-docs.yml@master
    with:
      pages_url: https://OWNER.github.io/REPOSITORY/
      version: ${{ github.ref_name }}
```

To automatically create semantic-version tags from Conventional Commits, use
the `gha-commit` reusable tagger and publish its `tag` output:

```yaml
jobs:
  bump-version-tag:
    permissions:
      contents: write
    uses: ssongin/gha-commit/.github/workflows/bump-version-tag.yml@master

  publish-tagged-docs:
    needs: bump-version-tag
    if: needs.bump-version-tag.outputs.tag != ''
    permissions:
      contents: write
    uses: ssongin/gha-docs/.github/workflows/publish-docs.yml@master
    with:
      pages_url: https://OWNER.github.io/REPOSITORY/
      version: ${{ needs.bump-version-tag.outputs.tag }}
```

The tagger selects a version increment from the commit message. `feat` creates
a minor version, `fix` and other patch-level types create a patch, and breaking
changes create a major version. `docs` and `test` commits do not create tags
unless marked as breaking. See the
[`gha-commit` tagging guide](https://github.com/ssongin/gha-commit/blob/master/docs/tagging.md)
for supported prefixes, settings, and examples.

## Manage versions manually

For local use, Mike provides commands to inspect and manage the published site:

```bash
mike list
mike deploy --push --update-aliases 1.2 latest
mike set-default --push latest
```

These commands push to the configured remote branch. Use them only when you
intend to publish or modify the Pages branch.
