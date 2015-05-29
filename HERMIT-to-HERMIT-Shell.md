### Symbols

| | Meaning |
|-----|----|
| :microphone:       | implemented in server |
| :speaker:          | implemented in client | 
| :left_right_arrow: | tested by hand, front to back, implies :microphone: & :speaker: |
| :white_check_mark: | In a unit test. The test may or may not run |

### Types

HERMIT Type | HERMIT-shell Type | Notes
----------- | ----------------- | -----
`RhsOfName`                 |  `Name`      |
`TransformH :: * -> * -> *` | `Transform` |
`LCoreTC`                   |             |
`LocalPathH`                | `LocalPath` |
`RewriteH`                  | `Rewrite`   |

### All shell functions

#### [`HERMIT.Dictionary.AlphaConversion`](https://hackage.haskell.org/package/hermit/docs/HERMIT-Dictionary-AlphaConversion.html)

| Name | Type | Done |
|------|-----:|------|
| `alpha`              | `RewriteH LCore`             |
| `alpha-lam`          | `String -> RewriteH LCore`   |
| `alpha-lam`          | `RewriteH LCore`             |
| `alpha-case-binder`  | `String -> RewriteH LCore`   |
| `alpha-case-binder`  | `RewriteH LCore`             |
| `alpha-alt`          | `RewriteH LCore`             |
| `alpha-case`         | `RewriteH LCore`             |
| `alpha-let`          | `[String] -> RewriteH LCore` |
| `alpha-let`          | `RewriteH LCore`             |
| `alpha-top`          | `[String] -> RewriteH LCore` |
| `alpha-top`          | `RewriteH LCore`             |
| `unshadow`           | `RewriteH LCore`             |

#### `HERMIT.Dictionary.Navigation`

| Name | Type | Done |
|------|-----:|------|
| `rhs-of` | `RhsOfName -> TransformH LCoreTC LocalPathH` | :left_right_arrow: |
| ...      | ...                                          |                    |

------------

