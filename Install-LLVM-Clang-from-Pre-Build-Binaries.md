>Install LLVM from pre-built binaries (if you have installed LLVM, just skip it and jump to [build SVF](https://github.com/SVF-tools/SVF/wiki/Setup-Guide-(CMake)))  
**1. Download LLVM and Clang Pre-Built Binaries from [LLVM Pre-Binaries Ubuntu 18.04](http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar.xz)**  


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
**4. [Build SVF](https://github.com/SVF-tools/SVF/wiki/Setup-Guide-(CMake))**