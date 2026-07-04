Provenance statements provide verifiable information about how a package was built.  
You can read more in the official NPM documentation: [Generating provenance statements][npm-provenance-link].


***
⚠️ Provenance generation requires the package to be public.
***

## Ready-to-use workflow examples

### NPM

```diff
name: Publish to NPM
on:
  release:
    types: [published]

jobs:
  npm-publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v6
        with:
          node-version: "24"
      - run: npm ci
      - run: npm test
      - run: npm publish --ignore-scripts
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
+         NPM_CONFIG_PROVENANCE: true
```

### PNPM

```diff
name: Publish to NPM
on:
  release:
    types: [published]

jobs:
  npm-publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@7
      - uses: actions/setup-node@6
        with:
          node-version: "24"
      - uses: pnpm/action-setup@v6
        with:
          version: latest
          run_install: true
      - run: pnpm run build
      - run: pnpm publish --no-git-checks
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
+         NPM_CONFIG_PROVENANCE: true
```

[npm-provenance-link]: https://docs.npmjs.com/generating-provenance-statements