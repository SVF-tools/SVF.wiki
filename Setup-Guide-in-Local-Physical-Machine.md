> Build LLVM and Clang (if you have already done both, just skip it and jump to step 2 to build SVF. )   

**1.Install LLVM and Clang from Pre Build Binaries (Alternatively, you can also [build LLVM and Clang from source code](https://github.com/SVF-tools/SVF/wiki/Build-LLVM-and--Clang-from-source-code))**  
There are two ways to install and build LLVM and Clang:  
(1) [Install LLVM and Clang from Pre Build Binaries](https://github.com/SVF-tools/SVF/wiki/Install-LLVM-and-Clang-from-Pre-Build-Binaries) **(Recommend)**  
  
> Build SVF  

**2. Download the SVF source code**
```
git clone https://github.com/SVF-tools/SVF.git SVF
```
**3. Build SVF using cmake (Alternatively, you can also use [build.sh](https://github.com/SVF-tools/SVF/blob/master/build.sh) to build release or debug version of SVF)**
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
**4. Add paths for SVF ($SVF_HOME is the directory of SVF source code repo on your local machine)**
```
export PATH=$SVF_HOME/Release-build/bin:$PATH
```
**5. Compile a single-file C program to a LLVM bitcode file or compile and link multiple C files using [llvm-link](http://llvm.org/docs/CommandGuide/llvm-link.html). To compile a complicated real-world project you may wish to use [WLLVM](https://github.com/travitch/whole-program-llvm) guide to install it.**
```
clang -c -emit-llvm -g example.c -o example.bc
```
```
clang -c -emit-llvm -g example1.c -o example1.bc
clang -c -emit-llvm -g example2.c -o example2.bc
llvm-link example1.bc example2.bc
```
**6. [Analyze a llvm bit-code file using SVF](https://github.com/SVF-tools/SVF/wiki/User-Guide)**