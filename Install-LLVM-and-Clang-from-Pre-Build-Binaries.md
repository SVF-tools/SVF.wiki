> Build LLVM and Clang (if you have already done both, just skip it and jump to step 5 to build SVF. )   


**1. Download LLVM and Clang Pre-Built Binaries from [LLVM Pre-Binaries Ubuntu 18.04](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar.xz) (Alternatively, you can also [build LLVM and Clang from source code](https://github.com/SVF-tools/SVF/wiki/Build-LLVM-and--Clang-from-source-code))**  
_For other operating systems, please download the match pre-build binaries file from [LLVM download page](http://releases.llvm.org/download.html)._
  
**2. Unzip the downloaded file**  
```
xz -d clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar.xz
tar -xvf clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar
```
**3. Add paths for LLVM and Clang**  
_The path should be your download file's /bin path_ 
```
export LLVM_HOME=clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04/bin
export PATH=$LLVM_HOME:$PATH
```
**Reboot the system to apply the change**  
**4. [Build SVF](https://github.com/SVF-tools/SVF/wiki/Setup-Guide-(-CMake-))**
  
> Build SVF  

**5. Download the SVF source code**
```
git clone https://github.com/SVF-tools/SVF.git SVF
```
**6. Build SVF using cmake (Alternatively, you can also use [build.sh](https://github.com/SVF-tools/SVF/blob/master/build.sh) to build release or debug version of SVF)**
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
**7. Add paths for SVF ($SVF_HOME is the directory of SVF source code repo on your local machine)**
```
export PATH=$SVF_HOME/Release-build/bin:$PATH
```
**8. Compile a single-file C program to a LLVM bitcode file or compile and link multiple C files using [llvm-link](http://llvm.org/docs/CommandGuide/llvm-link.html). To compile a complicated real-world project you may wish to use [WLLVM](https://github.com/travitch/whole-program-llvm) guide to install it.**
```
clang -c -emit-llvm -g example.c -o example.bc
```
```
clang -c -emit-llvm -g example1.c -o example1.bc
clang -c -emit-llvm -g example2.c -o example2.bc
llvm-link example1.bc example2.bc
```
**9. [Analyze a llvm bit-code file using SVF](https://github.com/SVF-tools/SVF/wiki/User-Guide)**