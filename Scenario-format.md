Currently the API for describing a replay scenario looks like this:
```haskell
main :: IO Bool
main = replay "client.log" "server.log" "base/dir/"
```

`haskell-lsp-test` will automatically determine the base directory from the client logs and adjust the paths so that they point to files in `"base/dir/"`