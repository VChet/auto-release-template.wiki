```yaml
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
      - uses: pnpm/setup@v2
        with:
          cache: true
      - run: node --run build
      - run: pnpm config set //npm.pkg.github.com/:_authToken "${{ secrets.NPM_TOKEN }}"
      - run: pnpm publish --no-git-checks
```