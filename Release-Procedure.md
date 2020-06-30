# Build library and tag version

``` shell
npm version minor
npm run build
git push origin master
git push --tags
npm run build-app
tar cvzf pev2.tar.gz --transform 's/dist-app/pev2/' dist-app
```

Edit the release changelog on github.
Add the generated `pev2.tar.gz` file as asset for the release.

# Publish to npm

``` shell
npm publish
```

Update the codesandbox demo https://codesandbox.io/s/pev2-ry2dd