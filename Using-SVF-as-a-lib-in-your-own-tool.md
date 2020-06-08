**NOTE**: this is tested on Ubuntu 18.04, but it should work for all the other Linux distributions/versions.
TODO: test on Mac OS.

# An external tool sample
Assume [`wpa.cpp`](https://github.com/SVF-tools/SVF/blob/master/tools/WPA/wpa.cpp) is an external project using  SVF as its library (NOTE: wpa.cpp is actually a [builtin SVF tool](https://github.com/SVF-tools/SVF/blob/master/tools/WPA/wpa.cpp), we use this to demonstrate you can simply integrate SVF as part of your tool chain). After building SVF, you need to export the following environmental variables.

## 1. Download [SVF static lib ](https://github.com/JasonZhongZexin/SVF-Static-Lib/archive/SVF_Staitc_V1.0.0.tar.gz) and unzip the download file
 ``` 
 wget https://github.com/JasonZhongZexin/SVF-Static-Lib/archive/SVF_Staitc_V1.0.0.tar.gz
 tar -zxvf SVF_Staitc_V1.0.0.tar.gz
 ``` 
## 2. Setup SVF static lib environment
``` 
export SVF_lib=your_path_to_SVF_Staitc_V1.0.0
export SVF_HEADER=$SVF_lib/include
export SVF_LIB=$SVF_lib/libsvf_static_lib.a
export LLVM_CUDD=$SVF_lib/libCudd.a
export LLVM_DIR=your_path_to_llvm-10.0.0.obj
```

## 3. Using CMake to build your tool (an example is available [here](https://github.com/SVF-tools/SVF-example))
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
