Using `draft: true` when creating a GitHub Release ensures that automated publishing workflows run only after the release is manually reviewed and published.

To enable this behavior, update the [release.yaml][release-yaml-link] workflow:

```diff
  - name: Create GitHub Release
    with:
      ...
+     draft: true
```

[release-yaml-link]: https://github.com/VChet/auto-release-template/blob/master/.github/workflows/release.yaml