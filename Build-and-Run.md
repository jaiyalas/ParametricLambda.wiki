## Build

User can build this repository easily with cabal:

```
> cabal configure
> cabal build
```

## Defined Flags

Two flags are provided for configuration

* lib-only: turn on to build library only
* ui: turn on to build executable interactive environment

## Execute

Executing default static demo program.

```
> cabal run demo
```

Executing default interactive demo program.

```
> cabal run ui
```