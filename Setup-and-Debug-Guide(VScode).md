## 1.[Download VSCode varies your pc system  Windows/Ubuntu/MacOS](https://code.visualstudio.com/Download)

- [vs_code_official_documents](https://code.visualstudio.com/docs)

## 2.Download VSCode Extension: CMake Tools

![](https://github.com/charles32110/svfpic/blob/main/download.jpg)

## 3.Download C/C++ Extension
![]()

## 4.New user/developer
### for release model: 
```cpp
cd SVF
./build.sh
### you will be noticed the executable file will be stored in Release-build directory
```
### for debug model:
```
cd SVF
./build.sh debug
# you will noticed the executable file will be stored in the Debug-build directory
```
### Then you can use the wpa/dvf/saber/svf-ex as the applications

## 5.Continous user/developer

### a. open the CMake tools set the configure Args 
![](https://github.com/charles32110/svfpic/blob/main/settings1.jpg)
![](https://github.com/charles32110/svfpic/blob/main/settings2.jpg)
![](https://github.com/charles32110/svfpic/blob/main/settings3.jpg)

### Or b.create the settings.json in the current workspace 
### ./SVF/.vscode/settings.json 
```

{
    "cmake.buildDirectory": "${workspaceFolder}/Debug-build",
    "cmake.sourceDirectory": "${workspaceFolder}",
    "cmake.configureArgs": [
        "-DLLVM_DIR=/Users/charles/guanqin/analysis/clang10"
    ]
}
```
#### for further settings please refer to [microsoft_VSCode_settings_doc](https://github.com/microsoft/vscode-cmake-tools/blob/develop/docs/cmake-settings.md)
## 6.cmake and build
![](https://github.com/charles32110/svfpic/blob/main/build.jpg)
### Executable file will be stored in the Debug-build directory 

## 7. Debug with breakpoints
![](https://github.com/charles32110/svfpic/blob/main/debug1.jpeg)
![](https://github.com/charles32110/svfpic/blob/main/debug2.jpeg)
### select debug compiler depends on your pc system
![](https://github.com/charles32110/svfpic/blob/main/debug3.png)
### Create launch.json to setup for your target program debug
![](https://github.com/charles32110/svfpic/blob/main/debug4.png)
![](https://github.com/charles32110/svfpic/blob/main/debug5.jpeg)
### /SVF/.vscode/launch.json
```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "clang++ - Build and debug active file",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/Debug-build/bin/wpa",
            "args": ["-ander","/Users/charles/s.bc"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "MIMode": "lldb"
            // "preLaunchTask": "C/C++: clang++ build active file"
        }
    ]
}
```
 
### debug mode
![](https://github.com/charles32110/svfpic/blob/main/debug6.jpeg)
### Or you can also set breakpoints and press F5 to start your debugging