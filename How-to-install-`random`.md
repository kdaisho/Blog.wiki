Noticed, `import System.Random` throws error, as the package is not available in my environment. I needed to install the `random` package.

```sh
cabal update
cabal install --lib random
```
Done.