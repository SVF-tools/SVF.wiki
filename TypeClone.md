# TypeClone

TypeClone is implemented in SVF under the name `fstbhc`.

## Setup

[Build LLVM and Clang from source code](https://github.com/SVF-tools/SVF/wiki/Build-LLVM-and--Clang-from-source-code) **except** use [ctir-patched Clang](https://github.com/mbarbar/ctir/releases/download/v10/ctir-clang-v10.zip) instead of upstream Clang.

Then, with this LLVM build, [build SVF](https://github.com/SVF-tools/SVF/wiki/Setup-Guide-(CMake)), skipping steps 1 to 3.

Now the newly built `clang` and `clang++` can be used to build `ctir`-annotated code with the `-ctir` option.
TypeClone requires all bitcode to be `ctir`-annotated.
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