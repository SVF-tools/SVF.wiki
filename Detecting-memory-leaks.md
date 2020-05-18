## 1. Build SVF
Please refer to [SVF setup](https://github.com/SVF-tools/SVF/wiki/Setup-Guide-in-Local-Physical-Machine)

## 2. Compile your project into LLVM bc files

```
clang -c -emit-llvm -g example.c -o example.bc
```

To compile a complicated real-world project you may wish to use [WLLVM](https://github.com/travitch/whole-program-llvm) guide to install it.

*Use LLVM to compile a single C/C++ file to LLVM Bitcode (.bc) file:*

Compile your example.c into example.bc
```
export LLVM_COMPILER=clang

wllvm example.c -c -emit-llvm -g -o example.bc
```


## 3. Run SVF's memory leak detector on the generated bc file
```
cd SVF
. ./setup
saber -leak -stat=false example.bc
```

## 4. The printed memory leak results when analyzing this [test case](https://github.com/SVF-tools/PTABen/blob/master/mem_leak/sp1.c)

```
	 PartialLeak : memory allocation at : (ln: 23 fl: sp1.c)
		 conditional free path: 
		  --> (ln: 12 fl: sp1.c) 
```