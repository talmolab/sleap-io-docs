# sleap-io Documentation Site

This repository hosts the published static documentation for
[`talmolab/sleap-io`](https://github.com/talmolab/sleap-io) at
**[https://io.sleap.ai](https://io.sleap.ai)**.

## How it works

- **Source & workflows** live in `talmolab/sleap-io` (`docs/`, `mkdocs.yml`,
  `.github/workflows/docs.yml`, `.github/workflows/pr-preview.yml`).
- **Built HTML** is deployed automatically by GitHub Actions from
  `talmolab/sleap-io` to this repository's `gh-pages` branch using
  [`mike`](https://github.com/jimporter/mike) (versioned releases + `dev`) and
  `pr/<number>/` subdirectories (live PR previews).
- **History maintenance** runs weekly via
  [`.github/workflows/maintain-gh-pages.yml`](.github/workflows/maintain-gh-pages.yml)
  to remove closed PR previews (if any cleanup was missed) and squash `gh-pages`
  to a single orphan commit so this repository also stays lean.

Keeping built documentation in this dedicated repository keeps `git clone` of
`talmolab/sleap-io` at ~15 MB instead of multiple GB.
