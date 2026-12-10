# Usage

This guide covers adding a documentation site to a repository and configuring
GitHub Actions to publish it.

## Add the documentation files

Add the MkDocs configuration and requirements file at the repository root and
in `docs/`, respectively:

```text
your-repository/
├── .github/
│   └── workflows/
│       ├── docs-pr.yml
│       └── docs-master.yml
├── docs/
│   ├── index.md
│   └── requirements.txt
└── mkdocs.yml
```

Copy this repository's `mkdocs.yml`, `docs/requirements.txt`, and workflow
examples. Update `site_name`, `site_description`, `site_url`, and `repo_url` in
`mkdocs.yml`, then add Markdown files under `docs/` and list them in `nav`.

The requirements and documentation source are kept under `docs/`, so the
application does not need Node.js files or dependencies.

## Configure repository permissions

In the consuming repository, open **Settings → Actions → General → Workflow
permissions** and allow the `GITHUB_TOKEN` to have read and write permissions.
The caller workflows declare only the permissions each job needs:

| Permission | Access | Used for |
| --- | --- | --- |
| `contents` | `write` | Publish the generated site to the Pages branch. |
| `pull-requests` | `write` | Comment on PRs with preview links. |
| `contents` | `read` | Check out source or validate a commit without publishing. |

The PR example skips fork previews. Keep that guard; do not run untrusted fork
code with a token that can write to the repository.

## Set up GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the publishing branch, normally `gh-pages`, and the `/(root)` folder.
4. Save the settings.

The first successful workflow publish creates the publishing branch. Set the
`pages_url` input to the canonical site URL. For a project site, include the
repository path, for example `https://OWNER.github.io/REPOSITORY/`. For a user
or organization site, use its root Pages URL.

## Call the reusable workflow

The caller workflow chooses when to build and provides project-specific values.
These examples call the reusable workflow from this repository. Replace
`OWNER` and `REPOSITORY` with the Pages owner and repository name. Pin reusable
workflows to a reviewed commit SHA instead of `@master` when you need a
controlled version.

### Pull request validation and preview

Create `.github/workflows/docs-pr.yml`:

```yaml
name: Validate and deploy pull request documentation

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read

jobs:
  validate-commit-message:
    permissions:
      contents: read
    uses: ssongin/gha-commit/.github/workflows/validate-commit-message.yml@master

  publish-docs:
    needs: validate-commit-message
    if: github.event.pull_request.head.repo.full_name == github.repository
    permissions:
      contents: write
      pull-requests: write
    uses: ssongin/gha-docs/.github/workflows/publish-docs.yml@master
    with:
      pages_url: https://OWNER.github.io/REPOSITORY/
```

Same-repository PR previews are published to `/pr-N/` as hidden Mike versions,
so they do not appear in the public version selector. The workflow comments
with the preview link. Closing the PR removes its preview.

### Publish the main site and remove closed previews

Create `.github/workflows/docs-master.yml`:

```yaml
name: Deploy documentation

on:
  push:
    branches: [master]
  pull_request:
    types: [closed]

permissions:
  contents: write
  pull-requests: write

jobs:
  publish-docs:
    if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository
    uses: ssongin/gha-docs/.github/workflows/publish-docs.yml@master
    with:
      pages_url: https://OWNER.github.io/REPOSITORY/
```

A push to `master` updates the `master` version and moves the `latest` alias.
The closed-PR event removes its preview. See [Versioning](versioning.md) for
tagged releases.

## Reusable publishing workflow inputs

The `publish-docs.yml` workflow accepts these `workflow_call` inputs:

| Input | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `pages_url` | string | Yes | — | Canonical GitHub Pages URL, including any project-site path. |
| `python_version` | string | No | `3.12` | Python version used to install and run MkDocs and Mike. |
| `requirements_file` | string | No | `docs/requirements.txt` | Pip requirements file for documentation dependencies. |
| `pages_branch` | string | No | `gh-pages` | Branch where the versioned site is published. |
| `version` | string | No | `master` | Mike version identifier for a non-PR deployment. |
| `version_aliases` | string | No | Empty | Space-separated Mike aliases to update for this version. |

The workflow publishes files and updates PR comments as side effects; it has no
outputs. For local development and builds, see [Local run](local-run.md).
