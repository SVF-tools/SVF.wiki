## 1.[Download VSCode varies your pc system  Windows/Ubuntu/MacOS](https://code.visualstudio.com/Download)

- [vs_code_official_documents](https://code.visualstudio.com/docs)

## 2.Download VSCode Extension: CMake Tools

![](https://github.com/charles32110/svfpic/blob/main/download.jpg)

## 3.Download C/C++ Extension
![]()

## 4.New user/developer
- for release model: 
```cpp
cd SVF
./build.sh
#you will be noticed the executable file will be stored in Release-build directory
```
- for debug model:
```
cd SVF
./build.sh debug
# you will noticed the executable file will be stored in the Debug-build directory
```
Then you can use the wpa/dvf/saber/svf-ex as the applications

## 5.Continous user/developer

### a. open the CMake tools set the configure Args 
![](https://github.com/charles32110/svfpic/blob/main/settings1.jpg)
![](https://github.com/charles32110/svfpic/blob/main/settings2.jpg)
![](https://github.com/charles32110/svfpic/blob/main/settings3.jpg)

### Or b.create the settings.json in the current workspace 
#### ./SVF/.vscode/settings.json 
```

{
    "cmake.buildDirectory": "${workspaceFolder}/Debug-build",
    "cmake.sourceDirectory": "${workspaceFolder}",
    "cmake.configureArgs": [
        "-DLLVM_DIR=/Users/charles/guanqin/analysis/clang10"
    ]
}
```

## 6.cmake and build
![](https://github.com/charles32110/svfpic/blob/main/build.jpg)
#### Executable file will be stored in the Debug-build directory 

## 7. Debug with break points

