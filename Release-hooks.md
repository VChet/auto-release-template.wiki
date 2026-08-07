You can run checks (e.g., lint) before bumping versions and add generated files to the release commit.

```json
// package.json
"scripts": {
  "release": "commit-and-tag-version --commit-all"
}
```
- `--commit-all` commits staged and untracked files.
- Combine with prerelease hook to include only needed generated files.

[More on committing generated artifacts](https://github.com/absolute-version/commit-and-tag-version#committing-generated-artifacts-in-the-release-commit)

```json
// .versionrc.js
"scripts": {
  "prerelease": "npm run lint && npm run build && git add dist/*"
}
```

- Runs before version bump and commit.
- Ensures generated files are staged for the release commit.

[More on lifecycle scripts](https://github.com/absolute-version/commit-and-tag-version#lifecycle-scripts)