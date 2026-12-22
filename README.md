# repo-name

One or two sentences: what this is, and why it exists.

## Usage

How to run it.

## Development

Run `pre-commit install` once after cloning, so every commit is checked for leaked secrets.
Pull requests also run the org's shared security scan: secrets (gitleaks), vulnerable
dependencies (Trivy) and workflow errors (actionlint).

AI agents get their instructions from [AGENTS.md](AGENTS.md).
