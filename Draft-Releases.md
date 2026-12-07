Setting `draft: true` creates GitHub Releases as drafts instead of publishing them immediately.

The Git commit and tag have already been pushed by this point.
Only the public release is deferred.

This allows you to review and edit release notes before making the release public. Workflows triggered by `release.published`, such as
package publishing, will run only after the draft is manually published.

> [!Note]
> Draft releases are different from prereleases. A prerelease is publicly available but marked as non-stable, while a draft is not publicly published.

To enable this behavior, update the [release.yaml][release-yaml-link] workflow:

```diff
  - name: Create GitHub Release
    with:
      ...
+     draft: true
```

[release-yaml-link]: https://github.com/VChet/auto-release-template/blob/master/.github/workflows/release.yaml