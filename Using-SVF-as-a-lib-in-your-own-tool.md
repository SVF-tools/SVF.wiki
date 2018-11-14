**NOTE**: this is tested on Ubuntu 18.04, but it should work for all the other Linux distributions/versions.
TODO: test on Mac OS.

# An external tool sample
Assume [`wpa.cpp`](https://github.com/SVF-tools/SVF/blob/master/tools/WPA/wpa.cpp) is an external project using  SVF as its library (NOTE: wpa.cpp is actually a [builtin SVF tool](https://github.com/SVF-tools/SVF/blob/master/tools/WPA/wpa.cpp), we use this to demonstrate you can simply integrity SVF as part of your tool chain). After building SVF, you need to export the following environmental variables.

```
export SVF_HOME=your_svf_root_folder
export SVF_HEADER=$SVF_HOME/include
export SVF_LIB=$SVF_HOME/Release-build/lib
export LD_LIBRARY_PATH=$SVF_LIB
export LLVM_DIR=your_path_to_llvm-7.0.0.obj
```

## 1. Using llvm-config to build your tool
`llvm-config` is required (the version of `llvm-config` should be the same as the one compiles SVF).
```
clang++ -fno-rtti -I $SVF_HEADER wpa.cpp -o wpa.out $SVF_LIB/libLLVMSvf.a $SVF_LIB/CUDD/libLLVMCudd.a `llvm-config --cxxflags --ldflags --libs --system-libs`
```
Here:
- `-fno-rtti`: SVF itself (and maybe also the underlying LLVM library) is built with this option;
- `-I $SVF_HEADER`: include SVF headers;
- `$SVF_LIB/libLLVMSvf.a $SVF_LIB/CUDD/libLLVMCudd.a`: link the tool with `libLLVMSvf.a` and `libLLVMCudd.a` dependencies;
- `llvm-config --cxxflags --ldflags --libs --system-libs`: include LLVM directories, use LLVM CPP flags, and link with ALL possible LLVM libraries

NOTE: The order of "$SVF_LIB/libLLVMSvf.a $SVF_LIB/CUDD/libLLVMCudd.a \`llvm-config --libs --system-libs\`" should be preserved, otherwise it may cause linking error.

Now you have the executable `wpa.out` as an external tool using SVF as a library.

If you would like to link with the SVF shared library `Svf.so`, you can use
```
clang++ -fno-rtti -I $SVF_HEADER wpa.cpp -o wpa.out $SVF_LIB/Svf.so $SVF_LIB/CUDD/libLLVMCudd.a `llvm-config --cxxflags --ldflags --libs --system-libs`
```

## 2. Using CMake to build your tool (an example is available [here](https://github.com/SVF-tools/SVF-example))
CMake is easy to manage building `wpa.cpp` for you to start your own project quickly.
```
$ tree SVF-example
SVF-example
├── CMakeLists.txt
└── tools
    ├── CMakeLists.txt  
    └── wpa.cpp     # external tool
```
where our templates are [CMakeList.txt](https://github.com/SVF-tools/SVF-example/blob/master/CMakeLists.txt), [tools/CMakeLists.txt](https://github.com/SVF-tools/SVF-example/blob/master/tools/CMakeLists.txt), [wpa.cpp](https://github.com/SVF-tools/SVF-example/blob/master/tools/wpa.cpp)


Just like [building SVF with CMake](https://github.com/SVF-tools/SVF/wiki/Setup-Guide-(CMake)), you need to export LLVM_DIR environment to the directory that contains `LLVMConfig.cmake` or `LLVM-Config.cmake`; this directory is usually `/usr/lib/llvm-7/lib` if you install from package managers such as apt-get on Ubuntu, or `/usr/local/lib/cmake/llvm` if you build LLVM from source code with CMake with default install PREFIX directory. Again, this directory should be the same as the one that you exported when building SVF. 
