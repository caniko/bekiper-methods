# Installation

`bekiper-methods` takes a saved pose file and a resolved recipe for one trial
variant. It prepares the pose, scores the variant and exports the measurements.
The published recipe supports open field (OFT), novel object recognition (NORT)
and Y-maze. Pose estimation, video decoding and probing, arena detection from
frames, keypoint redetection, orchestration and statistics happen outside this
library in the full Bekiper engine or its post-analysis tooling.

## Rust and the command line

Use the standalone source tree for the revision you want to reproduce. The
wheel release gate pins Rust 1.98.1; the source export does not pin the CLI
toolchain. The CLI build needs a native linker, `pkg-config` and the system
HDF5 development libraries for reading `.h5`. From the root of the export:

```sh
cargo build --locked --release -p bekiper-methods --features cli
target/release/bekiper-methods --help
```

The Rust library is the `bekiper-methods` workspace member (imported as
`bekiper_methods`). Use a path dependency into the matching source tree.
The default `hdf5` feature enables HDF5 input.

## Python

In a standard CPython 3.12 or later virtual environment (not free-threaded) on
x86_64 Linux with glibc 2.28 or later, install the wheel of the release you
want to reproduce from PyPI:

```sh
python -m pip install bekiper-methods==0.2.0
python -c 'import bekiper_methods'
```

Each GitHub release also carries the same wheel and its `SHA256SUMS`. The wheel
uses NumPy; no Python Polars installation
is needed. Installing the wheel does not install the Rust CLI.

Continue with the [synthetic tutorial](tutorial.md) or the
[trial rerun](rerun.md).
