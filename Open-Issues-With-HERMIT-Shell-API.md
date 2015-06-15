# Overloading

The original HERMIT API provides a relatively minimal set of methods.  For convenience's sake, the original HERMIT shell provided an overloaded interface to these methods.

## Example:

API method:  
`alphaLam :: Maybe String -> Rewrite LCore`

Shell interface:  
`alphaLam :: Rewrite LCore`
`alphaLam :: String -> Rewrite LCore`

## Question:  To Overload or Not to Overload?
See:  https://github.com/ku-fpg/hermit-shell/wiki/Variadic-Functions-in-Shell-DSL

Overloading is possible via any of the standard methods (see: http://okmij.org/ftp/Haskell/polyvariadic.html).
Alternatively, type families can be used to unify instances over return types in the cases where there are not required arguments to build functional dependencies from:

```
type family ReturnType i :: * where
  ReturnType (a -> r) = ReturnType r
  ReturnType r        = r

-- Rewrites with an optional string
class ReturnType a ~ Rewrite LCore
    => RewriteWithString a where
  rewriteWithString :: Text -> a

instance RewriteWithString (Rewrite LCore) where
  rewriteWithString x = Transform $ method x [toJSON (Nothing :: Maybe String)]

instance (IsString a, a ~ String) => RewriteWithString (a -> Rewrite LCore) where
  rewriteWithString x str = Transform $ method x [toJSON $ Just str]

alphaLam :: (ReturnType a ~ Rewrite LCore, RewriteWithString a) => a
alphaLam = rewriteWithString "alphaLam"
```

## Problems:
There are two problems related to overloading the interface in the new shell:

1.  The use of `OverloadedStrings` creates ambiguous types that defeats the primary purpose of overloading, convenience.  For example, is `alphaAlt (["a", "b"] :: [String])` really preferable to `alphaAltWith ["a", "b"]`?

2.  Using type classes/families to overload the interface muddies the API documentation.  Is seeing a function of type `(ReturnType a ~ Rewrite LCore, RewriteWithString a) => a` and a list of instances like `(IsString a, a ~ String) => RewriteWithString (a -> Rewrite LCore)` in Haddock useful at all to the user?  Manually documenting each overloaded type is possible, but requires extra work and doesn't work with tools like hoogle.

## Current Solution:
Currently we perform no overloading and instead implement interface methods using the following naming convention:

* `X :: Rewrite LCore` - a base rewrite, `X`, that takes no arguments.  Equivalent to calling API methods with optional arguments using a `Nothing` value.

* `XWith :: a -> Rewrite LCore` - a base rewrite, `X`, that takes an argument, i.e. do `X` with `a`.  Equivalent to calling API methods with optional arguments using a value of type `Just a`.

* `XAny :: [a] -> Rewrite LCore` - a base rewrite, `X`, that takes a list of arguments, i.e. do `X` with the first `a` that works.  Usually maps directly to an equivalent API method but in most cases is functionally equivalent to `tryFind XWith` where `tryFind :: MonadPlus m => (a -> m b) -> [a] -> m b`.
