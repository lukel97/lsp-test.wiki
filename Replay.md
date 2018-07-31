`haskell-lsp-test` also comes with a module for replaying captured scenarios, `Language.Haskell.LSP.Test.Replay`.

If your project directory contains a file named `session.log` with the contents of a [haskell-lsp capture](), then you can play back the client output and assert that the response from the server exactly matches what was recorded:

```haskell
replaySession "hie" "base/dir"
```

`haskell-lsp-test` will automatically determine the base directory from the logs and adjust the file paths so that they point to files in `base/dir/`