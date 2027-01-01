# Installation & Build Recipes

`libcode` needs FOL `0.11.1` or newer with `fol_model = "memo"` and depends only on FOL's bundled `std` library.

## Adding `libcode` as a Dependency

Declare `libcode` in your package's `build.fol`:

```fol
build.add_dep({
    alias = "libcode",
    source = "git",
    target = "git+https://github.com/fol-libs/libcode.git",
    version = "tag:v0.1.1",
});
```

Then import it from your FOL source files:

```fol
use std: pkg = {"std"};
use libcode: pkg = {"libcode"};
```

Root types live directly in the `libcode::` namespace (`libcode::CodeError`, `libcode::Uuid`, `libcode::Ulid`, `libcode::VarintResult`, etc.), and every codec or ID generator lives under its module namespace (`libcode::hex::*`, `libcode::base64::*`, `libcode::uuid::*`, `libcode::ulid::*`, `libcode::nanoid::*`, etc.).

## Local Development Commands

Project recipes are defined in `.make.lua` for [oslo](https://github.com/termworks/oslo):

| Command | Description |
|---|---|
| `oslo make fmt` | Format all `.fol` files in `build.fol`, `src/`, and `test/` |
| `oslo make fmt-check` | Fail if any `.fol` file is not formatted |
| `oslo make check` | Typecheck, borrow-check, and verify all 25 Lean-4 kernel `thm` proofs |
| `oslo make test` | Compile and run all 13 module + 1,000-iter fuzz test suites (`test/main.fol`) |
| `oslo make verify` | Full local gate (`fmt-check` + `check` + `test`) |
| `oslo make build` | Build release static library into `.fol/install/lib/liblibcode.a` |
| `oslo make clean` | Remove `.fol/` build artifacts |

## Building This Documentation Book

With `mdbook` installed:

```sh
mdbook build book
```

The rendered HTML is written to `book/book/` (ignored by git).
