## 1.Prepare for the env.
 Before setting up SVF in CLion IDE for debugging and programming purposes, make sure you have followed the [Setup Guide](https://github.com/SVF-tools/SVF/wiki/Setup-Guide-in-Local-Physical-Machine) in SVF and initial steps have been finished to use the SVF tools.
## 2. Install CLion and import SVF in CLion
  Download the software from [official websites](https://www.jetbrains.com/clion) .
During the installation, you don't have to setup all following ENV and Cmake execution file path .etc

![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/startup.png) Press `open` the SVF folder which has been build in your PC. Just open with the `SVF_HOME`. 
## 3. Setup for the Toolchain and Cmake ENV
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/setupenv.png)
Choose preference(win settings) to set Toolchains c++ compiler with [LLVM_9.0.0](http://releases.llvm.org/download.html) same as the Setup-guide in SVF. You need to choose the executable file.(LLVM/bin/clang++ or clang-9) 

Then setup cmake part.
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/setupcmake.png)
<pre><code>
1. Set to debug mode.
2. Set cmake option the file path is the LLVM_9.0.0 path:
'-DLLVM_DIR=clang+llvm-9.0.0-x86_64-darwin-apple'
3. Generation path is you have build SVF executable file path
4. Build option should be set as  '-j 4'
</code></pre>
After four steps, press "Apply" and "OK". 
IDE will automatically build the whole project again

## 4.Finish and test
Click 'configuration' and select what executable file you want debug.
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/setupdebug.png)enter the program arguments and working directory path. 
Then press build and debug. You will see all variable and functions in your dash board.
![](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/setupdashboard.png)