# Build library and tag version

``` shell
npm run build
npm version patch
git push origin master
git push --tags

```
Edit the release changelog on github.

# Publish to npm

``` shell
npm publish
```

Update the codesandbox demo https://codesandbox.io/s/pev2-ry2dd