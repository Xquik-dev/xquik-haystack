# Contribute

Follow the shared [Xquik contribution policy](https://github.com/Xquik-dev/.github/blob/main/CONTRIBUTING.md).
Run all commands from the repository root.

```bash
pip install hatch==1.18.0
hatch run fmt-check
hatch run test:types
hatch run test:all
hatch build
uvx --from twine==7.0.0 twine check dist/*
```

`bin/check-local` runs Ruff, the type checker comment check, mypy on Python 3.10 and 3.14, REUSE lint, pytest on Python 3.10 and 3.14, and CodeQL.
Run `bin/check-local` before you open a pull request.

Check endpoint paths, query parameters, examples, and contract headers against the Xquik OpenAPI schema or public documentation.

Keep credentials in environment variables loaded through Haystack `Secret` objects.
Never add API keys, guest wallet keys, `Idempotency-Key` values, or runtime secrets to examples, tests, documentation, or issues.

## Release

GitHub Actions runs only for releases in `.github/workflows/release.yml` on `v*` tags and `workflow_dispatch`, never on pull requests.
Every action is pinned to a full 40-character commit SHA.
Default `GITHUB_TOKEN` permissions stay empty, and `build` receives only `contents: read`.
Only `publish` receives `id-token: write` for PyPI OIDC trusted publishing without a stored PyPI API token.

Configure PyPI to trust `Xquik-dev/xquik-haystack`, workflow `release.yml`, and the protected `pypi` environment.
Merge the release changes to `main`, then push the matching annotated `v<version>` tag.
`hatch-vcs` derives the package version from that tag.
The workflow checks the tag, runs the project checks, builds both distributions, and verifies wheel and source metadata.
Publishing to PyPI waits for approval in `pypi`.

For `workflow_dispatch`, select the version tag.
Leave `dry_run` enabled to build and verify the distributions without publishing.
Clear `dry_run` to request a PyPI deployment.

Run `bin/release-local --dry-run <version>` to preview a local release.
Use only one publication path per version.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
