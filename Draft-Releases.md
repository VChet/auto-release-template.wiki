If you're confident your releases are working as expected – you can skip this example.

Using `draft: true` when creating a release ensures that automated publishing steps run only after manual approval.

In the [release.yaml](https://github.com/VChet/auto-release-template/blob/master/.github/workflows/release.yaml) add this line:

```diff
  - name: Create GitHub Release
    with:
      ...
+     draft: true
```