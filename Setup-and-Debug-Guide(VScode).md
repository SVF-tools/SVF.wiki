1. Build [LLVM](https://github.com/llvm/llvm-project/releases/download/llvmorg-10.0.0/llvm-10.0.0.src.tar.xz) and SVF and download SVF-Example

2. Download [VSCode](https://code.visualstudio.com/download) and Set up Cmake Tool Extension
<pre>
In setting search Cmake Configure
Select Tool Kits to LLVM Clang
Set ENV Variable to DEBUG
</pre>

3. Add Cmake Arg, CMake and Build
<pre>
-DSVF_DIR=${HOME}/node_modules/SVF/SVF-osx
-DLLVM_DIR=/your/llvm/build/Dir
</pre>

4. Debug
<pre>Set breakpoints in the VSCode
F5 to Start</pre>
