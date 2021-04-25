## 1.Prepare for the env.

#### 1.1 Pull SVF in your machine: ` git clone https://github.com/SVF-tools/SVF.git`.
#### 1.2 Briefly install and use pre-built binaries [LLVM-10.0.0](https://releases.llvm.org/download.html).

## 2. Install CLion and import SVF in CLion

#### 2.1 Install CLion from [JetBrains](https://www.jetbrains.com/clion/).
#### 2.2 Import SVF and open it in CLion.

[[https://raw.githubusercontent.com/charles32110/svfpic/main/importSVF.png|width=600px]]

## 3. Setup for the Toolchain and Cmake ENV

#### 3.1 Choose Settings / Preferences to set [Build, Execution, Deployment](https://www.jetbrains.com/help/clion/settings-build-execution-deployment.html) toolchains C/C++ compiler with the just downloaded binaries [LLVM_10.0.0](http://releases.llvm.org/download.html) path. 

- For C compiler, choose the executable file.(LLVM/bin/clang-10) 
- For C++ compiler, choose the executable file.(LLVM/bin/clang++) 

[[https://raw.githubusercontent.com/charles32110/svfpic/main/configureSVFcmake.png|width=600px]]

#### 3.2 Choose Settings / Preferences to set [CMake](https://www.jetbrains.com/help/clion/cmake0.html).

- Set CMake options with `-DLLVM_DIR=/Users/charles/llvm-10.0.0.obj` (should change to your LLVM pre-binaries downloaded or built directory).
- Set CMake options debug mode `-DCMAKE_BUILD_TYPE:STRING=Debug` (optional).
- Build directory to current path. (You may also change to directory to 'build-outof-source')
- Build options `-j 12` depends on your own computer cores.

[[https://raw.githubusercontent.com/charles32110/svfpic/main/configureSVFcmake2.png|width=600px]]

## 4.Finish and test

#### 4.1 Click 'configuration' and Select what executable file you want debug.

[[https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/setupdebug.png|width=600px]]

#### 4.2 Set [Run/Debug Configurations](https://www.jetbrains.com/help/clion/run-debug-configuration.html#config-folders)
- Select CMake Applications from left (e.g. wpa).
- Program Arguments accept the applications [options](https://github.com/SVF-tools/SVF/blob/master/lib/Util/Options.cpp) and followed with code assembly file.

[[https://raw.githubusercontent.com/charles32110/svfpic/main/configurerun.png|width=600px]]

#### 4.3 Press build and [debug](https://www.jetbrains.com/help/clion/debugging-code.html). You will see all variable and functions in your dash board.

[[https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/setupdashboard.png|width=600px]]
