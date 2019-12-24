>Build LLVM and Clang (if you have already done both, just skip it and jump to step 5)  
1. Download LLVM and Clang Pre-Built Binaries from [LLVM download page](http://releases.llvm.org/download.html)
base on the operating system  
+ [macOS](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-x86_64-darwin-apple.tar.xz)
+ [FreeBSD11 AMD64](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-amd64-unknown-freebsd11.tar.xz)
+ [FreeBSD11 i386](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-i386-unknown-freebsd11.tar.xz.sig)
+ [AArch64 Linux](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-aarch64-linux-gnu.tar.xz)
+ [armv7a Linux](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-armv7a-linux-gnueabihf.tar.xz)
+ [SuSE Linux Enterprise Server 11SP3 x86_64](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-x86_64-linux-sles11.3.tar.xz)
+ [Ubuntu 14.04](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-14.04.tar.xz)
+ [Ubuntu 16.04](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-16.04.tar.xz)
+ [Ubuntu 18.04](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar.xz)
+ [Ubuntu 19.04 ](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-x86_64-pc-linux-gnu.tar.xz.sig)
+ [PowerPC64LE Red Hat Enterprise Linux 7.4 ](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-powerpc64le-linux-rhel-7.4.tar.xz)
+ [PowerPC64LE Ubuntu 16.04 ](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-powerpc64le-linux-ubuntu-16.04.tar.xz)
+ [Solaris 11.4 AMD64 ](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-amd64-pc-solaris2.11.tar.xz)
+ [Solaris 11.4 SPARCv9 ](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-sparcv9-sun-solaris2.11.tar.xz)
+ [Windows (32-bit)](http://releases.llvm.org/9.0.0/LLVM-9.0.0-win32.exe)
+ [Windows (64-bit) ](http://releases.llvm.org/9.0.0/LLVM-9.0.0-win64.exe.sig)
  
2. Unzip the downloaded file  
```
xz -d clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar.xz
tar -xvf clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar
```
3. Add paths for LLVM and Clang  
the path should be your download file's /bin path 
```
export LLVM_HOME=clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04/bin
export PATH=$LLVM_HOME:$PATH
```
Reboot the system to apply the change 
>Build SVF  
4. Download the SVF source code  
```
git clone https://github.com/SVF-tools/SVF.git SVF
```
5. Build SVF using cmake (Alternatively, you can also use build.sh to build release or debug version of SVF)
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
6. Add paths for SVF ($SVF_HOME is the directory of SVF source code repo on your local machine)
```
export PATH=$SVF_HOME/Release-build/bin:$PATH
```
7. Compile a single-file C program to a LLVM bitcode file or compile and link multiple C files using [llvm-link](http://llvm.org/docs/CommandGuide/llvm-link.html). To compile a complicated real-world project you may wish to use [WLLVM ](https://github.com/travitch/whole-program-llvm)guide to install it.  
```
clang -c -emit-llvm -g example.c -o example.bc
```
```
clang -c -emit-llvm -g example1.c -o example1.bc
clang -c -emit-llvm -g example2.c -o example2.bc
llvm-link example1.bc example2.bc
```
8. [Analyze a llvm bit-code file using SVF](https://github.com/SVF-tools/SVF/wiki/User-Guide)