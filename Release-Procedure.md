# Build library and tag version

``` shell
npm run build
npm version patch
git push
git push --tags

```
Edit the release changelog on github.

# Publish to npm

``` shell
npm publish
```