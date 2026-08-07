Setting `draft: true` creates GitHub Releases as drafts. This is useful when package publishing workflows are triggered by the `release.published` event, allowing you to review release notes before publishing.

To enable this behavior, update the [release.yaml][release-yaml-link] workflow:

```diff
  - name: Create GitHub Release
    with:
      ...
+     draft: true
```

[release-yaml-link]: https://github.com/VChet/auto-release-template/blob/master/.github/workflows/release.yaml