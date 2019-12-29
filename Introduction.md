# What is this?
It's a framework that lets you control a mock LSP client to talk to your server. Use it to make integration tests for your server's functionality. (You could probably also use it to make an actual client too)

# How to use

```haskell
import Language.Haskell.LSP.Test
import Language.Haskell.LSP.Types
main = runSession "hie" fullCaps "my/project" $ do
  doc <- openDoc "Bar.hs" "haskell"
  loggingNotification -- assert we receive a logging type message
  diags <- getDefinitions doc (Position 4 5)
  rename doc (Position 2 3) "howdy"
  documentContents doc >>= liftIO . print
```
    
Tests are contained within a `Session`, a complete connection between your server and the test client from the initialise request to the exit notification.
There are a bunch of built in functions for doing common actions, such as opening a document or asserting that you receive a message. These all use [Haskell.LSP.Types](https://hackage.haskell.org/package/haskell-lsp-types-0.4.0.0/docs/Language-Haskell-LSP-TH-DataTypesJSON.html), which you probably want to import as well.
[HSpec](http://hspec.github.io) is also useful if you want to use it to write unit tests.

## Sending and receiving manually

```haskell
runSession "hie" fullCaps "my/dir" = do
  doc <- openDoc "Foo.hs" "haskell"
  let params = DocumentSymbolParams doc
  -- send and wait for the response
  rsp <- sendRequest TextDocumentDocumentSymbol params
  -- or manually send and wait
  sendRequest TextDocumentSymbol params
  -- next immediate message must be a DocumentSymbolsResponse
  message :: Session DocumentSymbolsResponse

  let closeParams = DidCloseTextDocumentParams doc
  sendNotification TextDocumentDidClose closeParams
```

## Combinators

`Session` is actually a parser under the hood, so you can use all your favourite combinators:

```haskell
nEdits :: Session [ApplyWorkspaceEditRequest]
nEdits = skipManyTill anyResponse (count n (message :: Session ApplyWorkspaceEditRequest))
```

# My server's not written in Haskell
[Check out the guide for setting up a minimal Haskell environment for running tests](https://github.com/Bubba/haskell-lsp-test/wiki/Setting-up-Haskell)