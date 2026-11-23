# Releases

`VERSION` is the source of the project version. Use a three-component numeric
value, such as `0.1.0`.

1. Update `VERSION`.
2. Add matching release notes to `CHANGELOG.md`.
3. Commit and push the changes.
4. Run `bash release.sh --dry-run` to preview the release.
5. Run `bash release.sh` to create and publish the tag and GitHub release.

Publishing requires Git, an `origin` remote, the GitHub CLI, and permission
to push and create releases. The script creates an annotated `v<version>` tag,
pushes the branch and tag, and creates a GitHub release.

CI builds and tests the logger library and CLI on Linux, macOS, and Windows.
The documentation is built in strict mode on CI:

```sh
python -m pip install -r docs/requirements.txt
python -m mkdocs build --strict
```

Preview the documentation locally:

```sh
python -m pip install -r docs/requirements.txt
python -m mkdocs serve
```
