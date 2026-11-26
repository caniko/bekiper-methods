# bekiper-methods

`bekiper-methods` ingests saved pose estimates, applies the recorded preparation
and scoring methods, and exports trial results. It covers the Neo/Imen open-field
test (NORT habituation), novel object recognition test and Y-maze. Video decoding,
pose estimation, geometry detection, orchestration and statistics are outside
this package.

Build the CLI from the root of this source tree:

```sh
cargo build --locked --release -p bekiper-methods --features cli
```

For standard CPython 3.12 or later (not free-threaded) on x86_64 Linux with
glibc 2.28 or later, install the wheel from PyPI with
`python -m pip install bekiper-methods`. It imports as `bekiper_methods`.

The [methods guide](https://caniko.github.io/bekiper-methods/) covers
prerequisites, tested examples and the assay definitions. Its source is in
[guide/src](guide/src/SUMMARY.md); build it with `mdbook build guide`.

Licensed under [EUPL-1.2](LICENSE). To cite, use [CITATION.cff](CITATION.cff)
and record the source revision in [PROVENANCE.md](PROVENANCE.md).
