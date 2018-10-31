**NOTE**: this is tested on Ubuntu 18.04, but it should work for all the other Linux distributions/versions.
TODO: test on Mac OS.

# A Sample External Tool
Assume [`wpa.cpp`](https://github.com/SVF-tools/SVF/blob/master/tools/WPA/wpa.cpp) is an external CPP file written by an SVF library user (NOTE: wpa.cpp is actually [a builtin SVF tool](https://github.com/SVF-tools/SVF/blob/master/tools/WPA/wpa.cpp), we only use this to demonstrate how to use SVF as a library). Before building your tool, export the following environmental variables.

```
export SVF_HOME=your_svf_root_folder
export SVF_HEADER=$SVF_HOME/include
export SVF_LIB=$SVF_HOME/Release-build/lib
```

## 1. Using llvm-config to build your tool
It is required that `llvm-config` used for the external tool whose version is the same as the one compiles SVF.
```
clang++ -fno-rtti -I $SVF_HEADER wpa.cpp -o wpa.out $SVF_LIB/libLLVMSvf.a $SVF_LIB/libLLVMCudd.a `llvm-config --libs --system-libs`
```
Here:
- `-fno-rtti`: SVF itself (and maybe also the underlying LLVM library) is built with this option;
- `-I $SVF_HEADER`: include SVF header directory
- `$SVF_LIB/libLLVMSvf.a $SVF_LIB/libLLVMCudd.a`: link the tool with `libLLVMSvf.a` and `libLLVMCudd.a` dependencies;
- `llvm-config -ldflags --libs --system-libs`: link with ALL possible LLVM libraries

NOTE: The order of "$SVF_LIB/libLLVMSvf.a $SVF_LIB/libLLVMCudd.a \`llvm-config --libs --system-libs\`" should be preserved, otherwise it may cause linker error.

Now you have the executable `wpa.out` as an external tool using SVF as a library.

If you would like to link with the SVF shared library `Svf.so`, you can use
```
clang++ -fno-rtti -I $SVF_HEADER wpa.cpp -o wpa.out $SVF_LIB/Svf.so $SVF_LIB/libLLVMCudd.a `llvm-config --libs --system-libs`
```
Since this links with shared library, when running `wpa.out`, you should `export LD_LIBRARY_PATH=$SVF_LIB` in order to make `wpa.out` find the shared library it uses.

## 2. Using CMake to build your tool (a full package example is available [here](https://github.com/SVF-tools/SVF-example))
More conventionally, you can manage building `wpa.cpp` with CMake (out of LLVM source code).
```
$ tree SVF-example
SVF-example
├── CMakeLists.txt
└── tools
    ├── CMakeLists.txt  
    └── wpa.cpp     # external tool
```
where our templates are [CMakeList.txt](https://github.com/SVF-tools/SVF-example/blob/master/CMakeLists.txt), [tools/CMakeLists.txt](https://github.com/SVF-tools/SVF-example/blob/master/tools/CMakeLists.txt), [wpa.cpp](https://github.com/SVF-tools/SVF-example/blob/master/tools/wpa.cpp)


Just like [building SVF with CMake](https://github.com/SVF-tools/SVF/wiki/Setup-Guide-(CMake)), you need to export LLVM_DIR environment to the directory that contains `LLVMConfig.cmake` or `LLVM-Config.cmake` in advance; this directory is usually `/usr/lib/llvm-7/lib` if you install from package managers such as apt-get on Ubuntu, or `/usr/local/lib/cmake/llvm` if you build LLVM from source code with CMake with default install PREFIX directory. Again, this directory should be the same as the one that you exported when building SVF. 
