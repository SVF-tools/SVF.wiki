### Getting Started
The following installation guide has been tested on OSX 10.10.3 and Ubuntu 14.04, but it should work on most Linux-based systems.

Alternatively, we have also prepared a [virtual machine image](https://github.com/unsw-corg/SVF/wiki/Try-SVF-in-VirtualBox) for you to run SVF on any machine with VirtualBox installed.

> Build LLVM and Clang (if you have already done both, just skip it and jump to step 5)

1) Download [LLVM-3.7.0](http://llvm.org/releases/3.7.0/llvm-3.7.0.src.tar.xz), [clang-3.7.0](http://llvm.org/releases/3.7.0/cfe-3.7.0.src.tar.xz)

2) Unzip the LLVM and Clang source files
```
tar xf llvm-3.7.0.tar.xz
tar xf cfe-3.7.0.tar.xz
$mv cfe-3.7.0.src llvm-3.7.0.src/tools/clang
```

3) Create your target build folder and make
```
mkdir llvm-3.7.0.obj
cd llvm-3.7.0.obj
../llvm-3.7.0.src/configure --enable-assertions
make -j8  (or make -j8 ENABLE_OPTIMIZED=0 for debug version)
```

4) Add paths for LLVM and Clang
```
export LLVM_SRC=your_path_to_llvm-3.7.0.src
export LLVM_OBJ=your_path_to_llvm-3.7.0.obj
export PATH=$LLVM_OBJ/Release+Asserts/bin:$PATH
```


> Build SVF

5) Download the SVF source code

6) Clean the previous build configuration files
```
rm -rf Makefile.common && rm -rf configure
```

7) Change configure to point to your LLVM Path
```
vi autoconf/configure.ac
change value of LLVM_SRC_ROOT to $LLVM_SRC
change value of LLVM_OBJ_ROOT to $LLVM_OBJ
cd autoconf
./AutoRegen.sh
input your LLVM_SRC_ROOT and LLVM_OBJ_ROOT following the command line
```

8) Configure and make

Build the release version
```
./configure && make 
```
Build the debug version (make sure you have also installed the debug version of LLVM)
```
./configure && make ENABLE_OPTIMIZED=0
```

9) Compile a single-file C program to a LLVM bitcode file or compile and link multiple C files using [llvm-link](http://llvm.org/docs/CommandGuide/llvm-link.html).
To compile a complicated real-world project you may wish to use [LLVM gold plugin](http://llvm.org/docs/GoldPlugin.html). See [this](https://github.com/unsw-corg/SVF/wiki/Install-LLVM-Gold-Plugin-on-Ubuntu) guide to install it.
```
clang -c -emit-llvm -g example.c -o example.bc
```
```
clang -c -emit-llvm -g example1.c -o example1.bc
clang -c -emit-llvm -g example2.c -o example2.bc
llvm-link example1.bc example2.bc
```

10) [Analyze a llvm bit-code file using SVF](https://github.com/unsw-corg/SVF/wiki/User-Guide)
