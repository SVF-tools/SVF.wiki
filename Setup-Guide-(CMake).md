
> Build LLVM and Clang (if you have already done both, just skip it and jump to step 5)

1) Download [LLVM-7.0.0](http://llvm.org/releases/7.0.0/llvm-7.0.0.src.tar.xz), [clang-7.0.0](http://llvm.org/releases/7.0.0/cfe-7.0.0.src.tar.xz)

2) Unzip the LLVM and Clang source files
```
tar xf llvm-7.0.0.src.tar.xz
tar xf cfe-7.0.0.src.tar.xz
mv cfe-7.0.0.src llvm-7.0.0.src/tools/clang
```

3) Create your target build folder and make
```
mkdir llvm-7.0.0.obj
cd llvm-7.0.0.obj
cmake -DCMAKE_BUILD_TYPE=MinSizeRel ../llvm-7.0.0.src (or add "-DCMAKE_BUILD_TYPE:STRING=Release" for release version)
make -j8  
```

4) Add paths for LLVM and Clang
```
export LLVM_SRC=your_path_to_llvm-7.0.0.src
export LLVM_OBJ=your_path_to_llvm-7.0.0.obj
export LLVM_DIR=your_path_to_llvm-7.0.0.obj
export PATH=$LLVM_DIR/bin:$PATH
```


> Build SVF

5) Download the SVF source code
```
git clone https://github.com/unsw-corg/SVF.git SVF
```

6) Build SVF using cmake (Alternatively, you can also use [build.sh](https://github.com/unsw-corg/SVF/blob/master/build.sh) to build release or debug version of SVF)
```
cd SVF
mkdir Release-build
cd Release-build
cmake ../
make -j4
```

   Debug build
```
cd SVF
mkdir Debug-build
cd Debug-build
cmake -D CMAKE_BUILD_TYPE:STRING=Debug ../
make -j4
```

7) Add paths for SVF ($SVF_HOME is the directory of SVF source code repo on your local machine)
```
export PATH=$SVF_HOME/Release-build/bin:$PATH
```

8) Compile a single-file C program to a LLVM bitcode file or compile and link multiple C files using [llvm-link](http://llvm.org/docs/CommandGuide/llvm-link.html).
To compile a complicated real-world project you may wish to use [LLVM gold plugin](http://llvm.org/docs/GoldPlugin.html). See [this](https://github.com/unsw-corg/SVF/wiki/Install-LLVM-Gold-Plugin-on-Ubuntu) guide to install it.
```
clang -c -emit-llvm -g example.c -o example.bc
```
```
clang -c -emit-llvm -g example1.c -o example1.bc
clang -c -emit-llvm -g example2.c -o example2.bc
llvm-link example1.bc example2.bc
```

9) [Analyze a llvm bit-code file using SVF](https://github.com/unsw-corg/SVF/wiki/User-Guide)