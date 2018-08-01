# Installing

You'll need GHC, a Haskell compiler, and cabal-install, the package manager:
## Travis CI
```yaml
addons:
  apt:
    packages:
    - ghc
    - cabal-install
```

## Apt
```bash
sudo apt install ghc cabal-install
```

## Homebrew
```bash
brew install ghc cabal-install
```

After they're installed be sure to run
```bash
cabal update
```

# Test-suite setup
```bash
mkdir tests
cd tests
```

Create a file called `tests.cabal`
```cabal
name: tests
version: 0.1.0.0
build-type: Simple
cabal-version: 2.0

test-suite tests
  type:          exitcode-stdio-1.0
  main-is:       Test.hs
  build-depends: base
               , haskell-lsp-test
```

And inside `Test.hs`
```haskell
import Language.Haskell.LSP.Test
main = runSession "my-server" fullCaps "." $
  liftIO $ putStrLn "Hello world"
```

To run your tests, inside the `tests` directory call
```haskell
cabal new-test
```

And `haskell-lsp-test` should now be running your server!

## With HSpec

For a more batteries-included testing setup with `Hspec`, we recommend the following dependencies
```cabal
test-suite tests
  type:          exitcode-stdio-1.0
  main-is:       Test.hs
  build-depends: base
               , haskell-lsp-test
               , hspec
```

And a `Test.hs` like
```haskell
import Language.Haskell.LSP.Test
import Language.Haskell.LSP.Types
import Test.Hspec
main = hspec $ do
  describe "my feature" $ do
    it "does this" $ runSession ...
    it "does that" $ runSession ...
  describe "my other feature" $ do
    it "works" $ runSession ...
    it "works when" $ runSession ...
```