# `gha-npmjs/prepare-packages`

A composite action for the last step of your build job. It resolves which packages to publish, packs them into
tarballs in dependency order and uploads them as a GitHub artifact for [`publish.yml`](README-publish.md).

You own the rest of the build job: checkout, toolchain, install and build. Keep it at `contents: read` and without
`id-token`. Install scripts, your build and the `prepack`/`prepare` lifecycle scripts all run here, so none of them
can ever get an npm token.

## Usage

Full `release.yml`: [README Golden Path](README.md#golden-path).

```yml
jobs:
  build:
    runs-on: ubuntu-26.04
    permissions:
      contents: read
    outputs:
      artifact_name: ${{ steps.prepare-packages.outputs.artifact_name }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          ref: ${{ needs.release.outputs.tag_name }}
          persist-credentials: false
      - uses: jdx/mise-action@924e7c586e33d7d4bae9c14e26c5d22e2beb6e78 # v5.3.0
        with:
          cache: false
      - run: npm ci
      - run: npm run build
      - id: prepare-packages
        uses: entur/gha-npmjs/.github/actions/prepare-packages@v2
```

For pnpm, yarn, bun or a monorepo, see [examples](docs/examples.md). For what the action does step by step, see
[How it works](docs/how-it-works.md#what-prepare-packages-does).

## Package manager

The tarballs are packed with the package manager that installed the workspace: pnpm, yarn and bun replace
`workspace:` ranges with real versions, npm does not. For each package it is detected by walking from the package's
folder up to the repository root. The nearest folder with either of these wins:

1. the `packageManager` field in `package.json`, for example `"packageManager": "pnpm@10.0.0"`, or
2. a lockfile: `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock` or `bun.lockb`.

In a monorepo this finds the workspace root from every package in it.

The action fails if it finds neither, or lockfiles for more than one package manager in the same folder. Set
`packageManager` in `package.json` to fix both. Of the Yarn versions, only Yarn 4 is supported.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `path` | `.` | Path to the package in the repository (where `package.json` lives) |
| `release_type` | `node` | release-please release type. With `manifest`, the packages are read from `manifest_file` |
| `manifest_file` | `.release-please-manifest.json` | release-please versions manifest, relative to `path` |
| `packages` | | Newline-separated package directories, relative to `path`. Overrides the manifest |
| `package_manager` | detected | **Deprecated**, removed in the next major version. `npm`, `pnpm`, `yarn` or `bun` |
| `artifact_name` | generated | Name of the uploaded artifact. Must be unique within the run |

## Outputs

| Output | Description |
| --- | --- |
| `artifact_name` | Name of the uploaded artifact. Pass it to `publish.yml` |
