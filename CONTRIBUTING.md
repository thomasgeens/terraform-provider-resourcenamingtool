# Contributing

## Development setup

Requires [Homebrew](https://brew.sh) (macOS) and [Go](https://go.dev).

```bash
make setup   # brew bundle + trunk install + git aliases
```

This installs all required tools (`go`, `terraform`, `golangci-lint`, `gh`, `trunk`) and wires up the repo-local git aliases in `.gitconfig`.

## Commit conventions

[Conventional Commits](https://www.conventionalcommits.org), Angular style: `type(scope): description`. The PR title is checked in CI, and commit messages drive the changelog and the version.

| Type                                              | Release |
| ------------------------------------------------- | ------- |
| `feat`                                            | minor   |
| `fix`, `perf`, `revert`, `refactor`, `chore`      | patch   |
| `docs`, `ci`, `test`, `build`                     | none    |
| `!` after the type, or a `BREAKING CHANGE` footer | major   |

Changes under `.github/`, `.trunk/`, `.vscode/`, `tools/` and `specs/` never cut a release. Dependencies shipped in the binary are updated as `fix(deps)`.

## Pull requests

Branch from `main`. The `CI gate` check must pass. Merge with rebase (preferred) or squash.

## Releases

[release-please](https://github.com/googleapis/release-please) keeps a release PR open from the commits on `main`. Merging it updates `CHANGELOG.md`, creates the tag (`vX.Y.Z`) and a draft release. [GoReleaser](https://goreleaser.com) then builds, signs, uploads and publishes it.

For a pre-release, add a `Release-As: 2.0.0-beta.1` footer to a commit on `main`. Open-ended constraints like `~> 1.0` never select a pre-release; users pin it exactly.

Repository settings needed:

- secrets `GPG_PRIVATE_KEY` and `GPG_PASSPHRASE`, variable `GPG_FINGERPRINT`
- secret `RELEASE_TOKEN`: a fine-grained token for this repository with contents and pull request write access. Without it the release PR does not trigger CI.
- the rulesets in [`.github/rulesets/`](.github/rulesets)

## Running tests

```bash
make test      # unit tests (TF_ACC=0)
make testacc   # acceptance tests (TF_ACC=1, requires Terraform)
make lint      # golangci-lint
make generate  # regenerate docs — commit the result
```
