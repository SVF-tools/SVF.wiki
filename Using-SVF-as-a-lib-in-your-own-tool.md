**NOTE**: this is tested on Ubuntu 18.04, but it should work for all the other Linux distributions/versions.
TODO: test on Mac OS.

# An external tool sample
Assume [`svf-ex.cpp`](https://github.com/SVF-tools/SVF/blob/master/tools/Example/svf-ex.cpp) is an external project using  SVF as its library (NOTE: svf-ex.cpp is actually a [builtin SVF tool](https://github.com/SVF-tools/SVF/blob/master/tools/Example/svf-ex.cpp), we use this to demonstrate you can simply integrate SVF as part of your tool chain). 

## 1. Download [SVF static lib ](https://github.com/JasonZhongZexin/SVF-Static-Lib/archive/SVF_Staitc_V1.0.0.tar.gz) and unzip the download file
 ``` 
 wget https://github.com/JasonZhongZexin/SVF-Static-Lib/archive/SVF_Staitc_V1.0.0.tar.gz
 tar -zxvf SVF_Staitc_V1.0.0.tar.gz
 ``` 
## 2. add SVF lib to your project CMakeLists (an example is avaliable [here](https://github.com/SVF-tools/SVF-example/blob/master/CMakeLists.txt#L32))
``` 
set(SVF_HEADER "${SVFLib}/include")
set(SVF_LIB "${SVFLib}/libsvf_static_lib.a")
set(LLVMCudd "${SVFLib}/libCudd.a")
```

## 3. Configure SVF lib path for cmake configuration and build your tool
```
cmake ../ -DSVFLib:FILEPATH=path_to_svflib
make -j4
```

## 4. Using CMake to build your tool (an example is available [here](https://github.com/SVF-tools/SVF-example))
CMake is easy to manage building `svf-ex.cpp` for you to start your own project quickly.
```
$ tree SVF-example
SVF-example
├── CMakeLists.txt
└── tools
    ├── CMakeLists.txt  
    └── svf-ex.cpp     # external tool
```
where our templates are [CMakeList.txt](https://github.com/SVF-tools/SVF-example/blob/master/CMakeLists.txt), [tools/CMakeLists.txt](https://github.com/SVF-tools/SVF-example/blob/master/tools/CMakeLists.txt), [svf-ex.cpp](https://github.com/SVF-tools/SVF-example/blob/master/tools/svf-ex.cpp)
