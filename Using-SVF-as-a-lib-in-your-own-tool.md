**NOTE**: this is tested on Ubuntu 18.04 and Mac OS. SVF_Lib is contained both platforms .a file together, due to the different internal core. You just have to make sure libsvf_mac.a and libCudd_mac.a  (or libsvf_ubuntu.a and libCudd_ubuntu.a) has been added in your library.

# An external tool sample
Assume [`svf-ex.cpp`](https://github.com/SVF-tools/SVF/blob/master/tools/Example/svf-ex.cpp) is an external project using  SVF as its library (NOTE: svf-ex.cpp is actually a [builtin SVF tool](https://github.com/SVF-tools/SVF/blob/master/tools/Example/svf-ex.cpp), we use this to demonstrate you can simply integrate SVF as part of your toolchain). 

## 1. download and unzip [SVF static lib ](https://github.com/charles32110/SVF_Lib/archive/V1.0.0.tar.gz)
 ``` 
 wget https://github.com/charles32110/SVF_Lib/archive/V1.0.0.tar.gz
 tar -zxvf V1.0.0.tar.gz
 ``` 

## 2. cmake your project by pointing to the path of the downloaded SVF library ([example](https://github.com/SVF-tools/SVF-example))
```
git clone https://github.com/SVF-tools/SVF-example.git
cmake -DSVF_DIR:FILEPATH=path_to_svf_dir
make -j4
```

## A simple tree structure of an [example project](https://github.com/SVF-tools/SVF-example))
```
$ tree SVF-example
SVF-example
├── CMakeLists.txt
└── src
    ├── CMakeLists.txt  
    └── svf-ex.cpp     # driver program
```
where our templates are [CMakeList.txt](https://github.com/SVF-tools/SVF-example/blob/master/CMakeLists.txt), [src/CMakeLists.txt](https://github.com/SVF-tools/SVF-example/blob/master/src/CMakeLists.txt), [svf-ex.cpp](https://github.com/SVF-tools/SVF-example/blob/master/src/svf-ex.cpp)
