Projects using this template often use GitHub Releases as the source of truth for releases. Package publishing can be added as a separate workflow triggered when a Release becomes public.

```yaml
name: Publish package
on:
  release:
    types: [published]

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: "24"

      - run: npm ci
      - run: npm test

      - run: npm publish --ignore-scripts
```

## Using PNPM


```diff
-     - uses: actions/setup-node@v7
-       with:
-         node-version: "24"
+     - uses: pnpm/setup@v2
+       with:
+         cache: true

-     - run: npm ci # pnpm install runs automatically

-     - run: npm test
+     - run: pnpm test

-     - run: npm publish --ignore-scripts
+     - run: pnpm publish --no-git-checks
```
