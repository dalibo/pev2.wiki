# Build library and tag version

``` shell
npm version minor
npm run build
git push origin master
git push --tags
```

Edit the release changelog on github.

An `index.html` file should be added automatically to release assets by github actions.

# Publish to npm

``` shell
npm publish
```

Update the codesandbox demo https://codesandbox.io/s/pev2-ry2dd