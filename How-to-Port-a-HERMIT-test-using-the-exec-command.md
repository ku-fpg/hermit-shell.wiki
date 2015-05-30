This is straightforward.

Consider the hermit test `examples/factorial'. See [[List of current tests for current tests]].

The `Fac.hss` has:

```
load-as-rewrite "WWA" "WW-Ass-A.hss"
flatten-module
binding-of 'fac
ww-split [| wrap |] [| unwrap |] (ww-AssA-to-AssC WWA)
bash-extended-with [ case-elim-inline-scrutinee , inline [ 'unwrap, 'wrap, '*, '- ] ]

{ [def-rhs, let-body] ; alpha-lam 'n } -- cosmetic
```

As a exec version, it would be written, in FacScript.hs:

```
script :: Shell ()
script = do
  exec "load-as-rewrite \"WWA\" \"WW-Ass-A.hss\""
  exec "flatten-module"
  exec "binding-of 'fac"
  exec "ww-split [| wrap |] [| unwrap |] (ww-AssA-to-AssC WWA)"
  exec "bash-extended-with [ case-elim-inline-scrutinee , inline [ 'unwrap, 'wrap, '*, '- ] ]"

  exec "{ [def-rhs, let-body] ; alpha-lam 'n } -- cosmetic"
```

See. Easy!

