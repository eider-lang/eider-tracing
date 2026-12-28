# Developing eider-tracing

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then tests/*.ei against their .out files and the examples of README.md and docs/reference.md
sh scripts/version.sh check
```

The scripts use the toolchain `eider` picks, or `$EIDER_TOOLCHAIN` (an installed toolchain or
an eider-lang checkout). Dependencies come from sibling checkouts (`../eider-http`, ...) when
they exist, or from `EIDER_PKG_OVERRIDE` / `EIDER_<NAME>`, else from their repositories
(`scripts/env.sh`). 

`tests/pool_test.ei` and `tests/otlp_tls_test.ei` link the toolchain's crypto backend.
`scripts/test.sh` prints `skip` for them when the compiler says the toolchain has none, and
with `NOCRYPTO=1` does not compile them at all (an eider-lang checkout would otherwise build a
backend into its own `target/crypto` on first use). A skipped test has not passed.