Command/Type | HERMIT location | HERMIT-shell equivalent | HERMIT-shell location | Notes
------------ | --------------- | ----------------------- | --------------------- | -----
`example :: Foo` | [`Whatever.API`](link) | `example` | [`Whatever.API`](link) | Miscellanea
`rhs-of :: RhsOfName -> TransformH LCoreTC LocalPathH` |  [`HERMIT.Dictionary.Navigation`][1] | `rhsOf :: RhsOfName -> TransformH LCoreTC LocalPath`
|
`alpha :: RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alpha :: RewriteH LCore` | |
`alpha-lam :: String -> RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alphaLam` |
`alpha-lam :: RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alphaLam`
`alpha-case-binder :: String -> RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alphaCaseBinder`
`alpha-case-binder :: RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alphaCaseBinder`
`alpha-alt :: RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alphaAlt`
`alpha-case :: RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alphaCase` |
`alpha-let :: [String] -> RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alphaLet` |
`alpha-let :: RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alphaLet` |
`alpha-top :: [String] -> RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alphaTop` |
`alpha-top :: RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion`][2] | `alphaTop` | 
`unshadow :: RewriteH LCore` | [`HERMIT.Dictionary.AlphaConversion `][2] | `unshadow` |
|
`bash :: RewriteH LCore` | [`HERMIT.Dictionary.Composite`][3] | `bash` |
`bash-extended-with :: [RewriteH LCore] -> RewriteH LCore` | [`HERMIT.Dictionary.Composite`][3] | `bashExtendedWith` |
`bash-debug :: RewriteH LCore` | [`HERMIT.Dictionary.Composite`][3] | `bashDebug` |
|
`bracket :: String -> RewriteH LCoreTC -> RewriteH LCoreTC` | [`HERMIT.Dictionary.Debug`][4] | `bracket` |
|
`fix-intro :: RewriteH LCore` | [`HERMIT.Dictionary.FixPoint`][5] | `fixIntro` |
`fix-computation-rule :: BiRewriteH LCore` | [`HERMIT.Dictionary.FixPoint`][5] | `fixComputationRule` |
`fix-rolling-rule :: BiRewriteH LCore` | [`HERMIT.Dictionary.FixPoint`][5] | `fixRollingRule` |
`fix-fusion-rule :: CoreString -> CoreString -> CoreString -> RewriteH LCore -> RewriteH LCore -> RewriteH LCore -> BiRewriteH LCore` | [`HERMIT.Dictionary.FixPoint`][5] | `fixFusionRule` |
`fix-fusion-rule-unsafe :: CoreString -> CoreString -> CoreString -> RewriteH LCore -> RewriteH LCore -> BiRewriteH LCore` | [`HERMIT.Dictionary.FixPoint`][5] | `fixFusionRuleUnsafe` |
`fix-fusion-rule-unsafe :: CoreString -> CoreString -> CoreString -> BiRewriteH LCore` | [`HERMIT.Dictionary.FixPoint`][5] | `fixFusionRuleUnsafe` |
|
`fold :: HermitName -> RewriteH LCore` | [`HERMIT.Dictionary.Fold`][6] | `fold_` |
|
`static-arg :: RewriteH LCore` | [`HERMIT.Dictionary.Function`][7] | `staticArg` |
`static-arg-types :: RewriteH LCore` | [`HERMIT.Dictionary.Function`][7] | `staticArgTypes` |
`static-arg-pos :: [Int] -> RewriteH LCore` | [`HERMIT.Dictionary.Function`][7] | `staticArgPos` |
|
`deshadow-prog :: RewriteH LCore` | [`HERMIT.Dictionary.GHC`][8] | `deshadowProg` |
`dezombify :: RewriteH LCore` | [`HERMIT.Dictionary.GHC`][8] | `dezombify` |
|
|
`id :: RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `id_` |
`id :: RewriteH LCoreTC` | [`HERMIT.Dictionary.Kure`][11] | `id_` |
`success :: TransformH LCore ()` | [`HERMIT.Dictionary.Kure`][11] | `success` |
`fail :: String -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `fail_` |
`(<+) :: RewriteH LCore -> RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `(<+)` |
`(<+) :: TransformH LCore () -> TransformH LCore () -> TransformH LCore ()` | [`HERMIT.Dictionary.Kure`][11] | `(<+)` |
`(>>>) :: RewriteH LCore -> RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `(>>>)` |
`(>>>) :: BiRewriteH LCore -> BiRewriteH LCore -> BiRewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `(>>>)` |
`(>>>) :: RewriteH LCoreTC -> RewriteH LCoreTC -> RewriteH LCoreTC` | [`HERMIT.Dictionary.Kure`][11] | `(>>>)` |
`(>+>) :: RewriteH LCore -> RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `(>+>)` |
`try :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `try` |
`repeat :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `repeat_` |
`replicate :: Int -> RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `replicate_` |
`all :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `all_` |
`any :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `any_` |
`one :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `one` |
`all-bu :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `allBu` |
`all-td :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `allTd` |
`all-du :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `allDu` |
`any-bu :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `anyBu` |
`any-td :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `anyTd` |
`any-du :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `anyDu` |
`one-td :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `oneTd` |
`one-bu :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `oneBu` |
`prune-td :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `pruneTd` |
`innermost :: RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `innermost` |
`focus :: TransformH LCoreTC LocalPathH -> RewriteH LCoreTC -> RewriteH LCoreTC` | [`HERMIT.Dictionary.Kure`][11] | `focus` |
`focus :: TransformH LCoreTC LocalPathH -> TransformH LCoreTC String -> TransformH LCoreTC String` | [`HERMIT.Dictionary.Kure`][11] | `focus` |
`focus :: LocalPathH -> RewriteH LCoreTC -> RewriteH LCoreTC` | [`HERMIT.Dictionary.Kure`][11] | `focus` |
`focus :: LocalPathH -> TransformH LCoreTC String -> TransformH LCoreTC String` | [`HERMIT.Dictionary.Kure`][11] | `focus` |
`focus :: TransformH LCore LocalPathH -> RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `focus` |
`focus :: TransformH LCore LocalPathH -> TransformH LCore String -> TransformH LCore String` | [`HERMIT.Dictionary.Kure`][11] | `focus` |
`focus :: LocalPathH -> RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `focus` |
`focus :: LocalPathH -> TransformH LCore String -> TransformH LCore String` | [`HERMIT.Dictionary.Kure`][11] | `focus` |
`when :: TransformH LCore () -> RewriteH LCore -> RewriteH LCore` | [`HERMIT.Dictionary.Kure`][11] | `when_` |
`not :: TransformH LCore () -> TransformH LCore ()` | [`HERMIT.Dictionary.Kure`][11] | `not_` 



[1]: https://hackage.haskell.org/package/hermit/docs/HERMIT-Dictionary-Navigation.html
[2]: https://hackage.haskell.org/package/hermit/docs/HERMIT-Dictionary-AlphaConversion.html
[3]: https://hackage.haskell.org/package/hermit/docs/HERMIT-Dictionary-Composite.html
[4]: https://hackage.haskell.org/package/hermit/docs/HERMIT-Dictionary-Debug.html
[5]: https://hackage.haskell.org/package/hermit/docs/HERMIT-Dictionary-FixPoint.html
[6]: https://hackage.haskell.org/package/hermit/docs/HERMIT-Dictionary-Fold.html
[7]: https://hackage.haskell.org/package/hermit/docs/HERMIT-Dictionary-Function.html
[8]: https://hackage.haskell.org/package/hermit/docs/HERMIT-Dictionary-GHC.html

[11]: https://hackage.haskell.org/package/hermit/docs/HERMIT-Dictionary-Kure.html
 