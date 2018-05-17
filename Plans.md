# Modes
## Recorded client playback
This mode would take in a file containing the recorded output of a client, and replay it back to the server.
The actual format of the file has yet to be decided on, but it may be sufficient enough to just record the raw stdout.
Currently I see two options for actually verifying the behaviour of the server:
1. The output of the server is also recorded so that we check that the output is always the same
2. haskell-lsp-test listens to the server's messages and stores some sort of state, and the test describes what the state of the pseudo-client should be at specific points during the session.

We could make a tool to act as a conduit for recording client output so that the server doesn't need to add any capability for recording:

`lsp-record session.txt | hie --lsp`

## Programatic
The framework should also provide a manual alternative to specifying client interaction through the `Session` monad and related functions. This could be used to build up more general smoke tests.
`hunit` or other testing frameworks could be used to run tests - this could either be included directly by the test file or the framework could wrap around it.

# Language agnostic
haskell-lsp-test aims to eventually be language agnostic, so it should be able to work with any LSP server.