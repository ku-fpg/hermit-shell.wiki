Navigation is how you get around the abstract syntax tree. Navigation is the analog of changing directory at a unix prompt.

### Data Types

Type           | Purpose 
---------------|---------
`Crumb`        | Single-level decent into the AST 
`LocalPath`    | Opaque list of Crumbs; a path from where you are 
`GlobalPath`   | Opaque list of Crumbs; a path from the root
`Considerable` | Language constructs that can be zoomed to

`Crumb`, `LocalPath`, and `GlobalPath` are all concepts from KURE. The specifics of `Crumb`, and `Considerable`, are from HERMIT.

#### Crumb

    appFun :: Crumb
    sendCrumb :: Crumb -> Shell () -- TODO: rename as followCrumb.

    -- Proposal, smart follow
    follow    :: Path p => p -> Shell ()
    instance Path Crumb 
    instance Path LocalPath

Example:

    sendCrumb appFun

Concepts:

   -- HERMIT
   (@@) :: Context -> Crumb -> Context


## LocalPath

`LocalPath` is a list of `Crumb`s. Like a path in unix, it can contain nonsense.

## Considerable

`Considerable` is a context-specific mechanism for generating a `LocalPath`.




