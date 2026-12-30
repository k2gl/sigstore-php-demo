# Contributing

This repository is a runnable demo that accompanies the `k2gl/sigstore-verify` article
series. It is an example project, not a published library — there is no build gate or
test suite.

## Running the demo

From the project root with PHP 8.1 or later and Composer:

```bash
composer install
composer check
```

The second command runs the bundled release through both the CLI and PHP API,
then checks that the verifier rejects an altered file and an unexpected signer.
All three commands use the bundled trust root and run offline. CI runs the same
checks on PHP 8.1 and 8.5. Run `composer audit --locked` separately with network access.

See the [README](README.md) for the individual commands.

## Proposing changes

- Keep the examples runnable and self-contained.
- Create a branch off `main` and open a pull request describing what changes and why.
- Use clear commit messages ([Conventional Commits](https://www.conventionalcommits.org/)
  are appreciated).

## Reporting issues and suggestions

Use the issue templates (Bug report / Feature request). For security issues, please
follow the [security policy](SECURITY.md) rather than opening a public issue.
