# Welcome to the ParametricLambda wiki!

ParametricLambda is an implementation of parametric lambda calculus using Haskell(ghc-7.10.2). ParametricLambda (will) provides following features

* providing a fully functional environment for programming with lambda calculus
* allowing users to setup which evaluating strategy he/she want to use
* allowing users to use few Haskell build-in functions/data

Besides, (so far) ParametricLambda also provides two executable programs for demo. The first one is a purely static demonstrating and is default active. You can run it by `> cabal run demo`. The second program is an interactive environment in console. By default, it is inactive, you can build it with `> cabal configure -f ui` and execute with `> cabal run ui`.

## building and executing

### default building 

> cabal configure
> cabal build

### flags

Two flags are provided for configuration

* lib-only: turn on to build library only
* ui: turn on to build executable interactive environment

### executing

Executing default static demo program.

```
> cabal run demo
```

Executing default interactive demo program.

```
> cabal run ui
```