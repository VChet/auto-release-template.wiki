You can run checks (e.g., lint) before bumping versions and add generated files to the release commit.

```jsonc
// package.json
{
  "scripts": {
    "release": "commit-and-tag-version --commit-all"
  }
}
```
- `--commit-all` commits staged and untracked files.
- Combine with prerelease hook to include only needed generated files.

[More on committing generated artifacts](https://github.com/absolute-version/commit-and-tag-version#committing-generated-artifacts-in-the-release-commit)

```js
// .versionrc.cjs
module.exports = {
  scripts: {
    prerelease: "npm run lint && npm run build && git add dist/*"
  }
};
```

The `prerelease` hook runs before version bumping and changelog generation. If it exits with a non-zero status, the release process
is aborted before creating the release commit and tag.

Use `git add` to select generated files that should be included in the release commit.

> [!NOTE]
> Generated files are not automatically cleaned up if a hook fails. Review the working tree before retrying the release.

[More on lifecycle scripts](https://github.com/absolute-version/commit-and-tag-version#lifecycle-scripts)