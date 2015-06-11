Should we have variadic function in the Shell DSL? Or, equivalently, do we support default arguments?

## Variadic

## Non-Variadic

Have a convention; for example:

```
extend :: Name -> Rewrite ...
extend' ::        Rewrite ...
```

Here, `'` means use default/sensible arguments.
 
Pros:
 * Better DSL error messages.

Cons:
 * Need two functions for one functionality

