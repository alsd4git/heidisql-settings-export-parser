# Release procedure

The tag workflow produces a GitHub Release containing wheel and source distributions.
The optional PyPI step publishes the same validated files.

## Validate the candidate

From the reviewed checkout:

```sh
uv sync --locked --dev
uv run --locked ruff format --check heidi_decode.py tests
uv run --locked ruff check --select E9,F63,F7,F82 heidi_decode.py tests
uv run --locked python -m unittest discover -s tests -v
uv build
```

The build backend minimum supports the SPDX license metadata in
`pyproject.toml`. Verify that both distributions contain the decoder and MIT
license, and that their metadata names the same version, `heidi-decode` entry
point, README description and canonical repository/issue URLs.

Install and run each artifact outside the checkout. These POSIX-shell
commands use only the repository's synthetic export; adjust the filenames
when preparing another version:

```sh
RELEASE_CHECKOUT="$(pwd)"
(
  cd "$(mktemp -d)"
  uvx --isolated --from "$RELEASE_CHECKOUT/dist/heidisql_settings_export_parser-0.1.0-py3-none-any.whl" heidi-decode --help
  uvx --isolated --from "$RELEASE_CHECKOUT/dist/heidisql_settings_export_parser-0.1.0-py3-none-any.whl" heidi-decode "$RELEASE_CHECKOUT/examples/synthetic-export.txt"
  uvx --isolated --from "$RELEASE_CHECKOUT/dist/heidisql_settings_export_parser-0.1.0.tar.gz" heidi-decode "$RELEASE_CHECKOUT/examples/synthetic-export.txt"
)
```

Both password fields must remain `[hidden]`. Never use a real export or
decoded credentials for package validation. Confirm the supported Python/OS
CI matrix on the exact final commit; a local Linux run does not replace
macOS and Windows checks.

## Finalize and publish after approval

1. Confirm the release version and obtain explicit publication approval.
2. Keep `project.version` and `uv.lock` aligned. Give the prepared changelog
   section its actual release date and remove the unpublished-status
   sentence, keeping `[Unreleased]` for future changes. Re-run validation.
3. Merge the reviewed candidate into `main` and verify the resulting CI.
   Confirm the remote is `alsd4git/heidisql-settings-export-parser` and the
   worktree is clean. Do not tag an unmerged feature branch.
4. Create an annotated `v<project.version>` tag on the approved `main`
   commit and push that tag. The existing workflow checks the version and
   changelog, runs the test suite, builds both distributions and checks the
   installed wheel before creating the GitHub Release. It does not upload
   to PyPI.
5. Verify the actual uploaded artifacts and clean installs before changing
   README examples from the default branch to the released tag.

On an interrupted publication, inspect the tag, workflow and Release before
retrying. Never move a published tag or silently replace its artifacts.
## PyPI publication

After the tag's GitHub Release workflow succeeds, `publish-pypi.yml` verifies
the release assets against that run's artifacts and publishes them to PyPI.
If automatic publication did not start, verify that the version is absent from
PyPI before dispatching the recovery workflow on `main`:

```sh
gh workflow run publish-pypi.yml --ref main -f release-tag=vX.Y.Z
```

For the first upload, configure a pending GitHub Actions Trusted Publisher for
`heidisql-settings-export-parser` on PyPI: owner `alsd4git`, repository `heidisql-settings-export-parser`,
workflow `publish-pypi.yml`, environment `pypi`. Restrict this environment to
the `main` branch. No shared API token is needed.

The workflow requires the exact tag on `main` and compares the public files
with the retained artifacts from the successful release workflow. For recovery,
dispatch it before those artifacts expire. Verify the uploaded version with a
clean install.
