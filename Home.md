Welcome to the hemlock wiki

A place to store note when using the non-CMUCL version of Hemlock.

The CMUCL documentation is mostly correct but differs in ways that take digging through the source code to figure out.  The point of this wiki (for now) is to document these so we don't have to grep through the source.

## Slave Threads / Eval Buffers
These are equivalent to `M-x slime` in GNU emacs

### Starts a 'slave' buffer
`M-x Start Slave Thread`

Or, from another process:

```lisp
;; In a REPL with Hemlock loaded:
(hemlock:start-slave-thread-command nil)
```
I haven't tried the external start, but as I understand it that's how it should be done.