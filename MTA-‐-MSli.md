# MTA - MSli

MSli provides on-demand program slicing for SVF's analysis of multithreaded
programs. It runs the main interleaving, lock, and flow-sensitive pointer
analyses over the retained program state.

## Benchmarks

Ready-to-run LLVM bitcode inputs for MTA analysis are available in the
[MTA-Benchmarks repository](https://github.com/JoelYYoung/MTA-Benchmarks).
Clone the repository alongside SVF:

```sh
git clone https://github.com/JoelYYoung/MTA-Benchmarks.git
```

## Build MTA

Clone and build SVF from its official repository:

```sh
git clone https://github.com/SVF-tools/SVF.git
cd SVF
bash ./build.sh
```

After modifying the MTA implementation, rebuild only the analyzer:

```sh
cmake --build Release-build --target mta -j
```

The resulting executable is `Release-build/bin/mta`.

Large inputs may require a high-memory server and several hours to finish.

## Run MTA

Run MSli on an LLVM bitcode file:

```sh
Release-build/bin/mta \
  -mta-enable-slicing=true -max-cxt=3 \
  ../MTA-Benchmarks/benchmarks/gvmd.bc
```

To run the analysis without slicing:

```sh
Release-build/bin/mta \
  -mta-enable-slicing=false -max-cxt=3 \
  ../MTA-Benchmarks/benchmarks/gvmd.bc
```

Add `-stat` to print phase timing, slice statistics, and result digest.
