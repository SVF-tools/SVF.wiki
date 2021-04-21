## 1.[Download VSCode on your PC (Windows/Ubuntu/MacOS)](https://code.visualstudio.com/Download)

- [vs_code_official_documents](https://code.visualstudio.com/docs)

## 2.Download VSCode Extension: CMake Tools

![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/download.jpg)

## 3.Download C/C++ Extension in VSCode
![]()

## 4. Build SVF

### a. open the CMake tools set the configure Args 
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/settings1.jpg)
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/settings2.jpg)
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/settings3.jpg)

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
## 5.cmake and build
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/build.jpg)
### Executable file will be stored in the Debug-build directory 

## 6. Debug with breakpoints
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/debug1.jpeg)
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/debug2.jpeg)
### select debug compiler depends on your pc system
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/debug3.png)
### Create launch.json to setup for your target program debug
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/debug4.png)
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/debug5.jpeg)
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
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/svfpic/debug6.jpeg)
### Or you can also set breakpoints and press F5 to start your debugging