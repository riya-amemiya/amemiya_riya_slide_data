# Contributing to amemiya_riya_slide_data

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before opening an issue or
pull request.

## Setup

This repository is a [Bun](https://bun.sh) workspace. Each top-level directory
that holds a `slides.md` is one [Slidev](https://sli.dev) deck.

```sh
bun install
```

## Working on a deck

Run these inside the deck directory, for example `v8_torque`:

```sh
bun run dev
bun run build
bun run export
```

`bun run dev` starts the Slidev dev server, `bun run build` builds the deck,
and `bun run export` exports it to PDF.

After a change to a deck reaches `main`,
`.github/workflows/export-pdf.yml` opens a pull request that updates
`slides-export.pdf`.

## Checks

Pull requests run `.github/workflows/lint.yml`, which executes:

```sh
bun run lint
bun run format:check
```

`bun run format` rewrites files with oxfmt.

## Issues

Report a wrong fact, typo, broken link, or broken code in a deck with the
Content error form. Name the deck and the slide.

## Pull requests

Target `main` and fill in the pull request template. Mergify merges pull
requests through its merge queue once the `lint` check passes. Pull requests
from contributors also need an approving review from `riya-amemiya`; the
maintainer's own pull requests enter the queue when they carry the `approve`
label.

## Security

Report vulnerabilities as described in [SECURITY.md](SECURITY.md). Do not open
a public issue for a security problem.
