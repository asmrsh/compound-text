# compound-text

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1485645003.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872180826&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

Bounded X11 COMPOUND_TEXT to UTF-8 conversion in freestanding x86-64 assembly.

ct_utf8 converts X11 COMPOUND_TEXT to UTF-8 in a caller-owned nonoverlapping buffer. Input is limited to 256 KiB and output capacity to 1 MiB. No NUL is appended. Malformed or unmappable input returns -84; unsupported mandatory extensions -95; insufficient space -28; configured bounds -7; invalid ranges -22. A failed conversion does not modify the output. The included mapping generator and oracle tests are development tools only.

## Build and use

Requires ASMR and GNU binutils on Linux x86-64.

```sh
asmr sync
asmr build --release --no-check
asmr test --no-check
```

Consumers add `compound-text = "0.1.0"` to `[dependencies]` in `asmr.toml` and run `asmr sync`.
Link the static archive and include `compound-text/api.inc` for the register contracts.

Extracted from [ztty](https://github.com/LIghtJUNction/ztty/tree/ad1cd5668c86eb1ab222fdd79eda110f0b41c465).
The explicit --no-check skips ASFF diagnostics for internal custom register contracts and include resolution; namespace lint, assembly, link and behavioral checks still run.

The production library is assembly; Python, C and system-library oracles are for testing only.
