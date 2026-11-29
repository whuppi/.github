# Contributing

Contributions are welcome. This page applies to every whuppi repository that has no `CONTRIBUTING.md` of its own.

## Before you start

- For a bug, open an issue first with the steps that show it.
- For a feature or a larger change, open an issue first and describe what you want to change and why. A short discussion before the work saves a rewrite later.

## Making the change

1. Fork the repository and branch from its default branch.
2. Follow the setup in the repository's README. Most repositories pin their SDK with [FVM](https://fvm.app) in `.fvmrc`.
3. Keep the change to one concern, and add a test that fails before the change and passes after it.
4. Run the repository's checks before you push. Where the repository has a Makefile, that is `make check`.

## The pull request

- Target the repository's default branch.
- Title it as a [Conventional Commit](https://www.conventionalcommits.org): `fix: …`, `feat: …`, `docs: …`.
- Say what the change does and why, and how you tested it.
- Leave versions and changelogs alone; the maintainers set them at release.

## Security issues

Never report a security issue in a public issue. Use the repository's **Security** tab, then **Report a vulnerability**.

## Conduct

Everyone in these repositories follows the [code of conduct](CODE_OF_CONDUCT.md).
