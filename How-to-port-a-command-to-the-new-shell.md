### Check to see if it has already been ported.

You can get a complete listing of supported commands direct from the server.

````
> cd examples/fib
> hermit-shell Fib.hs
[Lots of text]
> bnf
<Shell> ::= display
        |   ...
...
````

### Find the command in the **hermit** repo

Example: in module HERMIT.Dictionary.Local.Bind, there is `nonrec-to-rec`, and `rec-to-nonrec`.

````haskell
-- | Externals for manipulating binding groups.
externals :: [External]
externals =
    [ external "nonrec-to-rec" (promoteBindR nonrecToRecR :: RewriteH LCore)
        [ "Convert a non-recursive binding into a recursive binding group with a single definition."
        , "NonRec v e ==> Rec [Def v e]" ]                           .+ Shallow
    , external "rec-to-nonrec" (promoteBindR recToNonrecR :: RewriteH LCore)
        [ "Convert a singleton recursive binding into a non-recursive binding group."
        , "Rec [Def v e] ==> NonRec v e,  (v not free in e)" ]
    ]
````

### Transfer the command to the correct place in hermit-shell

Example: in the module HERMIT.API.Binding

Transfer the external definitions, adding an `External` instance if needed.
This has allows the `Server` to understand the command. For now, we leave the command names as is (the are just Strings)

````haskell
instance External (RewriteH LCore) where
  parseExternals =
    [ external "nonrec-to-rec" (promoteBindR nonrecToRecR :: RewriteH LCore)
        [ "Convert a non-recursive binding into a recursive binding group with a single definition."
        , "NonRec v e ==> Rec [Def v e]" ]                           .+ Shallow
    , external "rec-to-nonrec" (promoteBindR recToNonrecR :: RewriteH LCore)
        [ "Convert a singleton recursive binding into a non-recursive binding group."
        , "Rec [Def v e] ==> NonRec v e,  (v not free in e)" ]
    ]
````

You may need to add some imports, to input `promoteBindR nonrecToRecR`, etc. Look at the module you copied from to see this.

### Add an API entry for the command

Now, add



