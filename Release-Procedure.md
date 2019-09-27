# Build library and tag version

``` shell
npm run build
npm version patch
```
Use version from `package.json` to use as git tag.
```
git tag -a x.x.x -m "x.x.x"
```

# Publish to npm

``` shell
npm publish
```