## 1.Prepare for the env.

#### 1.1 Pull SVF in your machine: ` git clone https://github.com/SVF-tools/SVF.git`.
#### 1.2 Briefly install and use pre-built binaries [LLVM-16.0.0](https://releases.llvm.org/download.html).

## 2. Install CLion and import SVF in CLion

#### 2.1 Install CLion from [JetBrains](https://www.jetbrains.com/clion/).
#### 2.2 Import SVF and open it in CLion.

![01](https://github.com/SVF-tools/SVF/assets/23625746/fbdde9bb-f9e1-402a-9c66-568b0d20c33d)

## 3. Setup for the Toolchain and Cmake ENV

#### 3.1 Choose Settings / Preferences to set [Build, Execution, Deployment](https://www.jetbrains.com/help/clion/settings-build-execution-deployment.html) toolchains C/C++ compiler with the just downloaded binaries [LLVM_16.0.0](http://releases.llvm.org/download.html) path.

- For C compiler, choose the executable file.(LLVM/bin/clang-16)
- For C++ compiler, choose the executable file.(LLVM/bin/clang++)
![02](https://github.com/SVF-tools/SVF/assets/23625746/910026b0-6351-49ef-97bb-e18b0f0b43c2)

#### 3.2 Choose Settings / Preferences to set [CMake](https://www.jetbrains.com/help/clion/cmake0.html).

- Set CMake options with `-DLLVM_DIR=/Users/charles/llvm-16.0.0.obj` (should change to your LLVM pre-binaries downloaded or built directory).
- Set CMake options debug mode `-DCMAKE_BUILD_TYPE=Debug` (optional).
- Build directory to current path. (You may also change directory to 'Debug-build' or 'Release-build')
- Build options `-j 12` depends on your own computer cores.
![03](https://github.com/SVF-tools/SVF/assets/23625746/1b84aba1-aa2f-4bb0-a0ca-af9c00316c8c)

## 4.Finish and test

#### 4.1 Click 'configuration' and Select what executable file you want debug.
![06](https://github.com/SVF-tools/SVF/assets/23625746/355b6432-1d0f-4c92-9d80-925cc75dcc64)


#### 4.2 Set [Run/Debug Configurations](https://www.jetbrains.com/help/clion/run-debug-configuration.html#config-folders)
- Select CMake Applications from left (e.g. wpa).
- Program Arguments accept the applications [options](https://github.com/SVF-tools/SVF/blob/master/lib/Util/Options.cpp) and followed with code assembly file.
![05](https://github.com/SVF-tools/SVF/assets/23625746/88bf5888-29c2-4ef4-b194-6b4706ac022d)

#### 4.3 Press build and [debug](https://www.jetbrains.com/help/clion/debugging-code.html). You will see all variable and functions in your dash board.

![07](https://github.com/SVF-tools/SVF/assets/23625746/96b3c2f3-2372-4048-9b2b-e5d07d3cb2cf)
