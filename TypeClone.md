# TypeClone

TypeClone is implemented in SVF under the name `fstbhc`.

## Setup

There are two parts to the setup:

1. Building SVF.
1. Obtaining a `ctir`-capable Clang since TypeClone requires all bitcode to be `ctir`-annotated.

### SVF

Clone the SVF repository.
```
  $ git clone https://github.com/SVF-tools/SVF
```

Change to the repository's directory.
```
  $ cd SVF
```

Build SVF.
```
  $ . build.sh
```
* If you are using macOS or Ubuntu, then you can obtain a pre-built `ctir`-capable Clang through this step by setting the `CTIR` variable (e.g. `$ CTIR=1 . build.sh`). This will give you `clang` and `clang++` compilers capable of building `ctir`-annotated bitcode in the directory pointed to by the `CTIR_DIR` variable set by `build.sh` (`$CLANG_DIR/clang{++}`). The next section (**`ctir`-capable Clang**) can be skipped.

SVF is now ready to use from `path/to/SVF/Release-build/bin/wpa`.

### `ctir`-capable Clang

Clone the `ctir`-Clang repository.
```
  $ git clone https://github.com/mbarbar/ctir
```

Change to the repository's directory
```
  $ cd ctir
```

Build LLVM and Clang following the [instructions provided by the LLVM project](https://clang.llvm.org/get_started.html), skipping the initial `git clone` and `cd` into the repository's directory, of course.

Now the newly built `clang`/`clang++` compilers can be used to build `ctir`-annotated LLVM bitcode.

### Building software to analyse

To build `ctir`-annotated code use the `-ctir` option with the downloaded or built `ctir`-capable Clang.

For example, `clang -ctir -S -emit-llvm program.c` will produce LLVM assembly, `program.ll`, ready to be analysed by TypeClone.
[WLLVM](https://github.com/travitch/whole-program-llvm) can also be used without any friction (errors that `-ctir` is an unknown option can be safely ignored).

## Analysing

To analyse a program with TypeClone, without considering reuse:
```
  $ wpa -fstbhc program.ll
```

To analyse a program with TypeClone, whilst considering reuse:
```
  $ wpa -fstbhc -tbhc-all-reuse program.ll
```

To only consider reuse at store instructions (and GEP instructions whose purpose is ultimately a store), replace `-tbhc-all-reuse` with `-tbhc-store-reuse`:
```
  $ wpa -fstbhc -tbhc-store-reuse program.ll
```

To print the type graph (text only):
```
  $ wpa -fstbhc -print-dchg program.ll
```

### Unit tests
In [Test-Suite](https://github.com/SVF-tools/Test-Suite), TypeClone unit tests are available in the `fstbhc_tests` directory.
To get the `build.sh` script to build and run these tests, build with the `CTIR` variable set (e.g. `$ CTIR=1 . build.sh`).
If you do not want `build.sh` to download `ctir`-Clang binaries, set the `CTIR_DIR` variable to point to the directory containing `ctir`-capable `clang` and `clang++` binaries (e.g. `$ CTIR=1 CTIR_DIR=/path/to/ctir/build/bin/ . build.sh`).