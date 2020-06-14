**NOTE**: this is tested on Ubuntu 18.04, but it should work for all the other Linux distributions/versions.
TODO: test on Mac OS.

# An external tool sample
Assume [`svf-ex.cpp`](https://github.com/SVF-tools/SVF/blob/master/tools/Example/svf-ex.cpp) is an external project using  SVF as its library (NOTE: svf-ex.cpp is actually a [builtin SVF tool](https://github.com/SVF-tools/SVF/blob/master/tools/Example/svf-ex.cpp), we use this to demonstrate you can simply integrate SVF as part of your tool chain). 

## 1. Download SVF lib and LLVM
Download SVF lib from [npm](https://www.npmjs.com/package/svf-lib)
 ``` 
sudo npm install -g svf-lib
 ``` 
Setup LLVM DIR
 ``` 
export LLVM_DIR=path_to_svflib/llvm-10.0.0.obj
 ``` 
### Alternatively, you can also download svf lib release package from GitHub 
 ``` 
wget https://github.com/charles32110/SVF_Lib/archive/V1.0.0.tar.gz
tar -zxvf V1.0.0.tar.gz
 ``` 
## 2. Configure SVF lib path for cmake configuration and build your project
```
cmake -DSVF_DIR=path_to_svflib
make -j4
```
- Normally your path to the svf lib is  `/usr/local/lib/node_modules/svf_lib`.
- You are able to check your installed npm package and its path via command `npm list -g`. 
- The command `npm config get prefix` will also return the location where your package will be installed on your machine.
An example of this:
```
$ npm list -g
/usr/local/lib
└── svf-lib@1.0.0
```
This shows that the path of your svf_lib is `/usr/local/lib/node_modules/svf_lib`.
## 3. Using CMake to build your tool (an example is available [here](https://github.com/SVF-tools/SVF-example))
CMake is easy to manage building `svf-ex.cpp` for you to start your own project quickly.
```
$ tree SVF-example
SVF-example
├── CMakeLists.txt
└── src
    ├── CMakeLists.txt  
    └── svf-ex.cpp     # external tool
```
where our templates are [CMakeList.txt](https://github.com/SVF-tools/SVF-example/blob/master/CMakeLists.txt), [src/CMakeLists.txt](https://github.com/SVF-tools/SVF-example/blob/master/src/CMakeLists.txt), [svf-ex.cpp](https://github.com/SVF-tools/SVF-example/blob/master/src/svf-ex.cpp)
