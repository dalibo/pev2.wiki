# Build library and tag version

``` shell
npm version minor
git push origin master
git push --tags
```

Edit the release changelog on github.

An `index.html` file should be added automatically to release assets by github actions.

# Publish to npm

``` shell
npm run build-lib
npm publish
```

Update the codesandboxes demos at https://codesandbox.io/s/pev2-vanilla-q6coky and https://codesandbox.io/s/pev2-ry2dd