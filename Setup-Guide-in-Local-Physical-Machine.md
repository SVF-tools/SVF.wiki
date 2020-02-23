> Build LLVM and Clang (if you have already done both, just skip it and jump to step 5 to build SVF. )   


**1. Download [LLVM and Clang Pre-Built Binaries Ubuntu 18.04](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar.xz) (For other operating systems, please download corresponding llvm-clang binaries from [LLVM download page](http://releases.llvm.org/download.html))**  

_Alternatively, you can also [build LLVM and Clang from source code](https://github.com/SVF-tools/SVF/wiki/Build-LLVM-and--Clang-from-source-code)_

**2. Unzip the downloaded file**  
```
xz -d clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar.xz
tar -xvf clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar
```
**3. Add paths for LLVM and Clang**  
_The path should be your download file's /bin path_ 
```
export LLVM_HOME=your_path_to_clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04/bin
export LLVM_DIR=$LLVM_HOME
export PATH=$LLVM_HOME:$PATH
```
  
> Build SVF  

**4. Download the SVF source code**
```
git clone https://github.com/SVF-tools/SVF.git SVF
```
**5. Build SVF using cmake (Alternatively, you can also use [build.sh](https://github.com/SVF-tools/SVF/blob/master/build.sh) to build release or debug version of SVF)** 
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

You can also specify a CXX_COMPILER and your $LLVM_HOME for your build
```
cmake -DCMAKE_CXX_COMPILER=your_path_to_clang/clang++ -DLLVM_DIR=$LLVM_HOME
make -j4
```

**6. Add paths for SVF ($SVF_HOME is the directory of SVF source code repo on your local machine)**
```
export PATH=$SVF_HOME/Release-build/bin:$PATH
```
**7. Compile a single-file C program to a LLVM bitcode file or compile and link multiple C files using [llvm-link](http://llvm.org/docs/CommandGuide/llvm-link.html). To compile a complicated real-world project you may wish to use [WLLVM](https://github.com/travitch/whole-program-llvm) guide to install it.**
```
clang -c -emit-llvm -g example.c -o example.bc
```
```
clang -c -emit-llvm -g example1.c -o example1.bc
clang -c -emit-llvm -g example2.c -o example2.bc
llvm-link example1.bc example2.bc
```
**8. [Analyze a llvm bit-code file using SVF](https://github.com/SVF-tools/SVF/wiki/User-Guide)**