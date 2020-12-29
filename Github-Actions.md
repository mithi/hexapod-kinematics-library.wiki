Links
- https://github.com/bahmutov/npm-install/tree/v1
- https://docs.github.com/en/free-pro-team@latest/actions/quickstart
- https://docs.github.com/en/free-pro-team@latest/actions/guides/publishing-nodejs-packages

Examples of github actions
- https://github.com/mithi/bare-minimum-3d/blob/master/.github/workflows/test.yml
- https://github.com/mithi/bare-minimum-3d/blob/master/.github/workflows/manual.yml
- https://github.com/mithi/hexapod/blob/master/.github/workflows/build.yml
- https://github.com/timolins/react-hot-toast/blob/main/.github/workflows/main.yml

```yaml
# This workflow will run tests using node and then publish a package to GitHub Packages when a release is created
# For more information see: https://help.github.com/actions/language-and-framework-guides/publishing-nodejs-packages

name: Node.js Package

on:
  release:
    types: [created]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v1
        with:
          node-version: 12
      - run: npm ci
      - run: npm test

  publish-npm:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v1
        with:
          node-version: 12
          registry-url: https://registry.npmjs.org/
      - run: npm ci
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{secrets.npm_token}}

  publish-gpr:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v1
        with:
          node-version: 12
          registry-url: https://npm.pkg.github.com/
      - run: npm ci
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{secrets.GITHUB_TOKEN}}

```